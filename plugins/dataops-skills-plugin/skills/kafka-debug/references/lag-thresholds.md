# Consumer Lag 임계값 근거

## 실측 데이터 (2026-03-19)

| Consumer Group | 정상 시 lag | 비고 |
|---------------|-----------|------|
| flink-cdc-consumer | 100~200 | checkpoint 간격에 따른 정상 지연 |
| clickhouse-* | 0 | ClickHouse Kafka 엔진은 거의 실시간 |
| flink-circuit-connect | 0 | Circuit Connect 트래픽이 적어서 |

## 임계값

- WARNING: 1,000/파티션 — 정상 운영 시 수백 이하이므로, 1000 초과는 비정상 신호
- CRITICAL: 10,000/파티션 — 2026-02-21 장애 시 lag이 수만 단위로 급증한 패턴

## 장애 시 관측된 패턴 (2026-02-21)

```
04:00:00 — MySQL DELETE 50,000건 실행
04:00:33 — Flink NPE → Job FAILED
04:00:36 ~ 02-23 02:21:00 — lag이 50시간 동안 계속 쌓임
```

이 기간 동안 flink-cdc-consumer의 파티션당 lag은 수십만 건까지 증가했을 것으로 추정
(일 적재량 ~580K건 ÷ 3파티션 = 파티션당 ~193K건/일)
