# MCP Server (`tcg-service` → `tcg-llm`)

백엔드가 MCP 서버를 내장하고, 하네스가 MCP 클라이언트로 접속한다.

## 1. 연결

| 항목 | 값 |
| --- | --- |
| 프로토콜 | Model Context Protocol, JSON-RPC 2.0 |
| 전송 | **Streamable HTTP** — `POST/GET http://tcg-service:8000/mcp` |
| 인증 | `Authorization: Bearer ${MCP_TOKEN}` |
| Server info | `name: "tcg-analyzor"`, `version: <tcg-service 버전>` |
| Capabilities | `tools` (listChanged: false), `resources` |

stdio 대신 Streamable HTTP를 쓰는 이유: 백엔드와 하네스가 별도 컨테이너이고, 백엔드가 이미 HTTP 서버이므로 같은 프로세스에서 `/mcp` 라우트로 제공하면 된다.

## 2. 설계 원칙

1. **읽기 전용** — 상태를 바꾸는 tool은 없다. (`architecture.md` D2)
2. **계산은 서버에서** — 통계는 tool이 계산해 숫자로 준다. (D3)
3. **작은 응답** — 로컬 LLM의 컨텍스트가 작으므로 기본 응답을 요약 형태로 제한한다. 시계열은 최대 `max_points`(기본 60) 포인트로 다운샘플.
4. **구조화 출력** — 모든 tool은 `outputSchema`를 선언하고 `structuredContent`로 반환한다. 동시에 `content[0].text`에 같은 JSON 문자열을 넣어 구버전 클라이언트 호환.
5. **에러는 tool 결과로** — 잘못된 인자/없는 카드는 JSON-RPC 에러가 아니라 `isError: true` 결과로 돌려 LLM이 스스로 수정할 수 있게 한다.
6. **추적 가능성** — 모든 tool 결과에 `as_of`(데이터 기준 시각)를 포함한다. 하네스는 tool call마다 `call_id`를 매겨 evidence로 기록한다.

공통 타입:
- `window`: `"7d" | "30d" | "90d" | "180d" | "365d"`
- `source`: `"cardmarket" | "tcgplayer"` — 생략 시 `tcgplayer` 우선, 없으면 `cardmarket`
- `variant`: 생략 시 해당 카드의 기본 variant (`normal` → `holofoil` → 첫 번째)

## 3. Tools

### 3.1 `search_cards`
이름/세트로 카드를 찾는다.

```json
{
  "name": "search_cards",
  "description": "Search Pokémon TCG cards by name and/or set. Returns at most `limit` cards.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "query":   { "type": "string", "minLength": 1 },
      "set_id":  { "type": "string" },
      "tracked_only": { "type": "boolean", "default": true },
      "limit":   { "type": "integer", "minimum": 1, "maximum": 20, "default": 10 }
    },
    "additionalProperties": false
  }
}
```
결과: `{ "as_of": "...", "cards": [{ "id", "name", "set_id", "rarity", "latest_price", "currency" }] }`

### 3.2 `get_card`
카드 메타 + 소스/variant별 최신 시세. 결과 형식은 REST `GET /api/v1/cards/{id}` 와 동일.

입력: `{ "card_id": string }`

### 3.3 `get_price_history`
다운샘플된 대표가 시계열.

입력:
```json
{ "card_id": "swsh3-136", "source": "tcgplayer", "variant": "normal",
  "window": "30d", "max_points": 60 }
```
결과:
```json
{
  "as_of": "2026-12-02T08:00:00Z",
  "card_id": "swsh3-136", "source": "tcgplayer", "variant": "normal", "currency": "USD",
  "interval": "1d",
  "points": [["2026-11-02", 0.21], ["2026-11-03", 0.19]]
}
```
`interval`은 window와 max_points로 서버가 결정 (예: 30d/60 → 12h, 365d/60 → 1w).

### 3.4 `get_price_stats`
분석의 주 재료. 아래 수치를 서버에서 계산.

입력: `{ "card_id", "source"?, "variant"?, "window" }`

결과:
```jsonc
{
  "as_of": "2026-12-02T08:00:00Z",
  "card_id": "swsh3-136", "source": "tcgplayer", "variant": "normal", "currency": "USD",
  "window": "30d", "samples": 712,
  "last": 0.21, "first": 0.25, "min": 0.18, "max": 0.27, "mean": 0.22, "median": 0.21,
  "change_abs": -0.04, "change_pct": -16.0,
  "volatility_pct": 8.4,            // 일간 수익률 표준편차 (%)
  "max_drawdown_pct": -33.3,
  "sma_7": 0.20, "sma_30": 0.22,
  "trend_slope_pct_per_day": -0.48, // 선형회귀 기울기 / mean
  "spread_pct": 92.0,               // tcgplayer: (high-low)/market, cardmarket: (avg-low)/avg
  "cross_source": { "cardmarket_eur": 0.08 },
  "data_quality": { "gaps": 1, "stale": false }   // stale: as_of가 6시간 이상 지난 경우
}
```

### 3.5 `get_market_movers`
기간 내 변동률 상/하위 카드.

입력: `{ "window": "7d", "direction": "up" | "down" | "both", "set_id"?, "min_price"?: number, "limit"?: 1..20 }`
결과: `{ "as_of", "window", "items": [{ "card_id", "name", "source", "variant", "currency", "first", "last", "change_pct" }] }`

`min_price` 기본 1.0 — 저가 카드의 노이즈성 급등 제외.

### 3.6 `compare_cards`
2~5장 카드의 `get_price_stats` 핵심 필드를 한 번에. 입력 `{ "card_ids": [..], "window", "source"? }`.

### 3.7 `get_set_summary`
세트 단위 집계: 추적 카드 수, 대표가 합계/중앙값, 기간 변동률, 상위 5장.
입력 `{ "set_id", "window" }`.

### 분석 타입별 허용 tool

하네스는 작업 타입에 따라 노출할 tool을 제한한다 (작은 모델의 tool 선택 오류 감소).

| analysis_type | 허용 tools |
| --- | --- |
| `card_trend` | `get_card`, `get_price_history`, `get_price_stats` |
| `card_compare` | `get_card`, `compare_cards`, `get_price_history` |
| `set_overview` | `get_set_summary`, `get_market_movers`, `get_price_stats` |
| `market_movers` | `get_market_movers`, `get_price_stats`, `get_card` |

## 4. Resources

정적 컨텍스트는 resource로 제공해 하네스가 프롬프트에 미리 넣을 수 있게 한다.

| URI | MIME | 내용 |
| --- | --- | --- |
| `tcg://cards/{card_id}` | application/json | `get_card`와 동일 |
| `tcg://sets/{set_id}` | application/json | 세트 메타 |
| `tcg://glossary` | text/markdown | 지표 정의 (volatility, spread, drawdown 계산식) — LLM이 용어를 오해하지 않도록 |

## 5. 에러 예시

```json
{
  "isError": true,
  "content": [{ "type": "text", "text": "{\"error\":\"card_not_found\",\"message\":\"No card 'swsh3-999'. Use search_cards first.\"}" }]
}
```

| error | 의미 |
| --- | --- |
| `card_not_found` | 카드 없음 |
| `not_tracked` | 카드는 있으나 시세 데이터가 없음 (추적 대상 아님) |
| `insufficient_data` | window 내 샘플이 3개 미만 |
| `invalid_argument` | 스키마 위반 (어떤 필드인지 message에 명시) |
