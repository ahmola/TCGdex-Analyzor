# tcg-service

시세 수집, 차트/분석 조회 API(REST·SSE), LLM용 MCP 서버, 분석 작업 큐를 담당하는 백엔드.
DB의 유일한 소유자다.

## 1. 디렉터리 구조

> 폴더 이름과 위치는 언어 관례에 맞게 바꿔도 됩니다. 계층 구분과 의존 방향만 지켜 주세요.

```
backend/tcg
├─ presentation        외부 입력과 출력
│  ├─ rest             공개 API (/api/v1) 와 내부 API (/internal/v1)
│  ├─ stream           SSE 실시간 스트림
│  └─ mcp              LLM용 조회 tool / resource
├─ service             비즈니스 로직
│  ├─ query            조회 전용
│  ├─ command          상태 변경
│  ├─ scheduler        주기 작업 (시세 수집, lease 회수, 롤업 갱신)
│  └─ domain           모델과 순수 규칙
├─ repository          데이터 접근: 소유한 저장소 (PostgreSQL)
├─ client              데이터 접근: 외부 API (TCGdex)
├─ migrations          DB 마이그레이션 (schema/database.md)
└─ tests
```

## 2. 모듈별 책임

| 모듈 | 책임 | 주요 구성요소 |
| --- | --- | --- |
| `presentation/rest` | 요청 검증, 인증(API key, 내부 토큰), 응답 변환, 에러를 problem+json으로 변환 | `CardController`, `PriceController`, `TrackedCardController`, `AnalysisController`, `InternalJobController` |
| `presentation/stream` | SSE 연결 관리, topic 구독, `Last-Event-ID` 재전송 | `StreamController`, `EventBroadcaster` |
| `presentation/mcp` | MCP tool/resource 등록, 인자 검증, 결과를 `structuredContent`로 변환. **query에만 의존** | `McpServer`, `CardTools`, `PriceTools`, `MarketTools`, `Resources` |
| `service/query` | 카드 검색, 시계열 조회, 통계 계산, 분석 결과 조회 | `CardQuery`, `PriceQuery`, `StatsQuery`, `MarketQuery`, `AnalysisQuery` |
| `service/command` | 시세 수집, 추적 카드 관리, 분석 작업의 생성·claim·heartbeat·제출·실패·회수 | `CollectPrices`, `TrackCards`, `AnalysisJobCommand` |
| `service/scheduler` | 주기 작업의 실행 주기와 대상 정책, 중복 실행 방지. 실제 처리는 command에 위임 | `CollectPricesJob`, `LeaseReaperJob`, `RollupRefreshJob` |
| `service/domain` | 엔티티와 값 객체, 시세 정규화, 통계 공식, 작업 상태 전이, 결과 검증 규칙, repository·client 인터페이스 | `Card`, `PricePoint`, `AnalysisJob`, `AnalysisResult`, `PriceNormalizer`, `StatsCalculator`, `JobStateMachine` |
| `repository` | 테이블별 읽기/쓰기, 작업 큐 claim 쿼리 | `CardRepo`, `TrackedCardRepo`, `PriceRepo`, `CollectionRunRepo`, `AnalysisJobRepo`, `AnalysisResultRepo` |
| `client` | TCGdex 호출, 타임아웃·재시도, 응답을 service 모델로 변환 | `TcgdexClient` |

참고:
- REST의 `/stats`와 MCP의 `get_price_stats`는 같은 `StatsQuery`를 호출하고, 응답 형식만 다르다.
- 스케줄러는 "언제, 무엇을 돌릴지"가 비즈니스 정책이라 service에 둔다. 타이머 자체는 애플리케이션 시작 시점에 띄우고, 스케줄러는 command를 호출만 한다.
- 이벤트 발행(`EventPublisher`)은 service가 인터페이스로 정의하고 `presentation/stream`이 구현한다. 의존성 역전으로 service가 presentation을 직접 알지 않게 한다.

## 3. 주요 흐름

**시세 수집** ([tcgdex-ingestion.md](../protocol/tcgdex-ingestion.md))
```
scheduler.CollectPricesJob → command.CollectPrices
  → TrackedCardRepo (대상 조회) → TcgdexClient (카드 조회) → domain.PriceNormalizer
  → PriceRepo (중복 무시 저장) → EventPublisher (price.updated)
```

**차트 조회**
```
rest.PriceController → query.PriceQuery → PriceRepo (원본 또는 일별 롤업)
```

**분석 요청과 결과 제공**
```
rest.AnalysisController → command.AnalysisJobCommand.create → AnalysisJobRepo
rest.AnalysisController → query.AnalysisQuery → AnalysisJobRepo, AnalysisResultRepo
```

**하네스와의 작업 처리** ([harness.md](../protocol/harness.md))
```
rest.InternalJobController → command.AnalysisJobCommand (claim / heartbeat / submit / fail)
  → domain.JobStateMachine, domain 결과 검증 → AnalysisJobRepo, AnalysisResultRepo
  → EventPublisher (analysis.status / analysis.completed)
```

**LLM 데이터 조회** ([mcp.md](../protocol/mcp.md))
```
mcp.*Tools → query.CardQuery / PriceQuery / StatsQuery / MarketQuery → repository
```

**lease 회수**
```
scheduler.LeaseReaperJob → command.AnalysisJobCommand.reclaimExpired → AnalysisJobRepo
```
