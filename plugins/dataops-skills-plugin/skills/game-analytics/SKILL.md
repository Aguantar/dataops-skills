---
description: Circuit Connect 게임 분석 워크플로우
---

# Circuit Connect 게임 분석

이 스킬은 Circuit Connect (앱인토스 배포 퍼즐 게임) 데이터 분석 절차를 안내합니다.
74명 유저, ClickHouse circuit_connect DB 기반입니다.

## 데이터 소스

### fact_sessions (322 rows)
- 게임 세션 단위 집계
- 컬럼: user_key, session_id, duration_ms, total_events, stage_clears, stage_fails, total_score, primary_mode, distinct_stages, avg_clear_time_ms, universal_used, navigations
- 정렬 키: (user_key, session_start)

### game_events (7.4K rows)
- 원시 이벤트 (클릭, 스테이지 클리어, 만능블럭 사용 등)
- 파티션: toYYYYMM(event_date)
- 정렬 키: (event_type, user_key, timestamp)

### game_alerts
- Flink 이상 탐지 알림
- 규칙: IMPOSSIBLE_CLEAR (<500ms), RAPID_FIRE (60초 내 20건+), SCORE_OVERFLOW

### dim_users (162 rows), dim_leaderboard (62 rows)
- ClickHouse Kafka 엔진으로 Debezium CDC 직접 수신

## 분석 워크플로우

### 1. 유저 현황 파악

```sql
SELECT
  count(DISTINCT user_key) as total_users,
  count() as total_sessions,
  avg(duration_ms) / 1000 as avg_session_sec,
  avg(stage_clears) as avg_clears_per_session
FROM circuit_connect.fact_sessions
```

### 2. 스테이지별 난이도 분석

```sql
-- mv_stage_difficulty 활용
SELECT * FROM circuit_connect.mv_stage_difficulty
ORDER BY clear_rate ASC
```

### 3. A/B 테스트 분석 (만능블럭 가이드)

v0.2.0에서 구현한 A/B 테스트:
- A그룹: 기존 (만능블럭 가이드 없음)
- B그룹: 만능블럭 사용법 상시 노출
- 그룹 분할: `cityHash64(user_key) % 2` (ClickHouse 쿼리 시점 계산)

```sql
SELECT
  cityHash64(user_key) % 2 AS ab_group,
  countIf(event_type = 'universal_block_used') / countDistinct(user_key) AS usage_per_user
FROM circuit_connect.game_events
WHERE event_date >= '2026-03-18'
GROUP BY ab_group
```

### 4. 이상 유저 탐지

```sql
SELECT user_key, alert_type, count() as alert_count
FROM circuit_connect.game_alerts
GROUP BY user_key, alert_type
HAVING alert_count >= 3
ORDER BY alert_count DESC
```

## MCP 도구 활용

- `ch_query` — 위 쿼리들을 실행 (database: "circuit_connect")
- `ch_table_schema` — fact_sessions, game_events 스키마 확인
- `ch_list_tables` — circuit_connect DB 전체 테이블 확인
