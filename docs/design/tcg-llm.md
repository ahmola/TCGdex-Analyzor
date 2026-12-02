# tcg-llm

로컬 LLM을 감싸는 하네스. 분석 작업을 가져와(claim) MCP로 데이터를 조회하고, LLM으로 분석한 뒤 결과를 검증해서 제출한다.
상태를 갖지 않으며 DB에 접근하지 않는다.

## 1. 디렉터리 구조

> 폴더 이름과 위치는 언어 관례에 맞게 바꿔도 됩니다. 계층 구분과 의존 방향만 지켜 주세요.

```
llm/harness
├─ presentation        실행 진입점
│  ├─ worker           작업 claim → 실행 → 제출/실패 보고 루프, heartbeat
│  └─ health           헬스체크 엔드포인트
├─ service             비즈니스 로직
│  ├─ analysis         분석 실행 루프 (LLM ↔ tool 호출)
│  ├─ validation       출력 검증, evidence·수치 대조
│  └─ domain           모델, 프롬프트 정의, 가드레일 한도
├─ repository          외부 입출력
│  ├─ backend          tcg-service 내부 API (작업 claim/제출)
│  ├─ mcp              tcg-service MCP 서버
│  ├─ llm              로컬 LLM 런타임 (Ollama 등)
│  └─ prompts          프롬프트 템플릿 파일 로드
├─ prompts             분석 타입별 프롬프트 (버전 관리)
└─ tests
```

## 2. 모듈별 책임

| 모듈 | 책임 | 주요 구성요소 |
| --- | --- | --- |
| `presentation/worker` | 작업 수신 루프, heartbeat 주기 관리, lease를 잃으면 실행 중단, 결과에 따라 제출 또는 실패 보고 | `JobWorker`, `HeartbeatTicker` |
| `presentation/health` | 상태 확인 (LLM·MCP·백엔드 연결) | `HealthController` |
| `service/analysis` | 분석 타입별 프롬프트와 허용 tool 준비, LLM ↔ tool 호출 루프, 한도(단계 수, 시간) 적용, 수정 재시도 | `AnalysisRunner`, `ToolGateway` |
| `service/validation` | 결과의 JSON Schema 검증, evidence가 ledger에 있는지, 수치가 tool 결과와 일치하는지, subject가 작업과 일치하는지 확인 | `ResultValidator` |
| `service/domain` | 작업·결과 모델, tool call 기록(ledger), 하네스가 채우는 메타데이터, 실패 코드와 재시도 여부, repository 인터페이스 | `AnalysisJob`, `AnalysisResult`, `ToolCallLedger`, `PromptSpec`, `Limits`, `FailureCode` |
| `repository/backend` | 내부 API 호출 (claim, heartbeat, submit, failure) | `JobApiClient` |
| `repository/mcp` | MCP 연결, tool 목록 조회와 호출, resource 조회 | `McpClient` |
| `repository/llm` | 채팅 요청(tool calling, 구조화 출력), 타임아웃 | `LlmClient` |
| `repository/prompts` | 분석 타입과 버전으로 프롬프트 로드 | `PromptStore` |

참고:
- `ToolGateway`는 분석 타입별 허용 tool만 노출하고, 호출마다 `call_id`를 매겨 ledger에 기록한다. 허용되지 않은 tool 호출은 실행하지 않는다.
- 결과의 메타데이터 필드(`job_id`, `model`, `evidence` 등)는 LLM이 아니라 service가 채운다.

## 3. 주요 흐름

**작업 처리** ([harness.md](../protocol/harness.md))
```
worker.JobWorker → JobApiClient.claim
  → analysis.AnalysisRunner → validation.ResultValidator
  → JobApiClient.submit  (실패 시 JobApiClient.fail)
```

**분석 루프**
```
analysis.AnalysisRunner → PromptStore (프롬프트) → McpClient (사전 resource)
  → [반복] LlmClient (다음 행동) → ToolGateway → McpClient (tool 호출) → ToolCallLedger
  → LlmClient (최종 결과)
```

**검증과 수정 재시도**
```
validation.ResultValidator (스키마 → evidence → 수치 → subject)
  → 실패 시 오류 내용을 피드백으로 AnalysisRunner에 반환해 재생성
```

**heartbeat**
```
worker.HeartbeatTicker → JobApiClient.heartbeat
  → lease를 잃으면 AnalysisRunner 중단, 결과 버림
```
