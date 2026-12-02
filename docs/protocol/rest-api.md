# REST API & SSE

`tcg-service`가 제공하는 HTTP API. 구현 시 이 문서를 기준으로 OpenAPI 3.1 문서(`/api/openapi.json`)를 생성한다.

- Base URL: `http://tcg-service:8000`
- Content-Type: `application/json; charset=utf-8`
- 에러: `application/problem+json` (RFC 9457)
- 목록 페이지네이션: 커서 방식 `?limit=50&cursor=<opaque>` → 응답 `{ "items": [...], "next_cursor": "..." | null }`

## 1. 공개 API (`/api/v1`)

### 1.1 카드

| Method | Path | 설명 |
| --- | --- | --- |
| GET | `/api/v1/cards?q=&set_id=&tracked=true` | 카드 검색 |
| GET | `/api/v1/cards/{card_id}` | 카드 메타 + 최신 시세 |
| GET | `/api/v1/sets` | 세트 목록 |
| GET | `/api/v1/sets/{set_id}` | 세트 + 소속 카드 요약 |

`GET /api/v1/cards/swsh3-136`

```json
{
  "id": "swsh3-136",
  "set_id": "swsh3",
  "local_id": "136",
  "name": "Furret",
  "rarity": "Uncommon",
  "image_url": "https://assets.tcgdex.net/en/swsh/swsh3/136",
  "tracked": true,
  "latest_prices": [
    { "source": "tcgplayer", "variant": "normal", "currency": "USD",
      "price": 0.21, "low": 0.02, "mid": 0.2, "high": 4.99, "market": 0.21,
      "source_updated_at": "2026-12-02T08:00:00Z" },
    { "source": "cardmarket", "variant": "normal", "currency": "EUR",
      "price": 0.08, "low": 0.02, "avg": 0.11, "trend": 0.08,
      "avg_1d": 0.1, "avg_7d": 0.09, "avg_30d": 0.1,
      "source_updated_at": "2026-12-02T07:00:00Z" }
  ]
}
```
가격 객체는 `schema/json/price-point.schema.json`.

### 1.2 시세 시계열 (차트)

`GET /api/v1/cards/{card_id}/prices`

| Query | 기본값 | 설명 |
| --- | --- | --- |
| `source` | (전체) | `cardmarket` \| `tcgplayer` |
| `variant` | (전체) | 예: `normal`, `holofoil` |
| `from` / `to` | 30일 전 / now | RFC 3339 |
| `interval` | `1d` | `raw` \| `1h` \| `1d` \| `1w` |

응답 — 시리즈별로 묶고, 포인트는 배열(tuple)로 보내 payload를 줄인다. 차트 라이브러리에 바로 넣을 수 있는 형태.

```json
{
  "card_id": "swsh3-136",
  "interval": "1d",
  "from": "2026-11-02T00:00:00Z",
  "to": "2026-12-02T09:00:00Z",
  "series": [
    {
      "source": "tcgplayer",
      "variant": "normal",
      "currency": "USD",
      "columns": ["t", "open", "high", "low", "close", "samples"],
      "points": [
        ["2026-11-02T00:00:00Z", 0.20, 0.22, 0.20, 0.21, 24],
        ["2026-11-03T00:00:00Z", 0.21, 0.21, 0.19, 0.19, 24]
      ]
    }
  ]
}
```
`interval=raw`의 columns는 `["t","price","low","mid","high","market","avg","trend"]` 중 해당 소스에 존재하는 것만.

### 1.3 통계

`GET /api/v1/cards/{card_id}/stats?source=&variant=&window=30d` — MCP `get_price_stats`와 **같은 함수**를 호출한다 (응답 형식 동일, `protocol/mcp.md` 참고).

### 1.4 추적 카드

| Method | Path | Body | 설명 |
| --- | --- | --- | --- |
| GET | `/api/v1/tracked-cards` | — | 목록 |
| POST | `/api/v1/tracked-cards` | `{"card_ids": ["swsh3-136"]}` 또는 `{"set_id": "swsh3"}` | 등록 (멱등) → `202` |
| DELETE | `/api/v1/tracked-cards/{card_id}` | — | 비활성화 (데이터는 유지) |

### 1.5 분석

| Method | Path | 설명 |
| --- | --- | --- |
| POST | `/api/v1/analyses` | 분석 요청 (API key 필요) |
| GET | `/api/v1/analyses/{job_id}` | 상태 + (완료 시) 결과 |
| GET | `/api/v1/analyses?type=&card_id=&status=` | 목록 |
| GET | `/api/v1/cards/{card_id}/analyses` | 카드 관련 결과 최신순 |
| DELETE | `/api/v1/analyses/{job_id}` | `queued` 상태면 취소 |

요청 body는 `schema/json/analysis-job.schema.json` 의 `type` + `params`:

```http
POST /api/v1/analyses
X-API-Key: ...
Idempotency-Key: 7c1d...        (선택)

{ "type": "card_trend",
  "params": { "card_id": "swsh3-136", "window": "30d", "source": "tcgplayer", "language": "ko" } }
```

응답 `202 Accepted` + `Location: /api/v1/analyses/{job_id}`

```json
{ "job_id": "0f5e...", "status": "queued", "created_at": "2026-12-02T09:01:00Z", "deduplicated": false }
```
- 같은 `dedup_key`의 작업이 queued/running이면 새로 만들지 않고 그 job을 `"deduplicated": true`로 반환.
- 같은 파라미터의 결과가 `ANALYSIS_CACHE_TTL`(기본 1시간) 이내에 있으면 `200` + 기존 결과 반환 (`?force=true`로 무시).

`GET /api/v1/analyses/{job_id}`

```json
{
  "job_id": "0f5e...",
  "type": "card_trend",
  "status": "succeeded",
  "params": { "...": "..." },
  "created_at": "...", "started_at": "...", "finished_at": "...",
  "error": null,
  "result": { "...": "schema/json/analysis-result.schema.json" }
}
```

## 2. SSE 실시간 스트림

`GET /api/v1/stream?topics=prices:swsh3-136,analyses` (`Accept: text/event-stream`)

| topic | 설명 |
| --- | --- |
| `prices:{card_id}` | 해당 카드 신규 시세 |
| `prices:*` | 모든 추적 카드 시세 |
| `analyses` | 분석 작업 상태 변경 |
| `analyses:{job_id}` | 특정 작업만 |

이벤트 형식 (`schema/json/stream-event.schema.json`):

```
id: 01JEX6Q0...           ← 단조 증가 ID (ULID). 재연결 시 Last-Event-ID로 누락분 재전송
event: price.updated
data: {"schema_version":"1.0.0","event":"price.updated","card_id":"swsh3-136","points":[{...price-point...}]}

event: analysis.status
data: {"schema_version":"1.0.0","event":"analysis.status","job_id":"0f5e...","status":"running"}

event: analysis.completed
data: {"schema_version":"1.0.0","event":"analysis.completed","job_id":"0f5e...","type":"card_trend","result_url":"/api/v1/analyses/0f5e..."}
```

- 30초마다 `: keepalive` 주석 전송.
- 서버는 최근 1시간 이벤트를 링 버퍼로 보관해 `Last-Event-ID` 이후분을 재전송. 그보다 오래됐으면 `event: resync` 를 보내고 클라이언트는 REST로 다시 조회.
- `analysis.completed`에는 결과 본문 대신 URL만 넣는다 (큰 payload를 브로드캐스트하지 않기 위해).

## 3. 내부 API (`/internal/v1`, `tcg-llm` 전용)

외부 포트에 노출하지 않고, `Authorization: Bearer ${INTERNAL_TOKEN}` 필수. 상세 흐름은 `protocol/harness.md`.

| Method | Path | 설명 |
| --- | --- | --- |
| POST | `/internal/v1/analysis-jobs:claim` | 작업 1개 claim + lease |
| POST | `/internal/v1/analysis-jobs/{id}/heartbeat` | lease 연장 |
| POST | `/internal/v1/analysis-jobs/{id}/result` | 결과 제출 → succeeded |
| POST | `/internal/v1/analysis-jobs/{id}/failure` | 실패 보고 → 재시도 or failed |

## 4. 에러

```json
{
  "type": "https://tcgdex-analyzor/errors/card-not-found",
  "title": "Card not found",
  "status": 404,
  "detail": "Card 'swsh3-999' does not exist in TCGdex.",
  "instance": "/api/v1/cards/swsh3-999"
}
```

| status | type 슬러그 | 상황 |
| --- | --- | --- |
| 400 | `invalid-request` | 파라미터 검증 실패 (`errors[]`에 필드별 상세) |
| 401/403 | `unauthorized` / `forbidden` | API key/토큰 |
| 404 | `card-not-found`, `job-not-found` | |
| 409 | `lease-lost` | 내부: lease가 만료/다른 worker 소유 |
| 422 | `result-schema-violation` | 내부: 제출 결과가 스키마 불일치 |
| 429 | `rate-limited` | `Retry-After` 헤더 포함 |
| 503 | `upstream-unavailable` | TCGdex 장애로 카드 메타를 가져올 수 없음 |
