---
description: CDC 파이프라인 전체 상태 점검
---

파이프라인 상태를 종합 점검합니다. 다음 순서로 확인하세요:

1. `kafka_broker_status`로 Kafka 클러스터 상태 확인 (브로커 3개, under-replicated 없는지)
2. `kafka_consumer_lag`로 모든 consumer group lag 확인
3. `ch_pipeline_latency(period="1h")`로 CDC 레이턴시 확인 (정상: source→cdc p50=3ms)
4. `ch_data_quality()`로 오늘 데이터 품질 확인 (5개 마켓 전부 들어오는지)
5. `ch_disk_usage()`로 디스크 여유 확인

문제가 발견되면 해당 스킬의 진단 트리를 따르세요:
- Kafka 문제 → kafka-debug 스킬
- Flink 문제 → flink-ops 스킬
- ClickHouse 문제 → clickhouse-ops 스킬
