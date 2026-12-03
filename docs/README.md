# Documents

TCGdex-Analyzor의 아키텍처, 프로토콜, 데이터 스키마 문서입니다.

| 문서 | 내용 |
| --- | --- |
| [architecture.md](architecture.md) | 전체 구성, 서비스 경계, 데이터 흐름, 핵심 설계 결정 |
| [protocol/tcgdex-ingestion.md](protocol/tcgdex-ingestion.md) | TCGdex → 수집기: 폴링 주기, 정규화, 중복 제거 |
| [protocol/rest-api.md](protocol/rest-api.md) | 백엔드 공개/내부 REST API, SSE 실시간 스트림, 에러 형식 |
| [protocol/mcp.md](protocol/mcp.md) | 백엔드 MCP 서버: 전송 방식, Tool/Resource 정의 |
| [protocol/harness.md](protocol/harness.md) | LLM 하네스: 작업 lease 프로토콜, 실행 루프, 가드레일 |
| [design/](design/) | 코드베이스 설계: 3계층 구조, 의존 규칙, 서비스별 디렉터리 구조와 주요 흐름 |
| [schema/database.md](schema/database.md) | PostgreSQL 테이블 DDL, 인덱스, 롤업 뷰 |
| [schema/json/](schema/json/) | 서비스 간에 오가는 payload의 JSON Schema (계약 테스트용) |

## 공통 규약

- **시간**: 모든 타임스탬프는 RFC 3339, UTC (`2026-12-02T09:00:00Z`).
- **카드 식별자**: TCGdex 카드 ID를 그대로 사용한다 (`swsh3-136`). 세트는 TCGdex 세트 ID (`swsh3`).
- **금액**: `NUMERIC(12,2)` / JSON에서는 문자열이 아닌 number. 반드시 `currency`(ISO 4217)와 함께 다닌다. 저장 시점에 환율 변환하지 않는다.
- **버전**: REST는 경로 버전(`/api/v1`), 서비스 간 payload는 `schema_version` 필드(SemVer). 호환 불가 변경은 major를 올린다.
- **에러**: RFC 9457 `application/problem+json`.
- **명명**: DB는 `snake_case`, JSON 필드도 `snake_case` (DB ↔ API 매핑 비용을 없애기 위해).
