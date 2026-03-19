---
description: Kafka consumer lag 급증 원인 추적 및 파이프라인 장애 진단
---

# Kafka 디버깅 진단 트리

이 스킬은 Kafka consumer lag 급증 시 원인을 추적하는 절차를 안내합니다.
실제 CDC 파이프라인 운영에서 겪은 장애를 기반으로 작성되었습니다.

## 진단 시작: consumer lag이 비정상인가?

`kafka_consumer_lag` MCP 도구로 현재 lag을 확인합니다.

### 분기 1: Flink consumer group (flink-cdc-consumer, flink-circuit-connect)

- **no active members + lag < 1000** → 정상입니다.
  - Flink는 consumer group 프로토콜이 아닌 checkpoint 기반 offset 관리를 사용합니다.
  - consumer group에 active member로 등록되지 않는 것이 정상 동작입니다.

- **no active members + lag >= 1000 → Flink Job이 죽었을 가능성이 높습니다.**
  - 이 패턴은 2026-02-21에 발생한 50시간 장애와 동일합니다.
  - 확인 순서:
    1. Flink JobManager UI (http://flink-jobmanager:8081) 에서 Job 상태 확인
    2. FAILED 상태라면 → 분기 1-A로
    3. RUNNING 상태인데 lag이 쌓인다면 → 분기 1-B로

#### 분기 1-A: Flink Job이 FAILED

원인 확인:
```bash
docker logs cdc-flink-taskmanager --tail 100
```

**NullPointerException + "CdcEventParser"가 보이면:**
- MySQL에서 대량 DELETE가 실행되었을 가능성이 높습니다.
- Debezium이 DELETE 이벤트와 함께 tombstone 메시지 (value=null)를 생성합니다.
- 이 문제는 NullSafeStringSchema로 해결되었지만, 유사한 null 메시지 문제가 재발할 수 있습니다.
- 확인: MySQL Event Scheduler 실행 이력, Debezium connector 상태

**복구 절차 (순서 중요):**
1. Flink checkpoint 삭제 — 반드시 먼저 해야 합니다
   ```bash
   docker exec cdc-flink-jobmanager rm -rf /opt/flink/checkpoints/*
   docker exec cdc-flink-taskmanager rm -rf /opt/flink/checkpoints/*
   ```
2. Kafka consumer group offset을 latest로 리셋
   ```bash
   docker exec cdc-kafka-1 kafka-consumer-groups \
     --bootstrap-server kafka-1:29092 \
     --group flink-cdc-consumer \
     --topic cdc.crypto_db.crypto_trades \
     --reset-offsets --to-latest --execute
   ```
3. Flink Job 재제출
   ```bash
   docker exec cdc-flink-jobmanager flink run -d \
     /opt/flink/usrlib/flink-cdc-job-1.0.0.jar
   ```

**주의: consumer group offset 리셋만으로는 안 됩니다.**
Flink가 재시작하면 checkpoint에 저장된 과거 offset으로 회귀합니다.
checkpoint가 consumer group보다 우선순위가 높기 때문입니다.
이것은 2026-02-21 장애 복구 시 실제로 겪은 문제입니다.

#### 분기 1-B: Flink Job은 RUNNING인데 lag이 쌓임

- backpressure 가능성: Flink UI에서 Task별 backpressure 확인
- ClickHouse 쓰기 지연: ClickHouse container 상태 및 disk 확인
- Kafka 자체 문제: `kafka_broker_status`로 under-replicated 파티션 확인

### 분기 2: ClickHouse Kafka engine group (clickhouse-circuit-connect 등)

- **no active members → ClickHouse 컨테이너가 다운되었을 가능성**
  ```bash
  docker ps | grep cdc-clickhouse
  docker logs cdc-clickhouse --tail 50
  ```

- **active members 있는데 lag 쌓임 → ClickHouse 쓰기 성능 문제**
  - `ch_disk_usage`로 디스크 여유 확인
  - `ch_slow_queries`로 쓰기를 방해하는 느린 쿼리 확인

### 분기 3: Kafka broker 자체 문제

`kafka_broker_status`로 확인:

- **broker < 3** → Docker volume 재생성으로 인한 ClusterIdMismatch 가능성
  - 해결: 해당 broker의 data volume 확인, meta.properties 충돌 제거
- **under-replicated partitions** → broker 간 네트워크 또는 디스크 문제
  - `kafka_topic_info`로 해당 토픽의 ISR 확인
  - ISR < min.insync.replicas (=2) 이면 쓰기 실패 발생 중

## 참고

- 이 진단 트리는 references/ 폴더의 상세 문서를 참조합니다.
- MCP 도구 `kafka_consumer_lag`, `kafka_broker_status`, `kafka_topic_info`와 함께 사용하세요.
