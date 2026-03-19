---
description: 데이터 품질 점검 — dbt test + ClickHouse 이상치 확인
---

데이터 품질을 점검합니다:

1. `ch_data_quality()`로 오늘 crypto_trades 품질 확인
   - null 컬럼 확인
   - 중복률 확인 (정상: 0.006% 이하)
   - 시간별 갭 확인 (빠진 시간대 없는지)
   - 5개 마켓 커버리지 확인 (BTC/ETH/SOL/XRP/DOGE)

2. dbt test 실행 가이드:
   ```bash
   cd ~/cdc-realtime-pipeline/dbt_cdc_pipeline && dbt test --profiles-dir .
   ```
   - 실패 시 dbt-workflow 스킬 참조

3. `ch_slow_queries(hours=24)`로 느린 쿼리 확인
   - dbt 모델이 풀 스캔하고 있으면 최적화 필요
