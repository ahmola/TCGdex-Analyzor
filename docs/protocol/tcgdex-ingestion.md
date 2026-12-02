# TCGdex Ingestion Protocol

TCGdex → `tcg-service/collector` 간 수집 규약.

## 1. 상위 소스 특성 (설계 전제)

- 엔드포인트: `GET https://api.tcgdex.net/v2/en/cards/{card_id}`
- 시세는 카드 응답의 `pricing` 객체에 들어 있다.
  - `pricing.cardmarket` — EUR, Cardmarket price guide. 필드: `avg`, `low`, `trend`, `avg1`, `avg7`, `avg30` 및 동일한 `*-holo` 필드, `idProduct`, `updated`, `unit`
  - `pricing.tcgplayer` — USD. `updated`, `unit` + 변형(variant)별 객체(`normal`, `holofoil`, `reverse-holofoil`, `1st-edition-holofoil` …). 각 객체: `lowPrice`, `midPrice`, `highPrice`, `marketPrice`, `directLowPrice`, `productId`
  - 둘 다 없으면 `null`
- **TCGdex는 두 소스를 최대 1시간에 한 번 갱신한다.** 즉 "실시간"의 상한은 시간 단위이며, 그보다 자주 폴링해도 새 데이터가 없다.
- 시세는 언어와 무관하므로 `en`만 수집한다.

## 2. 수집 대상

전체 카드(수만 장)를 매시간 개별 요청하는 것은 상위 서비스에 부담이므로, **`tracked_card` 테이블에 등록된 카드만** 수집한다.

- 등록 경로: `POST /api/v1/tracked-cards`, 또는 분석 요청 시 자동 등록
- 세트 단위 등록 시 `GET /v2/en/sets/{set_id}` 의 `cards[]`를 펼쳐 등록

## 3. 스케줄

| 항목 | 기본값 | 환경변수 |
| --- | --- | --- |
| 수집 주기 | 60분 | `COLLECT_INTERVAL_MINUTES` |
| 동시 요청 수 | 4 | `COLLECT_CONCURRENCY` |
| 요청 타임아웃 | 10초 | `TCGDEX_TIMEOUT_SECONDS` |
| 재시도 | 3회, 지수 백오프(1s, 2s, 4s) + jitter, 5xx/429/네트워크 오류만 | `TCGDEX_MAX_RETRIES` |
| 카드 메타 갱신 | 24시간마다 | `CARD_META_REFRESH_HOURS` |

- 각 실행은 `collection_run` 행 1개를 남긴다 (시작/종료, 대상 수, 성공/실패/신규 스냅샷 수).
- 4xx(404 등)는 재시도하지 않고 `tracked_card.last_error`에 기록. 연속 실패 N회 시 `is_active=false`.
- 요청 헤더: `User-Agent: tcgdex-analyzor-collector/<version>` (개인정보 포함 금지).

## 4. 정규화 규칙

하나의 TCGdex 응답은 여러 `price_snapshot` 행으로 펼쳐진다. 행 단위는 **(card, source, variant, source_updated_at)**.

### 4.1 Cardmarket (`source = 'cardmarket'`, `currency = 'EUR'`)

| TCGdex 필드 | variant `normal` | variant `holo` |
| --- | --- | --- |
| `avg` / `avg-holo` | `avg` | `avg` |
| `low` / `low-holo` | `low` | `low` |
| `trend` / `trend-holo` | `trend` | `trend` |
| `avg1` / `avg1-holo` | `avg_1d` | `avg_1d` |
| `avg7` / `avg7-holo` | `avg_7d` | `avg_7d` |
| `avg30` / `avg30-holo` | `avg_30d` | `avg_30d` |

- `*-holo` 필드가 모두 null/0이면 `holo` 행을 만들지 않는다.
- `idProduct` → `card_source_ref.external_id`

### 4.2 TCGPlayer (`source = 'tcgplayer'`, `currency = 'USD'`)

`unit`, `updated`를 제외한 각 키가 variant가 된다 (키 이름 그대로, kebab-case 유지).

| TCGdex 필드 | 컬럼 |
| --- | --- |
| `lowPrice` | `low` |
| `midPrice` | `mid` |
| `highPrice` | `high` |
| `marketPrice` | `market` |
| `directLowPrice` | `direct_low` |
| `productId` | `card_source_ref.external_id` |

### 4.3 공통

- `source_updated_at` = 해당 소스의 `updated` 값. 없으면 수집 시각을 시간 단위로 내림(`date_trunc('hour', now())`).
- `collected_at` = 수집기가 응답을 받은 시각.
- `raw` = 해당 소스의 원본 객체(jsonb) 전체.
- 0 또는 음수 가격은 null로 저장 (Cardmarket은 데이터 없음을 0으로 주는 경우가 있음).

## 5. 중복 제거 (멱등성)

```sql
INSERT INTO price_snapshot (...) VALUES (...)
ON CONFLICT (card_id, source, variant, source_updated_at) DO NOTHING
RETURNING id;
```

- 같은 상위 데이터를 여러 번 가져와도 행이 늘지 않는다 → 수집 주기를 줄여도 안전.
- `RETURNING`으로 실제 삽입된 행이 있을 때만 `price.updated` 이벤트를 발행.
