---
description: Flink Job 관리 — 장애 복구, checkpoint 관리, 재시작 절차
---

# Flink 운영 진단 트리

이 스킬은 Flink Job 장애 시 복구 절차와 checkpoint 관리를 안내합니다.
실제 CDC 파이프라인 (2 Flink Jobs: CDC + Circuit Connect) 운영 경험 기반입니다.

## 현재 클러스터 구성

- Flink JobManager: 1대 (cdc-flink-jobmanager)
- Flink TaskManager: 1대 (cdc-flink-taskmanager), 3 task slots
  - Slot 1-2: CDC 파이프라인 Job (crypto_trades)
  - Slot 3: Circuit Connect Job (game-events)
- 메모리: TaskManager ~285MB, JobManager ~157MB

## 진단 시작: Flink Job 상태 확인

```bash
# Flink REST API로 Job 목록 확인
curl -s http://localhost:8081/jobs | python3 -m json.tool
```

### 분기 1: Job이 RUNNING

정상입니다. 추가 확인:
- `ch_pipeline_latency`로 end-to-end 레이턴시 확인
- 정상 기준: source→cdc p50=3ms, e2e p50 < 2초

### 분기 2: Job이 FAILED

1. **에러 로그 확인**
   ```bash
   docker logs cdc-flink-taskmanager --tail 200
   ```

2. **NullPointerException이면** → MySQL DELETE/tombstone 문제 가능성
   - kafka-debug 스킬의 "분기 1-A" 참조

3. **OutOfMemoryError이면** → TaskManager 메모리 부족
   - docker-compose.yml에서 taskmanager.memory.process.size 확인
   - 현재 설정: 1.25GB (docker stats 기준 ~285MB 사용 중, 여유 있음)

4. **복구 절차:**
   ```bash
   # 1. checkpoint 삭제
   docker exec cdc-flink-jobmanager rm -rf /opt/flink/checkpoints/*
   docker exec cdc-flink-taskmanager rm -rf /opt/flink/checkpoints/*

   # 2. Job 재제출
   docker exec cdc-flink-jobmanager flink run -d \
     /opt/flink/usrlib/flink-cdc-job-1.0.0.jar
   ```

### 분기 3: Job이 RESTARTING

- Flink restart 전략: fixedDelayRestart(3회, 10초 간격)
- 3회 이내 복구되면 정상
- 3회 실패 후 FAILED → 분기 2로

## Checkpoint 관리

### checkpoint가 계속 실패하면

```bash
# checkpoint 이력 확인 (Flink REST API)
curl -s http://localhost:8081/jobs/<job-id>/checkpoints | python3 -m json.tool
```

- checkpoint timeout → source 처리량이 checkpoint 간격보다 큼
- checkpoint 크기 급증 → state가 비정상적으로 커짐 (메모리 누수 가능성)

### checkpoint vs consumer group offset 우선순위

이것은 Flink 운영의 핵심 개념입니다:

1. Flink Job이 checkpoint에서 복원될 때, **checkpoint에 저장된 Kafka offset**을 사용합니다
2. Kafka consumer group의 committed offset은 **무시됩니다**
3. 따라서 `kafka-consumer-groups --reset-offsets`만으로는 offset을 바꿀 수 없습니다
4. offset을 바꾸려면: checkpoint 삭제 → OffsetsInitializer.latest() 설정 → Job 재제출

이 사실은 2026-02-21 장애 복구 시 실제로 확인된 동작입니다.

## Flink Job 재빌드 (코드 수정 시)

```bash
# Flink Job JAR 빌드 (Maven)
cd cdc-realtime-pipeline/flink
./build-flink-job.sh

# 결과: flink/target/flink-cdc-job-1.0.0.jar
# → docker volume으로 JobManager에 마운트됨
```

## 현재 Flink Job의 처리 구조

### CDC Pipeline Job
```
KafkaSource (cdc.crypto_db.crypto_trades, 3 partitions)
  → NullSafeStringSchema (tombstone 방어)
  → filter(null 제거)
  → CdcEventParser (DELETE 스킵, null-safe)
  → 분기:
    ├─ ClickHouseRawSink (crypto_trades 테이블)
    ├─ TradeAggregator (5분 윈도우) → ClickHouseAggSink
    └─ AnomalyDetector (4규칙, RAPID_TRADES 비활성화) → ClickHouseAlertSink
```

### Circuit Connect Job
```
KafkaSource (game-events, 4 partitions)
  → 분기:
    ├─ DuplicateFilter (event_id 기반, TTL 1시간)
    ├─ LatencyMonitor (30초+ 지연 감지)
    ├─ SessionAggregator (5분 갭 세션 윈도우)
    └─ AnomalyDetector (IMPOSSIBLE_CLEAR, RAPID_FIRE, SCORE_OVERFLOW)
```
