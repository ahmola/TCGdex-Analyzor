# Database Schema (PostgreSQL 16+)

`tcg-service`가 유일한 소유자/writer다. 마이그레이션은 `tcg-service` 코드베이스에서 관리한다.

## 1. ER 개요

```
card_set 1─* card 1─* card_source_ref
               │
               ├─1 tracked_card
               ├─* price_snapshot ──(rollup)──▶ price_daily (materialized view)
               └─* analysis_job 1─0..1 analysis_result
collection_run 1─* price_snapshot
```

## 2. 열거형

```sql
CREATE TYPE price_source AS ENUM ('cardmarket', 'tcgplayer');

CREATE TYPE analysis_type AS ENUM (
  'card_trend',      -- 단일 카드 추세/변동성 분석
  'card_compare',    -- 2~5장 카드 비교
  'set_overview',    -- 세트 단위 시장 요약
  'market_movers'    -- 기간 내 급등/급락 요약
);

CREATE TYPE job_status AS ENUM ('queued', 'running', 'succeeded', 'failed', 'cancelled');
```

`variant`는 소스마다 값이 달라 ENUM 대신 `TEXT` + CHECK(kebab-case)로 둔다.

## 3. 카탈로그

```sql
CREATE TABLE card_set (
  id            TEXT PRIMARY KEY,                 -- TCGdex set id, e.g. 'swsh3'
  name          TEXT NOT NULL,
  serie_id      TEXT,
  release_date  DATE,
  card_count    INTEGER,
  logo_url      TEXT,
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE card (
  id            TEXT PRIMARY KEY,                 -- TCGdex card id, e.g. 'swsh3-136'
  set_id        TEXT NOT NULL REFERENCES card_set(id),
  local_id      TEXT NOT NULL,                    -- 세트 내 번호
  name          TEXT NOT NULL,
  category      TEXT,                             -- Pokemon / Trainer / Energy
  rarity        TEXT,
  illustrator   TEXT,
  image_url     TEXT,
  variants      JSONB,                            -- TCGdex variants 원본
  meta_raw      JSONB NOT NULL,                   -- 카드 메타 원본(pricing 제외)
  updated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX card_set_idx  ON card (set_id);
CREATE INDEX card_name_trgm ON card USING gin (name gin_trgm_ops);  -- pg_trgm, 검색용

-- 외부 마켓 상품 ID (Cardmarket idProduct, TCGPlayer productId)
CREATE TABLE card_source_ref (
  card_id      TEXT NOT NULL REFERENCES card(id) ON DELETE CASCADE,
  source       price_source NOT NULL,
  external_id  BIGINT NOT NULL,
  PRIMARY KEY (card_id, source)
);
```

## 4. 수집

```sql
CREATE TABLE tracked_card (
  card_id               TEXT PRIMARY KEY REFERENCES card(id) ON DELETE CASCADE,
  is_active             BOOLEAN NOT NULL DEFAULT true,
  added_reason          TEXT NOT NULL DEFAULT 'manual',   -- manual | set | analysis
  consecutive_failures  INTEGER NOT NULL DEFAULT 0,
  last_collected_at     TIMESTAMPTZ,
  last_error            TEXT,
  created_at            TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE collection_run (
  id              BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
  finished_at     TIMESTAMPTZ,
  target_count    INTEGER NOT NULL DEFAULT 0,
  success_count   INTEGER NOT NULL DEFAULT 0,
  failure_count   INTEGER NOT NULL DEFAULT 0,
  inserted_count  INTEGER NOT NULL DEFAULT 0,   -- 신규 snapshot 행 수
  error_summary   JSONB
);
```

## 5. 시세 (핵심)

소스 간 지표 이름이 다르므로 **반-정규화(semi-wide)** 방식: 공통 컬럼 + 소스별 nullable 컬럼.
장점: 차트 쿼리가 단순(`SELECT source_updated_at, market ...`), 소스 추가 시 컬럼만 추가.

```sql
CREATE TABLE price_snapshot (
  id                 BIGINT GENERATED ALWAYS AS IDENTITY,
  card_id            TEXT NOT NULL REFERENCES card(id),
  source             price_source NOT NULL,
  variant            TEXT NOT NULL CHECK (variant ~ '^[a-z0-9]+(-[a-z0-9]+)*$'),
  currency           CHAR(3) NOT NULL,                -- EUR | USD
  source_updated_at  TIMESTAMPTZ NOT NULL,            -- 상위 소스 갱신 시각 (시계열 x축)
  collected_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
  collection_run_id  BIGINT REFERENCES collection_run(id),

  -- 공통 대표가: 차트 기본 시리즈. cardmarket=trend, tcgplayer=market
  price              NUMERIC(12,2),

  -- 공통
  low                NUMERIC(12,2),
  -- tcgplayer
  mid                NUMERIC(12,2),
  high               NUMERIC(12,2),
  market             NUMERIC(12,2),
  direct_low         NUMERIC(12,2),
  -- cardmarket
  avg                NUMERIC(12,2),
  trend              NUMERIC(12,2),
  avg_1d             NUMERIC(12,2),
  avg_7d             NUMERIC(12,2),
  avg_30d            NUMERIC(12,2),

  raw                JSONB NOT NULL,

  PRIMARY KEY (id, source_updated_at),
  UNIQUE (card_id, source, variant, source_updated_at)
) PARTITION BY RANGE (source_updated_at);

-- 월 단위 파티션 (마이그레이션/스케줄러가 미리 생성)
CREATE TABLE price_snapshot_2026_12 PARTITION OF price_snapshot
  FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');

CREATE INDEX price_snapshot_series_idx
  ON price_snapshot (card_id, source, variant, source_updated_at DESC);
```

- `price` 컬럼은 소스마다 "대표가"를 하나로 맞춰, 차트/통계/MCP가 소스를 몰라도 동작하게 한다.
- 데이터량 추정: 추적 카드 1,000장 × 평균 3행/시간 × 24 × 365 ≈ 2,600만 행/년 → 월 파티션 + 오래된 파티션은 `price_daily`만 남기고 drop 가능.
- TimescaleDB를 쓸 수 있다면 `PARTITION BY` 대신 hypertable + continuous aggregate로 대체 가능 (스키마 동일).

## 6. 차트용 롤업

```sql
CREATE MATERIALIZED VIEW price_daily AS
SELECT
  card_id, source, variant, currency,
  date_trunc('day', source_updated_at) AS day,
  (array_agg(price ORDER BY source_updated_at))[1]      AS open,
  max(price)                                            AS high,
  min(price)                                            AS low,
  (array_agg(price ORDER BY source_updated_at DESC))[1] AS close,
  count(*)                                              AS samples
FROM price_snapshot
WHERE price IS NOT NULL
GROUP BY 1,2,3,4,5;

CREATE UNIQUE INDEX price_daily_pk ON price_daily (card_id, source, variant, day);
-- 수집 실행 종료 후: REFRESH MATERIALIZED VIEW CONCURRENTLY price_daily;
```

`interval=1h` 요청은 `price_snapshot`, `1d`/`1w`는 `price_daily`에서 읽는다.

## 7. 분석

```sql
CREATE TABLE analysis_job (
  id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  type             analysis_type NOT NULL,
  params           JSONB NOT NULL,          -- schema/json/analysis-job.schema.json 의 params
  status           job_status NOT NULL DEFAULT 'queued',
  priority         SMALLINT NOT NULL DEFAULT 0,
  requested_by     TEXT NOT NULL DEFAULT 'api',   -- api | scheduler
  attempts         SMALLINT NOT NULL DEFAULT 0,
  max_attempts     SMALLINT NOT NULL DEFAULT 3,
  available_at     TIMESTAMPTZ NOT NULL DEFAULT now(),  -- 재시도 백오프: 이 시각 이후에만 claim 가능
  lease_owner      TEXT,                    -- 하네스 worker id
  lease_expires_at TIMESTAMPTZ,
  last_error       JSONB,
  dedup_key        TEXT,                    -- type + 정규화된 params 해시
  created_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
  started_at       TIMESTAMPTZ,
  finished_at      TIMESTAMPTZ
);
CREATE INDEX analysis_job_queue_idx ON analysis_job (priority DESC, available_at)
  WHERE status = 'queued';
-- 같은 요청이 진행 중이면 새로 만들지 않고 기존 job을 반환
CREATE UNIQUE INDEX analysis_job_dedup_idx ON analysis_job (dedup_key)
  WHERE status IN ('queued', 'running');

CREATE TABLE analysis_result (
  id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  job_id           UUID NOT NULL UNIQUE REFERENCES analysis_job(id),
  type             analysis_type NOT NULL,
  schema_version   TEXT NOT NULL,
  subject_card_ids TEXT[] NOT NULL DEFAULT '{}',   -- 카드별 조회용
  subject_set_id   TEXT,
  window_from      TIMESTAMPTZ NOT NULL,
  window_to        TIMESTAMPTZ NOT NULL,
  summary          TEXT NOT NULL,
  sentiment        TEXT NOT NULL,            -- bullish | bearish | neutral | mixed
  confidence       NUMERIC(3,2) NOT NULL,    -- 0.00 ~ 1.00
  body             JSONB NOT NULL,           -- analysis-result.schema.json 전체
  model            JSONB NOT NULL,           -- 모델/프롬프트/하네스 버전
  created_at       TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX analysis_result_cards_idx ON analysis_result USING gin (subject_card_ids);
CREATE INDEX analysis_result_created_idx ON analysis_result (created_at DESC);
```

- `body`에 전체 결과를 두고, 목록/필터에 필요한 필드만 컬럼으로 끌어올린다.
- 작업 claim 쿼리는 [protocol/harness.md](../protocol/harness.md#2-작업-lease-프로토콜) 참고.
