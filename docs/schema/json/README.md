# JSON Schemas

서비스 경계를 넘는 payload의 계약(contract). JSON Schema draft 2020-12.

| 파일 | 생산자 → 소비자 | 사용 위치 |
| --- | --- | --- |
| `price-point.schema.json` | tcg-service → Frontend / tcg-llm | REST 최신 시세, SSE `price.updated` |
| `analysis-job.schema.json` | Client → tcg-service → tcg-llm | `POST /api/v1/analyses` (`type`+`params`), `:claim` 응답 |
| `analysis-result.schema.json` | tcg-llm → tcg-service → Client | 결과 제출, `GET /api/v1/analyses/{id}` 의 `result` |
| `stream-event.schema.json` | tcg-service → Frontend | SSE `data` |

`examples/` 의 예시는 각 스키마를 통과해야 한다. 각 서비스는 이 파일들을 그대로 읽어 다음에 사용한다.

- **tcg-service**: 요청 검증, 결과 제출 재검증, 계약 테스트
- **tcg-llm**: LLM 출력 검증, (런타임이 지원하면) 구조화 출력 제약 — 단 `[harness]` 표시 필드는 모델용 스키마에서 제외
- **CI**: 스키마 자체 유효성 + examples 검증을 Unit Test 단계에 포함

## 호환성 규칙

- 필드 추가(optional) → minor (`1.1.0`)
- 필드 삭제/타입 변경/enum 값 삭제 → major (`2.0.0`), 소비자는 지원하지 않는 major를 거부
- enum 값 추가는 소비자가 모르는 값을 무시할 수 있을 때만 minor
