![환기PPT_UI](https://github.com/user-attachments/assets/a882fb83-ad9d-473f-8ed9-9dabf6e57075)

> 영상 업로드 시 감정 태그를 자동으로 부여하고, 유저의 시청 패턴을 분석하여 필터 버블을 깨는 분위기 환기 카드를 제공하는 시스템 문서입니다.


---

## 📌 목차

| # | 섹션 |
|---|------|
| 1 | [도입 배경 — 왜 만들었나](#-도입-배경--왜-만들었나) |
| 2 | [시스템 전체 구조](#-시스템-전체-구조) |
| 3 | [AI 구현 1 — 줄거리 기반 감정 태깅](#-ai-구현-1--줄거리-기반-감정-태깅) |
| 4 | [AI 구현 2 — 분위기 환기 예측](#-ai-구현-2--분위기-환기-예측) |
| 5 | [비동기 처리 구조](#-비동기-처리-구조) |
| 6 | [환기 카드 라이프사이클](#-환기-카드-라이프사이클) |
| 7 | [DB 테이블 명세](#-db-테이블-명세) |
| 8 | [API 명세](#-api-명세) |

---

## 🚀 도입 배경 — 왜 만들었나

### 필터 버블 문제

일반적인 추천 AI는 유저의 실제 시청 로그를 학습합니다.
우울한 영상을 3개 본 유저에게 계속 우울한 영상을 추천하는 악순환이 발생합니다.

```
유저가 우울한 영상 3개 시청
    → AI: "이 유저는 우울한 걸 좋아하는구나"
    → 우울한 영상 추천
    → 더 많은 우울한 영상 시청
    → 필터 버블 심화 ...
```

### O+T의 해결 방식 — 의도적 개입

![](https://github.com/user-attachments/assets/7c6c82fc-639f-4719-9234-04aa4cae8e29)

유저의 행동 로그를 그대로 학습하는 것이 아니라,
기획자가 설계한 **"교차 환기 룰"** 을 AI에게 주입하여 의도적으로 개입합니다.

| 현재 감정 (3연속) | 환기 방향 | 예시 멘트 |
|-----------------|----------|----------|
| 슬픔 / 공포 | → 유쾌 / 힐링 | *"너무 울었으니 가볍게 기분 전환해봐요"* |
| 힐링 | → 도파민 / 자극 | *"충분히 쉬었으니 이제 짜릿한 거 볼 타이밍!"* |
| 지식 | → 유쾌 / 팝콘무비 | *"머리를 썼으니 이제 뇌 비우는 시간"* |
| 도파민 | → 힐링 / 지식 | *"텐션을 극적으로 낮춰줄 차분한 작품"* |

> 💡 **전문가 시스템(Expert System)이란?**
> 기획자(전문가)가 명시적으로 설정한 규칙과 가중치에 따라 결론을 도출하는 AI 방식입니다.
> O+T의 환기 AI는 유저의 취향을 예측하는 것이 아니라,
> **"기획자의 심리학적 환기 규칙을 완벽하게 암기하여 대리 수행"** 하는 시스템입니다.

---

## 🏗 시스템 전체 구조

```mermaid
graph TD
    Upload["📤 콘텐츠 업로드\nBackOfficeContentsWriter"]
    TagEvent["📢 AiTaggingRequestedEvent 발행"]
    TagAsync["⚡ AITaggingAsyncService\n@Async + @TransactionalEventListener"]
    TagFastAPI["🐍 FastAPI POST /tagging\nNLP 모델 추론"]
    MediaMoodTag["💾 media_mood_tag 태그 저장"]

    WatchHistory["▶️ PUT /watch-history\n시청 이력 기록"]
    RefreshEvent["📢 WatchHistoryCreatedEvent 발행"]
    RefreshAsync["⚡ MoodRefreshEventListener\n@Async + @TransactionalEventListener"]
    Gate1{"🔒 1차 관문\n6시간 쿨다운 체크"}
    Gate2{"🔒 2차 관문\n72시간 내 3연속\n동일 감정 그룹 판정"}
    RefreshFastAPI["🐍 FastAPI POST /mood-refresh/target\nMLP 모델 추론"]
    GeminiAPI["✨ Gemini API\n공감 문구 생성"]
    RefreshCard["💾 member_mood_refresh\n환기 카드 저장"]

    Upload --> TagEvent --> TagAsync --> TagFastAPI --> MediaMoodTag

    WatchHistory --> RefreshEvent --> RefreshAsync --> Gate1
    Gate1 -- "통과" --> Gate2
    Gate1 -- "6시간 미경과" --> STOP1["❌ 종료"]
    Gate2 -- "3연속 동일 그룹" --> RefreshFastAPI
    Gate2 -- "조건 미충족" --> STOP2["❌ 종료"]
    RefreshFastAPI --> GeminiAPI --> RefreshCard

    style Upload fill:#dbeafe,stroke:#3b82f6
    style TagEvent fill:#dbeafe,stroke:#3b82f6
    style TagAsync fill:#dbeafe,stroke:#3b82f6
    style TagFastAPI fill:#dbeafe,stroke:#3b82f6
    style MediaMoodTag fill:#dbeafe,stroke:#3b82f6

    style WatchHistory fill:#dcfce7,stroke:#22c55e
    style RefreshEvent fill:#dcfce7,stroke:#22c55e
    style RefreshAsync fill:#dcfce7,stroke:#22c55e
    style Gate1 fill:#dcfce7,stroke:#22c55e
    style Gate2 fill:#dcfce7,stroke:#22c55e
    style RefreshFastAPI fill:#dcfce7,stroke:#22c55e
    style GeminiAPI fill:#dcfce7,stroke:#22c55e
    style RefreshCard fill:#dcfce7,stroke:#22c55e
```

---

## 🏷 AI 구현 1 — 줄거리 기반 감정 태깅

### 개요

콘텐츠가 업로드될 때 줄거리(`description`)를 FastAPI NLP 모델로 전송하여
**31개 고정 태그 풀** 중 상위 3개 감정 태그를 자동으로 부여합니다.

### 태그 풀 구조 (8개 대분류 × 31개 세부 태그)

| 대분류 | 세부 태그 |
|--------|---------|
| 슬픔 | 오열, 우울, 슬픔, 감동, 에너지소모큼 |
| 공포 | 공포, 긴장, 잔인, 심장_쫄깃한 |
| 유쾌 | 가벼운_웃음, 유쾌한, 통쾌, 유쾌한_티키타카, 사이다_전개 |
| 힐링 | 힐링, 평화로운, 잔잔한, 잔잔한_위로, 시각적_힐링, 뽀송뽀송한 |
| 설렘 | 설렘, 달달함, 몽글몽글한 |
| 지식 | 딱딱함 |
| 자극 | 자극적인, 매운맛, 팝콘무비 |
| 도파민 | 도파민_폭발, 도파민_디톡스, 뇌빼고_보는, 심장_안정기 |

### 태깅 흐름

```mermaid
sequenceDiagram
    autonumber
    participant Writer as BackOfficeContentsWriter
    participant Event as ApplicationEventPublisher
    participant Async as AITaggingAsyncService
    participant FastAPI as FastAPI /tagging
    participant DB as media_mood_tag

    Writer->>Event: publishEvent(AiTaggingRequestedEvent(mediaId, description))
    Note over Writer: 트랜잭션 커밋 후 이벤트 발행
    Event->>Async: handleAiTagging() @Async @TransactionalEventListener
    Async->>FastAPI: POST /tagging { media_id, description }
    FastAPI-->>Async: { mood_tags: ["긴장", "슬픔", "감동"] }
    Async->>Async: AI 태그 ↔ DB mood_tag 매핑\n순서 보존(priority 부여)
    Async->>DB: replaceMediaMoodTags(mediaId, newTags)
    Note over DB: 기존 태그 삭제 후 새로 저장\n(줄거리 수정 시 재태깅 지원)
```

### priority 부여 방식

FastAPI가 반환하는 태그 순서는 **일치율 높은 순** 으로 정렬되어 있습니다.
Spring은 이 순서를 그대로 `priority` 값으로 저장합니다.

```java
// AI가 반환한 순서 그대로 priority 1, 2, 3 부여
for (int i = 0; i < aiTags.size(); i++) {
    newMediaMoodTags.add(MediaMoodTag.builder()
            .media(media)
            .moodTag(moodTag)
            .priority(i + 1)    // 1순위가 대표 감정 태그
            .build());
}
```

> 💡 `priority = 1` 태그가 환기 시스템에서 **영상의 대표 감정 그룹**을 결정하는 기준이 됩니다.

---

## 🔄 AI 구현 2 — 분위기 환기 예측

### 개요

유저가 72시간 내 동일한 감정 그룹의 영상을 3편 연속 시청하면,
MLP 모델이 최적의 환기 태그를 예측하고 Gemini가 공감 문구를 생성하여
**환기 카드**를 발급합니다.

### 2단계 관문(Gate) 판정

```mermaid
flowchart TD
    A["PUT /watch-history 호출\n(영상 재생 시작)"] --> B["WatchHistoryCreatedEvent 발행\n(트랜잭션 커밋 후)"]
    B --> C["@Async 백그라운드 스레드로 분기"]
    C --> D{"1차 관문\n6시간 쿨다운 체크"}
    D -- "6시간 이내 카드 존재 → 종료" --> End1["❌ AI 연산 중단"]
    D -- "통과" --> E{"2차 관문\n72시간 내 is_used_for_ml=false\n시청 이력 3건 조회"}
    E -- "3건 미만 → 종료" --> End2["❌ AI 연산 중단"]
    E -- "3건 확보" --> F["각 영상의 priority=1 태그 추출\n→ mood_category_id 도출"]
    F --> G{"3건 모두\n동일 감정 그룹?"}
    G -- "불일치 → 종료" --> End3["❌ AI 연산 중단"]
    G -- "일치 (A==B==C)" --> H["3영상의 세부 태그 병합\n중복 제거 후 배열 구성"]
    H --> I["FastAPI 호출\nPOST /recommend/mood-refresh/target"]
    I --> J["Gemini API 호출\n공감 문구 생성"]
    J --> K["member_mood_refresh 저장\n시청 이력 3건 is_used_for_ml=true"]
```

### 대표 감정 그룹 판정 (Top-1 Priority 방식)

환기 트리거를 판정할 때 각 영상의 감정은 **priority = 1 태그의 대분류**로만 판단합니다.

```
영상 A: [긴장(공포그룹, priority=1), 슬픔(슬픔그룹, priority=2), 감동(슬픔그룹, priority=3)]
        → 대표 감정 그룹: 공포

영상 B: [심장_쫄깃한(공포그룹, priority=1), 자극적인(자극그룹, priority=2)]
        → 대표 감정 그룹: 공포

영상 C: [잔인(공포그룹, priority=1), 공포(공포그룹, priority=2)]
        → 대표 감정 그룹: 공포

판정: A == B == C (공포) → 3연속 동일 그룹 ✅ 환기 트리거 발동
```

### FastAPI MLP 모델 — 타겟 태그 예측

Spring이 병합한 입력 태그 배열을 FastAPI에 전송하면,
MLP 모델이 **교차 환기 가중치(WEIGHT_BIAS)** 를 기반으로 학습된 합성 데이터로부터
최적의 환기 태그 상위 4개를 반환합니다.

```
Request:  { "member_id": 1, "input_tags": ["오열", "에너지소모큼", "우울"] }
Response: { "target_tag_codes": ["가벼운_웃음", "평화로운", "잔잔한_위로", "뽀송뽀송한"] }
```

> 💡 **왜 if-else가 아닌 MLP인가?**
> 유저가 3편에서 가져오는 태그 조합의 경우의 수는 수천~수만 가지입니다.
> Spring에서 조건문으로 모든 조합에 가중치를 합산하고 순위를 매기는 것은 코드 복잡도와 서버 부하 면에서 현실적으로 불가능합니다.
> MLP는 이 연산을 비선형 확률 계산으로 0.01초 안에 처리합니다.

### Gemini API — 공감 문구 생성

FastAPI가 반환한 타겟 태그와 유저의 현재 감정 정보를 Gemini에 전달하여
**1줄의 맞춤형 공감 문구**를 생성합니다.

```
입력: 유저 감정 = "오열, 에너지소모큼, 우울"
      타겟 태그 = "가벼운_웃음, 평화로운, 잔잔한_위로, 뽀송뽀송한"

출력 예시:
"요즘 감정 소모가 컸던 작품들을 연달아 보셨군요.
 오늘은 심장 몽글몽글해지는 가벼운 작품으로 기분 전환해 보는 건 어떨까요?"
```

저장 시 공감 문구와 해시태그를 `|` 구분자로 합쳐 `subtitle` 컬럼 하나에 저장하고,
조회 시 파싱하여 분리합니다.

```java
// 저장 형태
"요즘 감정 소모가 컸던 작품들을 연달아 보셨군요.|가벼운_웃음,평화로운,잔잔한_위로"

// 조회 시 파싱
String[] parts = rawSubtitle.split("\\|");
parsedSubtitle = parts[0];                         // 공감 문구
parsedTags     = List.of(parts[1].split(","));     // 해시태그 리스트
```

---

## ⚡ 비동기 처리 구조

태깅과 환기 두 시스템 모두 **유저의 메인 응답 스레드를 블로킹하지 않도록**
Spring의 이벤트 + 비동기 조합으로 처리합니다.

### 왜 비동기인가

| 처리 방식 | 문제점 |
|----------|--------|
| 동기 처리 | FastAPI 추론 + Gemini 호출이 완료될 때까지 유저 응답 지연 |
| 비동기 처리 | 유저에게 즉시 204 반환, AI 연산은 백그라운드에서 진행 |

### 이벤트 흐름

```mermaid
sequenceDiagram
    autonumber
    participant User as 유저 요청 스레드
    participant Service as WatchHistoryService
    participant Publisher as ApplicationEventPublisher
    participant Listener as MoodRefreshEventListener
    participant AI as MoodRefreshService

    User->>Service: upsertWatchHistory()
    Service->>Service: watchHistoryRepository.upsertWatchHistory()
    Service->>Publisher: publishEvent(WatchHistoryCreatedEvent)
    Service-->>User: 204 No Content 즉시 반환
    Note over User: 유저는 여기서 응답 받음

    Publisher->>Listener: AFTER_COMMIT 트랜잭션 커밋 확인
    Note over Listener: @Async → 별도 스레드 풀에서 실행
    Listener->>AI: analyzeAndCreateRefreshCard(memberId)
    Note over AI: 관문 판정 → FastAPI → Gemini → DB 저장
```

### 핵심 어노테이션 조합

```java
@Async                                                    // 별도 스레드 풀에서 실행
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)  // 커밋 확정 후 실행
public void handleWatchHistoryCreated(WatchHistoryCreatedEvent event) {
    // 메인 트랜잭션과 완전히 분리된 독립 실행
    // 여기서 예외가 발생해도 유저 응답(204)에 영향 없음
}
```

| 어노테이션 | 역할 |
|-----------|------|
| `@Async` | Tomcat 요청 스레드가 아닌 별도 스레드 풀(`@EnableAsync`)에서 실행 |
| `@TransactionalEventListener(AFTER_COMMIT)` | 메인 트랜잭션이 완전히 커밋된 이후에만 실행 (DB 정합성 보장) |

> ⚠️ **주의**: `AFTER_COMMIT` 단계에서는 새 트랜잭션을 열어야 DB 쓰기가 가능합니다.
> `MoodRefreshService.analyzeAndCreateRefreshCard()`에 `@Transactional`이 선언된 이유입니다.

### 태깅 비동기 구조 (BackOffice)

콘텐츠 업로드 비동기도 동일한 패턴을 따릅니다.

```java
// BackOfficeContentsWriter.java
eventPublisher.publishEvent(new AiTaggingRequestedEvent(media.getId(), request.description()));

// AITaggingAsyncService.java
@Async
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void handleAiTagging(AiTaggingRequestedEvent event) {
    // FastAPI 호출 → DB 저장
    // 실패해도 업로드 자체는 성공으로 처리
}
```

---

## 🎴 환기 카드 라이프사이클

```mermaid
stateDiagram-v2
    [*] --> 발급대기: 3연속 동일 감정 감지
    발급대기 --> 카드생성: AI 연산 + Gemini 문구 생성\nmember_mood_refresh 저장\nis_hidden=false
    카드생성 --> 노출중: 홈 화면 진입\nGET /mood-refresh/active
    노출중 --> 숨김처리: 유저가 X 버튼 클릭\nPATCH /{refreshId}/hide\nis_hidden=true
    노출중 --> 자연만료: 생성 후 6시간 경과
    숨김처리 --> [*]
    자연만료 --> [*]
```

### 쿨다운 정책 — 왜 6시간인가

| 이유 | 설명 |
|------|------|
| **서버 리소스 보호** | 매 시청마다 FastAPI + Gemini를 호출하면 불필요한 연산과 API 비용 발생 |
| **적시 개입 원칙** | 6시간 뒤에 보여주면 유저가 이미 기분이 전환되어 카드의 의미가 퇴색됨 |
| **상태 관리 단순화** | 6시간 동안은 어떤 시청도 AI를 트리거하지 않으므로 데이터 꼬임 없음 |

### is_used_for_ml 플래그

환기 카드를 만드는 데 사용된 시청 이력 3건은 `is_used_for_ml = true`로 마킹합니다.
이를 통해 **이미 환기 처방을 완료한 이력이 다음 판정에 재사용되는 것을 방지**합니다.

```
[시청 이력 최신순]
이력 1 (최신): is_used_for_ml = false  ← 다음 판정 대상
이력 2:        is_used_for_ml = false  ← 다음 판정 대상
이력 3:        is_used_for_ml = false  ← 다음 판정 대상
이력 4:        is_used_for_ml = true   ← 이미 사용됨, 건너뜀
이력 5:        is_used_for_ml = true   ← 이미 사용됨, 건너뜀
```

---

## 🗄 DB 테이블 명세

### mood_category — 감정 대분류 8개

| 컬럼 | 타입 | 설명 |
|------|------|------|
| `id` | PK (INT) | 1~8, 프론트 테마 이미지 ID와 1:1 매칭 |
| `name` | VARCHAR | 슬픔, 공포, 유쾌, 힐링, 설렘, 지식, 자극, 도파민 |

### mood_tag — 31개 세부 태그

| 컬럼 | 타입 | 설명 |
|------|------|------|
| `id` | PK (INT) | 세부 태그 고유 ID |
| `mood_category_id` | FK (INT) | 속한 대분류 ID |
| `name` | VARCHAR | 오열, 사이다_전개 등 31개 태그명 |

### media_mood_tag — 영상-태그 브릿지

| 컬럼 | 타입 | 설명 |
|------|------|------|
| `id` | PK (BIGINT) | 매핑 고유 ID |
| `media_id` | FK (BIGINT) | 대상 영상 ID |
| `mood_tag_id` | FK (INT) | 부여된 태그 ID |
| `priority` | INT | AI 일치율 순위 (1이 가장 높음, 환기 판정의 기준) |

### watch_history — 시청 이력 (기존 테이블 확장)

| 추가 컬럼 | 타입 | 기본값 | 설명 |
|----------|------|:------:|------|
| `is_used_for_ml` | BOOLEAN | `false` | 환기 카드 생성에 사용된 이력 여부 |

### member_mood_refresh — 환기 카드

| 컬럼 | 타입 | 설명 |
|------|------|------|
| `id` | PK (BIGINT) | 환기 카드 고유 ID |
| `member_id` | FK (BIGINT) | 카드를 받은 유저 ID |
| `image_id` | TINYINT | 유저 현재 감정의 대분류 ID (테마 이미지 식별자) |
| `subtitle` | TEXT | `공감 문구\|해시태그1,해시태그2` 형태로 저장 |
| `recommended_media_ids` | JSON | 추천 영상 ID 배열 |
| `is_hidden` | BOOLEAN | 유저가 X 버튼을 눌렀는지 여부 |
| `created_date` | DATETIME | 생성 일시 (6시간 쿨다운 기준) |

---

## 📡 API 명세

### GET `/mood-refresh/active` — 활성 환기 카드 조회

홈 화면 진입 시 호출합니다. 유효한 카드가 없으면 `data: null`을 반환합니다.

**Response — 카드 있음 (200 OK)**

```json
{
  "success": true,
  "data": {
    "refreshId": 128,
    "imageId": 2,
    "subtitle": "요즘 비슷한 분위기의 작품들만 연달아 보셨네요! 이번엔 완전히 새로운 짜릿함을 느껴보세요!",
    "tags": ["평화로운", "힐링", "잔잔한"],
    "recommendedMediaList": [
      { "mediaId": 701, "posterUrl": "https://cdn.ot.com/p_701.jpg", "mediaType": "CONTENTS" },
      { "mediaId": 702, "posterUrl": "https://cdn.ot.com/p_702.jpg", "mediaType": "CONTENTS" },
      { "mediaId": 703, "posterUrl": "https://cdn.ot.com/p_703.jpg", "mediaType": "CONTENTS" }
    ]
  }
}
```

**Response — 카드 없음 (200 OK)**

```json
{
  "success": true,
  "data": null
}
```

> 프론트엔드는 `data === null`이면 카드를 렌더링하지 않습니다.

---

### PATCH `/mood-refresh/{refreshId}/hide` — 카드 숨김 처리

유저가 X 버튼을 클릭할 때 호출합니다.

| 케이스 | 응답 |
|--------|------|
| 성공 | `204 No Content` (본문 없음) |
| 존재하지 않는 카드 | `404 Not Found` |
| 타인의 카드 접근 | `403 Forbidden` |
