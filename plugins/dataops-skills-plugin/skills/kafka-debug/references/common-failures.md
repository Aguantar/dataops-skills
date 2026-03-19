# Kafka 관련 주요 장애 사례

## 장애 1: MySQL DELETE → Debezium tombstone → Flink NPE (50시간 다운)

- 발생: 2026-02-21 04:00 ~ 02-23 02:21 (약 50시간)
- 원인: MySQL Event Scheduler가 50K건 DELETE → Debezium이 tombstone 메시지 (value=null) 생성 → Flink SimpleStringSchema가 null 처리 불가 → NullPointerException → Job FAILED
- 근본 원인 3가지 동시:
  1. SimpleStringSchema가 null byte 처리 불가
  2. CdcEventParser가 DELETE(op=d) 미처리
  3. Flink restart 전략 미설정 (에러 즉시 FAILED)
- 해결: NullSafeStringSchema 구현, DELETE 스킵, fixedDelayRestart(3, 10초), MySQL cleanup 분산(매시간 25K)
- 출처: cdc-realtime-pipeline/docs/06-phase6-record.md

## 장애 2: Flink Checkpoint Offset 복원 문제

- 현상: Kafka offset 리셋해도 Flink가 과거 offset으로 회귀
- 원인: Flink checkpoint가 consumer group보다 우선
- 해결: checkpoint 삭제 먼저 → offset 리셋 → Job 재제출
- 교훈: Flink offset 관리는 checkpoint 우선, consumer group 리셋만으로 불충분
- 출처: cdc-realtime-pipeline/README.md 이슈 2

## 장애 3: Kafka Cluster ID 불일치

- 현상: Broker 재시작 시 ClusterIdMismatch로 기동 실패
- 원인: Docker volume 재생성 시 기존 meta.properties와 충돌
- 해결: startup.sh에서 Connect 내부 토픽 자동 재생성 로직 추가
- 출처: cdc-realtime-pipeline/README.md 이슈 4
