---
description: dbt 워크플로우 — run → test → 실패 분기 → 수정 절차
---

# dbt 워크플로우 진단 트리

이 스킬은 dbt 실행 시 발생하는 문제의 진단 절차를 안내합니다.
실제 CDC 파이프라인의 dbt 프로젝트 (6 models, 17 tests) 기반입니다.

## 현재 dbt 프로젝트 구성

- 위치: `~/cdc-realtime-pipeline/dbt_cdc_pipeline/`
- 프로필: `profiles.yml` (ClickHouse HTTP API, localhost:8123)
- Airflow 통합: `daily_pipeline.py` DAG에서 매일 01:00 KST 실행
- 모델 6개, 테스트 17개

## 모델 계층

```
staging/
  └─ stg_trades (View) — crypto_trades 원본 정제

intermediate/
  ├─ int_ohlcv_1h (Table) — 시간별 OHLCV
  └─ int_ohlcv_daily (Table) — 일별 OHLCV

marts/
  ├─ mart_daily_summary (Table) — 일별 요약 리포트
  ├─ mart_volume_spike (Table) — 거래량 급증 탐지
  └─ mart_alert_rate (Table) — 이상탐지 알림 비율
```

## 워크플로우: dbt run → test → 판단

### Step 1: dbt run

```bash
cd ~/cdc-realtime-pipeline/dbt_cdc_pipeline
dbt run --profiles-dir .
```

**실패 시 확인:**
- ClickHouse 연결 오류 → `docker ps | grep cdc-clickhouse` 확인
- SQL 에러 → 에러 메시지에서 모델 파일 확인 → `models/` 아래 SQL 수정

### Step 2: dbt test

```bash
dbt test --profiles-dir .
```

**실패 시 분기:**

#### 테스트 유형별 대응

- **not_null 실패** → 원본 데이터에 null이 유입됨
  - `ch_data_quality`로 null 컬럼 확인
  - 원인: Flink 파서의 null-safe 처리 누락 또는 새 필드 추가

- **unique 실패** → 중복 데이터
  - `ch_data_quality`로 duplicate_pct 확인
  - 원인: Flink Job 재시작 시 이미 처리한 데이터 재처리
  - 현재 중복률: 0.006% 이하 (정상 범위)

- **accepted_values 실패** → 예상 외 값
  - market 컬럼에 새 코인 추가 등
  - 확인: `SELECT DISTINCT market FROM crypto_trades` 실행

- **custom test 실패** → 비즈니스 로직 위반
  - `ch_query`로 해당 조건 직접 확인

### Step 3: Airflow에서의 dbt 실행

Airflow `daily_pipeline.py`에서의 실행 순서:
1. dbt run (전체 모델 빌드)
2. 코인별 품질 검증 (Dynamic Task Mapping — 5개 코인 병렬)
3. Quality gate (통과/실패 판단)
4. 일일 리포트 (Slack 전송)

**UTC/KST 주의:**
- Airflow 스케줄: `0 16 * * *` (UTC) = KST 01:00
- `ds` 변수가 리포트 대상일 (전날)
- `ds_add(ds, 1)` 사용하지 않음 — 이건 초기에 실수했던 패턴

## dbt docs

```bash
dbt docs generate --profiles-dir .
dbt docs serve --profiles-dir . --port 8090
```
