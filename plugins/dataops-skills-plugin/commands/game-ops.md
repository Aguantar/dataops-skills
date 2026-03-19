---
description: Circuit Connect 게임 운영 분석
---

Circuit Connect 게임 데이터를 분석합니다:

1. `ch_list_tables(database="circuit_connect")`로 테이블 확인
2. `ch_query`로 분석 쿼리 실행 (database="circuit_connect"):
   - 유저 현황: `SELECT count(DISTINCT user_key), count() FROM fact_sessions`
   - 스테이지 난이도: `SELECT * FROM mv_stage_difficulty ORDER BY clear_rate ASC`
   - A/B 테스트: game-analytics 스킬의 A/B 테스트 쿼리 참조

상세 분석 절차는 game-analytics 스킬을 참조하세요.
