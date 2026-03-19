---
description: 장애 대응 워크플로우 시작
---

장애가 발생했습니다. 다음 순서로 대응합니다:

## 즉시 확인 (1분 이내)

1. `kafka_consumer_lag`로 lag 상태 확인
2. `ch_pipeline_latency(period="10m")`로 최근 레이턴시 확인
3. `kafka_broker_status`로 브로커 상태 확인

## 원인 추적

- lag 급증 → kafka-debug 스킬의 진단 트리
- Flink Job FAILED → flink-ops 스킬의 복구 절차
- ClickHouse 적재 중단 → clickhouse-ops 스킬

## 복구 후

incident-report 스킬로 인시던트 리포트를 작성합니다.
templates/incident-template.md를 사용하세요.
