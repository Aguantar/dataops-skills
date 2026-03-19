# ClickHouse 파티션 관리

## 현재 파티션 구성 (2026-03-19)

### crypto_trades
- 파티션 키: toYYYYMM(source_ts)
- 현재 파티션: 202602 (10.7M rows, 296MiB), 202603 (10.4M rows, 333MiB)
- TTL: 365일
- 파트 수: 12개

### anomaly_alerts
- 파티션 키: toYYYYMM(detected_at)
- 5개 파트

### trade_aggregations
- 파티션 키: toYYYYMM(window_start)
- 6개 파트

## 파티션 프루닝

WHERE 절에 파티션 키 컬럼을 포함하면 불필요한 파티션을 건너뜁니다.
```sql
-- 좋은 예: 202603 파티션만 스캔
SELECT * FROM crypto_trades WHERE source_ts >= '2026-03-01'

-- 나쁜 예: 전체 파티션 스캔 (615MiB)
SELECT * FROM crypto_trades WHERE market = 'KRW-BTC'
```

## OPTIMIZE 명령

파트가 과도하게 많을 때 (50개 초과):
```sql
OPTIMIZE TABLE crypto_trades FINAL
```
주의: FINAL은 모든 파트를 강제 머지하므로 디스크 I/O 부하가 큽니다. 서비스 부하가 낮은 시간에 실행하세요.
