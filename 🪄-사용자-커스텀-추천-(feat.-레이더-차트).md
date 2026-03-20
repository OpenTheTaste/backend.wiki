## 화면

| 커스텀 설정 화면 | 커스텀 설정 반영된 추천 리스트 제공 화면 |
| :---: | :---: |
| <img width="512" height="288" alt="image" src="https://github.com/user-attachments/assets/1135e202-2bb9-465b-8e6d-0f0c6e10749c" /> | <img width="512" height="288" alt="image" src="https://github.com/user-attachments/assets/f9cc3a28-8b03-42ea-9ea3-1586f60c48a1" /> |

<br>

## 커스텀 설정 값 소개
### 1. 대중성

- 북마크 수 순서

```sql
  SELECT m.id AS media_id,
         ROUND(PERCENT_RANK() OVER (ORDER BY m.bookmark_count) * 100, 2) AS popularity
  FROM media m
  WHERE m.status = 'ACTIVE' AND m.public_status = 'PUBLIC';
```

<br>

### 2. 몰입도

- 단편 / 시리즈 5:5 비율로 줄 것임
    - 단편: position sec / duration > 80% → true
    - 시리즈: SUM(position sec) / SUM(에피소드의 총 영상 시간) > 80% → true

**정의 정리**

- 단편(Contents, series_id IS NULL): position_sec / duration > 80%인 비율
- 시리즈: 사용자별 SUM(position_sec) / SUM(에피소드 duration) > 80%인 비율

단순 평균 완료율보다 "80% 이상 완주한 사용자 비율" 이 더 의미 있다. "> 80% → true"로 boolean 판정이므로, 이 비율이 raw 값이 된다.

```sql
-- 단편 몰입도: 80% 이상 시청한 사용자 비율
  SELECT c.media_id,
         COUNT(CASE WHEN p.position_sec / c.duration >= 0.8 THEN 1 END)
           / COUNT(*) AS completion_rate
  FROM playback p
  JOIN contents c ON p.contents_id = c.id
  WHERE c.series_id IS NULL
    AND c.duration > 0
    AND p.status = 'ACTIVE'
  GROUP BY c.media_id;

  -- 시리즈 몰입도: 사용자별 전체 에피소드 누적 완료율 기준
  SELECT s.media_id,
         COUNT(CASE WHEN user_agg.total_watched / user_agg.total_duration >= 0.8 THEN 1 END)
           / COUNT(*) AS completion_rate
  FROM (
      SELECT c.series_id,
             p.member_id,
             SUM(p.position_sec)  AS total_watched,
             SUM(c.duration)      AS total_duration
      FROM playback p
      JOIN contents c ON p.contents_id = c.id
      WHERE c.series_id IS NOT NULL
        AND c.duration > 0
        AND p.status = 'ACTIVE'
      GROUP BY c.series_id, p.member_id
  ) user_agg
  JOIN series s ON user_agg.series_id = s.id
  GROUP BY s.media_id;

```

두 결과를 UNION한 뒤 PERCENT_RANK() OVER (ORDER BY completion_rate) 적용한다.

**왜 "완주 비율"인가?**
평균 완료율(예: 62%)은 해석이 모호하다. "시청자 중 몇 %가 끝까지 봤는가"가 몰입도의 본질에 가깝다.

<br>

### 3. 마니아

- 시청 이력 개수 대비 북마크 수의 비율이 높은 수
    - 시청 이력이 없는 미디어(시리즈/콘텐츠) 제외

**정의**

시청이력이 없는 미디어 제외 → bookmark_count / viewer_count

시리즈의 경우 한 명이 에피소드 하나 혹은 여러 개 봤더라도 여전히 한 명으로 카운트한다.
→ 에피소드 수로 카운트하면 시리즈가 길수록 분모가 커져서 비율이 낮아진다. 그러면 에피소드 많은 시리즈가 무조건 불리해지기 때문이다.

```sql
  -- 단편
  SELECT c.media_id,
         m.bookmark_count / COUNT(DISTINCT wh.member_id) AS mania_ratio
  FROM watch_history wh
  JOIN contents c ON wh.contents_id = c.id
  JOIN media m ON c.media_id = m.id
  WHERE c.series_id IS NULL
    AND wh.status = 'ACTIVE'
    AND m.status = 'ACTIVE'
  GROUP BY c.media_id, m.bookmark_count;

  -- 시리즈
  SELECT s.media_id,                                          -- ④ 시리즈의 media_id (=10)
         m.bookmark_count / COUNT(DISTINCT wh.member_id)      -- ⑤ 8 / 5 = 1.6
  FROM watch_history wh                                       -- ① 시청이력에서 출발
  JOIN contents c ON wh.contents_id = c.id                    -- ② 어떤 에피소드를 봤는지
  JOIN series s ON c.series_id = s.id                         -- ③ 그 에피소드가 속한 시리즈
  JOIN media m ON s.media_id = m.id                           -- ④ 시리즈의 media (bookmark_count 획득)
  WHERE wh.status = 'ACTIVE'
    AND m.status = 'ACTIVE'
  GROUP BY s.media_id, m.bookmark_count;                      -- ⑥ 시리즈 단위로 집계
```

UNION 후 PERCENT_RANK() OVER (ORDER BY mania_ratio)을 적용한다.

**왜 이 공식?**
단순 bookmark_count는 대중성과 겹친다. "**본 사람 중** 북마크까지 한 비율"은 소수 코어 팬의 충성도를 드러낸다. viewer가 10명인데 8명이 북마크했으면 마니아 콘텐츠다.

**엣지 케이스:**
 viewer_count = 0인 미디어는 이미 watch_history JOIN에서 자연 제거된다. mania_ratio가 없는 미디어는 media_metrics에 mania = 0으로 저장.

<br>

### 4. 최신성

- media의 CREATED_AT 기준
    - 업로드 → DB INSERT → 트랜스코딩 이므로 상태 확인 후 트랜스코딩까지 끝난 미디어에만 적용

```sql
 SELECT m.id AS media_id,
         ROUND(PERCENT_RANK() OVER (ORDER BY m.created_date) * 100, 2) AS recency
  FROM media m
  WHERE m.status = 'ACTIVE' AND m.public_status = 'PUBLIC';

```

 **PERCENT_RANK(ORDER BY created_date ASC)** 
  → 가장 최신 미디어 = 100에 가까움.

**감쇠 함수를 쓰지 않는 이유:** 
PERCENT_RANK 자체가 상대 순위이므로, 콘텐츠가 추가될수록 옛날 콘텐츠의 rank가 자동으로 내려간다. 별도 EXP(-λ * days) 없이도 감쇠 효과가 발생한다. 감쇠 함수는 콘텐츠 수가 매우 적을 때(편차가 과하게 벌어질 때)만 고려하면 된다.      

<br>

### 5. 재시청률

- 시청 이력 (A)
- (시청 이력의) 업데이트 횟수 (B)
- B / A + B


```sql
-- A = 고유 시청자 수 (playback 기준)
-- B = 총 재시청 횟수 = SUM(view_count) - COUNT(*) (첫 시청 제외)
-- re_watch_rate = B / (A + B) = (SUM(view_count) - COUNT(*)) / SUM(view_count)

  -- 단편
  SELECT c.media_id,
         SUM(wh.re_watch_count)                          -- B: 재시청 총합
             / (COUNT(*) + SUM(wh.re_watch_count))        -- A + B: 전체
             AS re_watch_rate
  FROM watch_history wh
  JOIN contents c ON wh.contents_id = c.id
  WHERE c.series_id IS NULL
    AND wh.status = 'ACTIVE'
  GROUP BY c.media_id

  -- 시리즈
  SELECT s.media_id,
         SUM(wh.re_watch_count)
             / (COUNT(*) + SUM(wh.re_watch_count)) AS re_watch_rate
  FROM watch_history wh
  JOIN contents c ON wh.contents_id = c.id
  JOIN series s ON c.series_id = s.id
  WHERE wh.status = 'ACTIVE'
  GROUP BY s.media_id

```

UNION 후 PERCENT_RANK() OVER (ORDER BY re_watch_rate)을 적용한다.

**view_count 증가 시점 설계:** 
기존 upsertPlayback(위치 저장용)과는 분리한다.

<br>

### 최종 UPSERT

**모든 축의 percentile rank를 계산한 뒤 한 번에 UPSERT**

```sql
INSERT INTO media_metrics (media_id, popularity, immersion, mania, recency, re_watch, updated_at)
VALUES (?, ?, ?, ?, ?, ?, NOW())
ON DUPLICATE KEY UPDATE
popularity = VALUES(popularity),
immersion  = VALUES(immersion),
mania      = VALUES(mania),
recency    = VALUES(recency),
re_watch   = VALUES(re_watch),
updated_at = NOW();
```

<br>

## 테이블 구성

### Media_Metircs

**컬럼 구성** (7개 컬럼)

1. ID (PK)
2. Media_ID (FK, UK) (1:1)
3. 대중성 / 몰입도 / 마니아 / 최신성 / 재시청

| ID (PK) | media_id (FK) | popularity | immersion | mania | recency | rewatch |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 101 | 0.95 | 0.40 | 0.10 | 0.20 | 0.30 |
| 2 | 102 | 0.30 | 0.85 | 0.80 | 0.15 | 0.60 |
| 3 | 103 | 0.50 | 0.60 | 0.30 | 0.90 | 0.20 |
| 4 | 104 | 0.10 | 0.20 | 0.90 | 0.10 | 0.80 |
| … | ... | ... | ... | ... | ... | ... |

- 각 컬럼의 값은 0~1로 설정
- 동일 컬럼 내 로우로 순위를 매겨서 점수 보정

<br>

## 이후 고도화 방향
### 1. 캐싱 도입
- 미디어 수 상승에 따른 지표 관측 후 캐싱 전략 도입

### 2. 후보 축소
- 모든 미디어 대상이 아닌 가능성이 아예 없는 미디어는 배제

### 3. 배치 성능 최적화
- 미디어 수 상승 시 기존 쿼리로 충분하지 않을 수 이씅ㅁ

### 4. 추가 기능
- 사용자 프리셋 등 반영



