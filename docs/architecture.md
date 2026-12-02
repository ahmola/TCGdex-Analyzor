# Architecture

## 1. 구성 요소

```
                         ┌──────────────────────────── tcg-service ────────────────────────────┐
 TCGdex API  ──HTTP GET──▶│ collector ──▶ PostgreSQL ◀── api (REST + SSE) ◀──────── Frontend   │
 (hourly upstream)        │                   ▲    │                                 (charts,   │
                          │                   │    └── mcp server (/mcp, read-only)   analyses) │
                          └───────────────────┼─────────────▲───────────────────────────────────┘
                                              │             │ MCP (Streamable HTTP)
                                              │             │
                               internal REST  │      ┌──────┴───────┐      HTTP      ┌──────────┐
                           (job claim/submit) └──────│   tcg-llm    │───────────────▶│ local LLM│
                                                     │  (harness)   │                │ (Ollama) │
                                                     └──────────────┘                └──────────┘
```

| 서비스 (compose) | 책임 | 소유 데이터 |
| --- | --- | --- |
| `tcg-service` | ① TCGdex 시세 수집 ② 차트/조회용 REST + SSE ③ LLM용 MCP 서버 ④ 분석 작업 큐 관리 및 결과 제공 | PostgreSQL 전체 (유일한 writer) |
| `tcg-llm` | 하네스: 작업을 가져와(claim) MCP로 데이터를 조회하고, 로컬 LLM으로 분석, 결과를 검증 후 제출 | 없음 (stateless) |
| `postgresql` | 영속 저장소 | — |
| `ollama` (예정) | 로컬 LLM 추론 서버 | 모델 가중치 |

## 2. 핵심 설계 결정

### D1. DB는 `tcg-service`만 소유한다
`tcg-llm`은 DB에 직접 접근하지 않는다. 읽기는 MCP, 쓰기(결과 제출)는 내부 REST로만 한다.
→ 스키마 변경이 한 서비스에 갇히고, LLM 쪽에 DB 크리덴셜이 필요 없다.

### D2. MCP는 읽기 전용, 결과 저장은 하네스 코드가 한다
LLM이 호출할 수 있는 tool은 전부 조회용이다. 분석 결과는 **모델이 아니라 하네스(결정적 코드)** 가 JSON Schema 검증을 통과시킨 뒤 `POST /internal/v1/analysis-jobs/{id}/result`로 제출한다.
→ 프롬프트 인젝션/환각이 있어도 DB에 임의 쓰기를 할 수 없고, 저장되는 결과는 항상 스키마를 만족한다.

### D3. 숫자는 백엔드가 계산하고, LLM은 해석한다
변동률, 이동평균, 변동성, 스프레드 등 통계는 MCP tool(`get_price_stats`, `get_market_movers`)이 SQL로 계산해서 돌려준다. LLM은 그 수치를 해석해 시그널/서술을 만든다. 결과의 모든 수치 주장은 `evidence`(tool call id)로 출처를 남긴다.
→ 로컬 LLM의 산술 오류를 원천 차단하고, 결과를 감사(audit) 가능하게 만든다.

### D4. 분석 작업은 Pull + Lease 방식
백엔드가 하네스를 호출(push)하지 않고, 하네스가 작업을 claim해 간다 (`protocol/harness.md`).
→ 로컬 LLM은 느리고 처리량이 들쭉날쭉하므로, 하네스가 자기 속도로 가져가는 쪽이 backpressure·재시도·다중 워커 확장에 유리하다. 별도 브로커 없이 PostgreSQL `FOR UPDATE SKIP LOCKED`로 구현 가능.

### D5. 실시간 전달은 SSE
상위 시세가 시간 단위로 갱신되므로 양방향 WebSocket이 필요 없다. 브라우저 `EventSource`로 바로 받을 수 있고 재연결(`Last-Event-ID`)이 표준에 포함된 SSE를 쓴다.

### D6. 시세는 append-only 스냅샷 + 원본 보존
정규화된 컬럼(차트/통계용)과 원본 JSON(`raw`)을 함께 저장한다. 상위 응답 구조가 바뀌거나 정규화 규칙이 틀렸을 때 재처리할 수 있다. 중복 제거 키는 **상위 소스의 갱신 시각**(`source_updated_at`)이다 (`protocol/tcgdex-ingestion.md`).

## 3. 데이터 흐름

### 3.1 수집 → 차트
1. collector가 `tracked_card` 목록을 주기적으로 TCGdex에서 조회
2. `pricing.cardmarket`, `pricing.tcgplayer`를 정규화해 `price_snapshot`에 upsert (신규 행만 삽입)
3. 신규 행이 있으면 SSE `price.updated` 이벤트 발행
4. 프론트엔드는 `GET /api/v1/cards/{id}/prices?interval=1d` 로 차트 시계열을 받고, SSE로 갱신

### 3.2 분석 요청 → 결과 제공
1. 사용자/스케줄러가 `POST /api/v1/analyses` → `analysis_job`(status=`queued`)
2. 하네스가 `POST /internal/v1/analysis-jobs:claim` 으로 작업과 lease 획득
3. 하네스가 MCP tool로 데이터 조회 ↔ 로컬 LLM 추론 루프 실행
4. 하네스가 출력 JSON을 `analysis-result.schema.json`으로 검증, evidence 대조 후 제출
5. 백엔드가 `analysis_result` 저장, job=`succeeded`, SSE `analysis.completed` 발행
6. 클라이언트는 `GET /api/v1/analyses/{id}` 또는 `GET /api/v1/cards/{id}/analyses` 로 조회

## 4. 내부 모듈 경계 (`tcg-service`)

처음에는 한 프로세스로 띄우되, 아래 경계를 패키지 단위로 지켜 나중에 분리 가능하게 한다.

| 모듈 | 의존 |
| --- | --- |
| `collector` | TCGdex client, `repository` |
| `repository` | PostgreSQL (유일한 SQL 위치) |
| `stats` | `repository` — D3의 통계 계산 |
| `api` | `repository`, `stats`, `events` |
| `mcp` | `repository`, `stats` (쓰기 메서드 접근 금지) |
| `events` | SSE 브로드캐스트 (단일 인스턴스는 in-process, 다중 인스턴스 시 PostgreSQL `LISTEN/NOTIFY`) |

## 5. 보안 경계

| 경계 | 인증 |
| --- | --- |
| 외부 → `/api/v1/*` 조회 | 공개 (필요 시 API key) |
| 외부 → `POST /api/v1/analyses` | API key (`X-API-Key`) — LLM 자원 남용 방지 |
| `tcg-llm` → `/mcp` | Bearer 토큰 `MCP_TOKEN` (compose 내부 네트워크에서만 노출) |
| `tcg-llm` → `/internal/v1/*` | Bearer 토큰 `INTERNAL_TOKEN`, 외부 포트에 노출하지 않음 |
