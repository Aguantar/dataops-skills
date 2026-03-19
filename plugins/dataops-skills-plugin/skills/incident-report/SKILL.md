---
description: 장애 타임라인 정리 및 인시던트 리포트 생성
---

# 인시던트 리포트 생성

이 스킬은 파이프라인 장애 발생 시 타임라인을 정리하고 마크다운 리포트를 생성합니다.

## 리포트 작성 절차

### Step 1: 장애 시각 특정

1. `ch_data_quality`로 데이터 갭 확인 — 어느 시간대에 데이터가 빠졌는지
2. `kafka_consumer_lag`로 lag 급증 시점 추정
3. `ch_pipeline_latency`로 레이턴시 이상 구간 확인

### Step 2: 원인 추적

1. Flink 로그 확인: `docker logs cdc-flink-taskmanager --since "2026-03-19T00:00:00"`
2. ClickHouse 에러 확인: `docker logs cdc-clickhouse --since "..."`
3. Kafka broker 상태: `kafka_broker_status`

### Step 3: 리포트 생성

templates/incident-template.md를 기반으로 작성합니다.

## 리포트 품질 기준

- 타임라인은 분 단위까지 정확하게
- 근본 원인은 "왜"를 3번 물어보는 방식 (5 Whys)
- 재발 방지 조치는 구체적인 코드/설정 변경까지
- 참고 사례: 2026-02-21 장애 리포트 (docs/06-phase6-record.md)
