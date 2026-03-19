---
description: ClickHouse 운영 — 파티션 관리, 쿼리 최적화, 디스크 관리
---

# ClickHouse 운영 진단 트리

이 스킬은 ClickHouse 운영 시 자주 겪는 문제의 진단 절차를 안내합니다.
실제 CDC 파이프라인 (20M+ rows, 615MiB) 운영 경험 기반입니다.

## 현재 클러스터 구성

- ClickHouse 단일 노드 (cdc-clickhouse 컨테이너)
- 메모리 제한: 1.25GB (docker stats 기준 ~900MB 사용)
- 데이터베이스 2개: cdc_pipeline (12 테이블), circuit_connect (14 테이블)

## 진단 시작: 어떤 문제인가?

### 분기 1: 쿼리가 느리다

1. `ch_explain_query`로 실행 계획 분석
2. 확인 포인트:
   - **파티션 프루닝이 안 되고 있는가?**
     - crypto_trades는 `toYYYYMM(source_ts)`로 파티션됨
     - WHERE에 source_ts 조건이 없으면 전체 파티션 스캔 (615MiB)
     - 해결: `WHERE source_ts >= '2026-03-01'` 추가
   - **정렬 키를 활용하고 있는가?**
     - crypto_trades 정렬 키: (market, source_ts, trade_id)
     - market 조건을 먼저 넣으면 인덱스 효율 향상
   - **사전 집계 테이블을 쓸 수 있는가?**
     - 시간별 집계 → int_ohlcv_1h (3.6K rows vs 20M+ rows)
     - 일별 집계 → int_ohlcv_daily (165 rows)
     - 일별 요약 → mart_daily_summary (165 rows)

3. `ch_slow_queries`로 실제 느린 쿼리 확인
   - 실측: dbt 쿼리가 20M rows 풀 스캔하는 경우 발견됨

### 분기 2: 데이터가 안 들어온다

1. `ch_data_quality`로 최근 데이터 확인
   - freshness: 마지막 데이터 시각, 분 단위 지연
   - market_coverage: 5개 마켓(BTC/ETH/SOL/XRP/DOGE) 전부 들어오는지
2. 마켓이 누락되면 → 상위 파이프라인 확인
   - kafka-debug 스킬로 consumer lag 확인
   - Flink Job 상태 확인 (flink-ops 스킬)

### 분기 3: 디스크 부족

1. `ch_disk_usage`로 테이블별 사용량 확인
2. 현재 상태:
   - crypto_trades: 615MiB (전체의 97%)
   - TTL: 365일 (toDateTime(source_ts) + INTERVAL 365 DAY)
   - 파티션: 월별 (202602: 296MiB, 202603: 333MiB)
3. 대응:
   - TTL이 적용되어 365일 지난 데이터는 자동 삭제됨
   - 즉시 공간 확보: `OPTIMIZE TABLE crypto_trades FINAL`
   - parts 수가 50개 초과 시에도 OPTIMIZE 권장

### 분기 4: UTC/KST 시간대 이슈

Airflow 스케줄링에서 실제로 겪은 문제:

- **Airflow daily_pipeline**: `schedule_interval="0 16 * * *"` (UTC) = KST 01:00
- `data_interval_start`가 ds이므로, ds가 곧 리포트 대상일
- **초기 실수**: `ds_add(ds, 1)`로 미래 날짜를 리포트 대상으로 잡음
- **교훈**: Airflow에서 UTC로 스케줄하면 `ds` 변수가 자동으로 전날 날짜가 됨

ClickHouse 쿼리 시:
- source_ts는 UTC 기준
- KST 기준으로 집계하려면: `toDate(source_ts + INTERVAL 9 HOUR)` 또는 `toTimeZone(source_ts, 'Asia/Seoul')`

## dbt 모델 계층 (참고)

```
crypto_trades (원본, 20M+ rows)
  → stg_trades (View: 정제)
    → int_ohlcv_1h (시간봉 OHLCV)
    → int_ohlcv_daily (일봉 OHLCV)
      → mart_daily_summary (일별 요약)
      → mart_volume_spike (거래량 급증)
      → mart_alert_rate (이상탐지 비율)
```

집계 쿼리 시 crypto_trades 대신 적절한 중간/마트 테이블을 사용하면 성능이 크게 향상됩니다.
