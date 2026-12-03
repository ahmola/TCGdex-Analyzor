# Codebase Design

각 서비스 코드베이스의 큰 틀(뼈대)을 정리한 참고 문서입니다.
특정 언어를 전제하지 않으며, 폴더 이름과 위치는 각 언어 커뮤니티의 관례에 맞게 바꿔도 됩니다.
**계층 구분과 의존 방향만 지켜 주세요.**

| 문서 | 대상 |
| --- | --- |
| [tcg-service.md](tcg-service.md) | 수집 · REST/SSE · MCP 서버 · 분석 작업 큐 |
| [tcg-llm.md](tcg-llm.md) | LLM 하네스 |

## 3-Layer Architecture

| 계층 | 역할 |
| --- | --- |
| **presentation** | 외부에서 들어오는 요청을 받고 응답을 내보낸다. 입력 검증, 서비스 호출, 응답 형식 변환만 하고 비즈니스 규칙은 두지 않는다. |
| **service** | 비즈니스 로직. 규칙, 계산, 흐름 제어, 트랜잭션 경계를 담당한다. 순수 모델과 규칙은 하위의 `domain`에, 언제 무엇을 실행할지 정하는 주기 작업은 `scheduler`에 둔다. |
| **data access** | 서비스가 쓰는 데이터를 읽고 쓴다. 두 갈래로 나눈다.<br>• `repository`: 이 서비스가 소유한 저장소 (DB, 파일)<br>• `client`: 다른 시스템의 API (TCGdex, LLM, MCP, 다른 서비스) |

`repository`와 `client`는 같은 계층이지만 성격이 다르다. 저장소는 이 서비스가 스키마와 데이터를 소유하고, 외부 API는 상대 시스템이 소유하며 타임아웃·재시도·장애 처리가 필요하다. 그래서 폴더를 나눈다.

## 의존 규칙

1. 의존은 위에서 아래로만 흐른다: `presentation → service → data access(repository, client)`. 역방향 의존과 계층 건너뛰기(presentation → data access)는 금지한다.
2. repository와 client의 인터페이스는 service 계층에 두고, data access 계층이 이를 구현한다 (의존성 역전). 그래서 service는 구현체가 아니라 인터페이스에만 의존하고, 단위 테스트에서 가짜 구현으로 바꿔 끼울 수 있다.
3. `tcg-service`의 service는 `query`(조회 전용)와 `command`(상태 변경)로 나눈다. MCP 핸들러는 `query`에만 의존한다. 이것으로 [architecture.md](../architecture.md)의 "MCP는 읽기 전용" 원칙(D2)을 구조로 보장한다.
4. 서비스 간 payload의 형태는 [schema/json](../schema/json/)을 따른다. 계층 사이에서는 각 계층의 모델로 변환해서 넘긴다.
