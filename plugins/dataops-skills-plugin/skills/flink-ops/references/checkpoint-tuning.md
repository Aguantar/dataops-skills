# Flink Checkpoint 운영 참고

## 현재 설정

- Restart 전략: fixedDelayRestart(3회, 10초 간격)
- Starting offsets: OffsetsInitializer.latest()
- Checkpoint 저장 위치: /opt/flink/checkpoints/ (JobManager + TaskManager 양쪽)

## Restart 전략이 없었을 때 (장애 전)

- 기본값: 에러 발생 시 즉시 FAILED (재시도 없음)
- 일시적 에러에도 Job 전체가 즉사
- 2026-02-21 장애의 원인 중 하나

## 교훈

- Flink restart 전략은 반드시 명시적으로 설정해야 합니다
- latest offset은 장애 복구 시 "문제 구간을 건너뛰는" 용도로 사용합니다
- checkpoint 삭제 없이 offset 리셋은 효과 없습니다
