## 목차

1. [도입 배경](#도입-배경)
2. [전체 구조](#전체-구조)
3. [클래스 다이어그램](#클래스-다이어그램)
4. [요청 흐름](#요청-흐름)
5. [전략 클래스별 동작 방식](#전략-클래스별-동작-방식)
6. [새 전략 추가하는 법](#새-전략-추가하는-법)
7. [주의사항 & 설계 결정](#주의사항--설계-결정)

---

## 도입 배경

홈 화면에는 여러 종류의 플레이리스트가 존재합니다.
![홈 화면 플레이리스트](https://github.com/user-attachments/assets/33b68997-5991-4e40-b15d-f0eff5f84dd1)

- 인기 차트 (TRENDING)
- 개인화 추천 (RECOMMEND)
- 태그별 리스트 (TAG)
- 시청 이력 (HISTORY)
- 북마크 목록 (BOOKMARK)
- 검색 진입 (SEARCH)

초기에는 `ContentSource` Enum을 `switch`문으로 분기하는 방식을 고려했지만, 진입점이 늘어날수록 서비스 클래스가 비대해지는 문제가 있었습니다. 이를 해결하기 위해 **전략 패턴(Strategy Pattern)** 을 도입하여 각 진입점의 조회 로직을 독립 클래스로 분리했습니다.


![인기차트/OO님이 좋아하실 만한 콘텐츠](https://github.com/user-attachments/assets/f48e59b8-720b-4fcf-ab68-b0f3f8a24395)
![시청이력/Top3태그별 리스트](https://github.com/user-attachments/assets/e24c5a85-7fe9-45e8-a648-35e921881500)




---

## 전체 구조

```mermaid
graph TD
    Controller["PlaylistController"]
    Service["PlaylistStrategyService\n(전략 선택 + 공통 후처리)"]
    Interface["«interface»\nPlaylistStrategy\n+ getPlaylist(condition, pageable)"]
    Preference["PlaylistPreferenceService\n(유저 취향 점수 계산)"]

    TRENDING["TrendingPlaylistStrategy\n@Component(TRENDING)"]
    RECOMMEND["RecommendPlaylistStrategy\n@Component(RECOMMEND)"]
    TAG["TagPlaylistStrategy\n@Component(TAG)"]
    HISTORY["HistoryPlaylistStrategy\n@Component(HISTORY)"]
    BOOKMARK["BookmarkPlaylistStrategy\n@Component(BOOKMARK)"]

    Repo["MediaRepository\n(QueryDSL)"]

    Controller --> Service
    Service -- "Map<String, PlaylistStrategy>" --> Interface
    Service --> Preference
    Interface --> TRENDING
    Interface --> RECOMMEND
    Interface --> TAG
    Interface --> HISTORY
    Interface --> BOOKMARK
    TRENDING --> Repo
    RECOMMEND --> Repo
    TAG --> Repo
    HISTORY --> Repo
    BOOKMARK --> Repo
```

전략 클래스는 `@Component("전략키")` 형태로 빈 이름을 `ContentSource` Enum 값과 동일하게 맞춥니다.  
`PlaylistStrategyService`는 `Map<String, PlaylistStrategy>`를 주입받아 키로 전략을 동적으로 선택합니다.

---

## 클래스 다이어그램

```mermaid
classDiagram
    class PlaylistStrategy {
        <<interface>>
        +getPlaylist(condition: PlaylistCondition, pageable: Pageable) Page~Media~
    }

    class PlaylistStrategyService {
        -strategyMap: Map~String, PlaylistStrategy~
        -preferenceService: PlaylistPreferenceService
        +getPlaylists(condition, pageable) PageResponse~PlaylistResponse~
        +getTopTagPlaylistWithMetadata(condition, pageable) TopTagPlaylistResponse
        -getStrategy(condition) PlaylistStrategy
        -determineStrategyKey(condition) String
    }

    class PlaylistCondition {
        +contentSource: ContentSource
        +mediaType: MediaType
        +memberId: Long
        +excludeMediaId: Long
        +tagId: Long
        +index: Integer
    }

    class TrendingPlaylistStrategy {
        +getPlaylist(condition, pageable) Page~Media~
    }
    class RecommendPlaylistStrategy {
        +getPlaylist(condition, pageable) Page~Media~
    }
    class TagPlaylistStrategy {
        +getPlaylist(condition, pageable) Page~Media~
    }
    class HistoryPlaylistStrategy {
        +getPlaylist(condition, pageable) Page~Media~
    }
    class BookmarkPlaylistStrategy {
        +getPlaylist(condition, pageable) Page~Media~
    }

    PlaylistStrategy <|.. TrendingPlaylistStrategy
    PlaylistStrategy <|.. RecommendPlaylistStrategy
    PlaylistStrategy <|.. TagPlaylistStrategy
    PlaylistStrategy <|.. HistoryPlaylistStrategy
    PlaylistStrategy <|.. BookmarkPlaylistStrategy
    PlaylistStrategyService --> PlaylistStrategy
    PlaylistStrategyService ..> PlaylistCondition
```

---

## 요청 흐름

```mermaid
sequenceDiagram
    autonumber
    participant Client as 클라이언트
    participant Controller as PlaylistController
    participant Service as PlaylistStrategyService
    participant Strategy as PlaylistStrategy (구현체)
    participant Repo as MediaRepository

    Client->>Controller: GET /playlists/{source}?page=0&size=20
    Controller->>Service: getPlaylists(condition, pageable)

    Service->>Service: determineStrategyKey(condition)
    Note over Service: SEARCH + excludeMediaId != null<br/>→ RECOMMEND로 우회

    Service->>Strategy: getPlaylist(condition, pageable)
    Strategy->>Repo: 전략별 QueryDSL 쿼리
    Repo-->>Strategy: Page<Media>
    Strategy-->>Service: Page<Media>

    Service->>Service: 시리즈 → 마지막 시청 에피소드 조회
    Service->>Service: duration 맵, positionSec 맵 생성
    Service->>Service: PlaylistResponse.from() DTO 변환

    Service-->>Controller: PageResponse<PlaylistResponse>
    Controller-->>Client: 200 OK
```

---

## 전략 클래스별 동작 방식

### TRENDING — `TrendingPlaylistStrategy`

- `mediaRepository.findTrendingPlaylists()` 호출
- `bookmark_count` 내림차순 정렬
- `excludeMediaId`가 있으면 해당 미디어 제외
- 미디어 타입 필터링 (SERIES / CONTENTS)

---

### RECOMMEND — `RecommendPlaylistStrategy`

```mermaid
flowchart TD
    A[getPlaylist 호출] --> B[getTotalTagScores 호출]
    B --> C{tagScores 비어있음?}
    C -- Yes --> D[최신순 fallback\ncreatedDate desc]
    C -- No --> E[QueryDSL CaseBuilder\nDB 내부 점수 합산 정렬]
    E --> F{isHomeScreen?}
    D --> F
    F -- "Yes\nexcludeMediaId == null" --> G[50개 풀링 후 셔플\noffset=0 고정]
    F -- "No\nexcludeMediaId != null" --> H[페이지 오프셋 기반\n무한 스크롤]
```

**태그 점수 계산 (`PlaylistPreferenceService.getTotalTagScores`)**

| 소스 | 가중치 | 설명 |
|------|--------|------|
| 선호 태그 (온보딩) | +5점 | `preferred_tag` 테이블 |
| 시청 이력 태그 | +3점 | 최근 시청 100개 미디어의 태그 |
| 좋아요 태그 | +2점 | 최근 좋아요 100개 미디어의 태그 |

> **신규 유저 fallback**: tagScores가 비어있으면 최신순(createdDate desc)으로 fallback

---

### TAG — `TagPlaylistStrategy`

두 가지 진입 경로를 처리합니다.

```mermaid
flowchart TD
    A[getPlaylist 호출] --> B{tagId 있음?}
    B -- Yes --> E[tagId 사용]
    B -- No --> C{index 있음?}
    C -- Yes --> D["getTopTags 호출\n→ topTags[index] 태그 선택"]
    D --> E
    C -- No --> F[INVALID_INPUT 예외]
    E --> G[findMediasByTagId 쿼리]
    G --> H{isHomeScreen?}
    H -- Yes --> I["셔플 후 size만큼 반환\n(totalCount = pool size)"]
    H -- No --> J["오프셋 기반 페이징\n(totalCount = 1000 더미)"]
```

---

### HISTORY — `HistoryPlaylistStrategy`

- `mediaRepository.findHistoryPlaylists(memberId, ...)` 호출
- `playback` → `contents` → `series`(optional) → `media` 순으로 조인
- 시리즈의 여러 에피소드를 봤더라도 **대표 미디어 1개로 GROUP BY** 처리
- 가장 최근 시청(`playback.modifiedDate.max()`) 기준 내림차순 정렬

```mermaid
erDiagram
    PLAYBACK }o--|| CONTENTS : "contents_id"
    CONTENTS }o--o| SERIES : "series_id (optional)"
    SERIES ||--|| MEDIA : "media_id (시리즈 대표)"
    CONTENTS ||--|| MEDIA : "media_id (단편 대표)"
```

> **핵심**: 시리즈 에피소드를 여러 개 시청해도 `GROUP BY media.id`로 시리즈 대표 썸네일 1개만 노출됩니다.

---

### BOOKMARK — `BookmarkPlaylistStrategy`

- `mediaRepository.findBookmarkedPlaylists(memberId, ...)` 호출
- `bookmark` 테이블의 `createdDate` 기준 최신 북마크 순 정렬
- ACTIVE 상태이고 PUBLIC인 미디어만 반환

---

### SEARCH (우회 전략)

별도 전략 클래스 없이 `determineStrategyKey()`에서 처리합니다.

```java
if (source == ContentSource.SEARCH && condition.getExcludeMediaId() != null) {
    return ContentSource.RECOMMEND.name();
}
```

검색 결과에서 상세 페이지 진입 시 재생목록은 **RECOMMEND 전략으로 우회**합니다.

---



## 새 전략 추가하는 법

전략 패턴을 도입한 가장 큰 이점이 바로 여기에 있습니다.  
새로운 플레이리스트 진입점이 생겨도 **기존 코드를 전혀 수정하지 않고** 전략 클래스 하나만 추가하면 됩니다.

`PlaylistStrategyService`는 `Map<String, PlaylistStrategy>`를 스프링으로부터 주입받기 때문에,
`@Component("키이름")`으로 등록된 새 전략은 **서버 재시작 시 자동으로 맵에 포함**됩니다.
이는 OCP(개방-폐쇄 원칙) — *확장에는 열려 있고, 수정에는 닫혀 있어야 한다* — 를 그대로 따른 구조입니다.



예시: `LATEST` (최신 업로드 순) 전략을 추가하는 경우

```mermaid
flowchart LR
    A["1️⃣ ContentSource Enum에\nLATEST 추가"] --> B["2️⃣ LatestPlaylistStrategy\n@Component('LATEST') 작성"]
    B --> C["3️⃣ Controller에\nsetContentSource(LATEST) 세팅"]
    C --> D["✅ 서비스 코드 수정 없이\n자동 등록 완료"]
```

**1. `ContentSource` Enum에 값 추가**

```java
// ContentSource.java
LATEST("LATEST")
```

**2. 전략 클래스 작성**

```java
@Component("LATEST")   // ← ContentSource Enum 이름과 반드시 동일하게
@RequiredArgsConstructor
public class LatestPlaylistStrategy implements PlaylistStrategy {

    private final MediaRepository mediaRepository;

    @Override
    public Page<Media> getPlaylist(PlaylistCondition condition, Pageable pageable) {
        return mediaRepository.findLatestPlaylists(
            condition.getMediaType(),
            condition.getExcludeMediaId(),
            pageable
        );
    }
}
```

**3. Controller에서 조건 세팅**

```java
@GetMapping("/latest")
public ResponseEntity<...> getLatestPlaylists(...) {
    PlaylistCondition condition = new PlaylistCondition();
    condition.setContentSource(ContentSource.LATEST);  // ← 핵심
    condition.setExcludeMediaId(excludeMediaId);
    return execute(condition, page, size, memberId);
}
```

`PlaylistStrategyService`는 `Map<String, PlaylistStrategy>`를 스프링이 자동 주입하기 때문에 **서비스 코드를 수정하지 않아도** 새 전략이 자동으로 등록됩니다.

---

반대로 전략 패턴 없이 `switch`문으로 구현했다면, 새 진입점이 생길 때마다
`PlaylistStrategyService` 내부의 분기문을 직접 열어야 했을 것입니다.


## 주의사항 & 설계 결정

### `@Component` 빈 이름 = `ContentSource` Enum 이름 (강결합 주의)

전략 선택의 핵심은 아래 코드입니다.

```java
PlaylistStrategy strategy = strategyMap.get(source.name());
```

따라서 `@Component("TRENDING")`의 문자열과 `ContentSource.TRENDING.name()`이 반드시 일치해야 합니다.  
Enum 이름을 변경할 경우 `@Component` 값도 함께 변경해야 합니다.

---

### 전략을 찾지 못하면 RECOMMEND로 fallback

```java
if (strategy == null) {
    strategy = strategyMap.get(ContentSource.RECOMMEND.name());
}
```

예상치 못한 source가 들어와도 서버가 500을 내리지 않도록 RECOMMEND로 fallback 처리합니다.  
RECOMMEND도 없으면 `S001 STRATEGY_NOT_FOUND` 예외를 던집니다.

---

### 홈 화면 vs 상세 페이지 구분 기준

```java
boolean isHomeScreen = (condition.getExcludeMediaId() == null);
```

`excludeMediaId`의 유무로 두 화면을 구분합니다.

| 구분 | excludeMediaId | 동작 |
|------|--------------|------|
| 홈 화면 | null | 50개 풀링 후 셔플, offset=0 고정 |
| 상세 페이지 재생목록 | 현재 영상 ID | 페이지 오프셋 기반 무한 스크롤 |

#### 홈 호면 태그별 리스트
![태그별 리스트](https://github.com/user-attachments/assets/43c51d94-51b9-4b77-8307-0cf6ae18e761)

#### 위 섹션에서 미디어 클릭 시 넘어가는 상세 페이지의 재생목록
![해당 태그로 진입시 재생목록](https://github.com/user-attachments/assets/a3d92519-7364-48a2-9a9c-683c616e313a)





---

### `PlaylistStrategyService`의 역할 범위

전략 클래스는 **"어떤 Media를 가져올 것인가"** 만 담당합니다.  
`duration`, `positionSec` 조회와 DTO 변환은 `PlaylistStrategyService`에서 공통 처리합니다.

```mermaid
flowchart LR
    subgraph 전략 클래스 책임
        A["어떤 Media를\n가져올 것인가?"]
    end
    subgraph PlaylistStrategyService 책임
        B["시리즈 이어보기\n에피소드 결정"]
        C["duration 맵 생성"]
        D["positionSec 맵 생성"]
        E["DTO 변환"]
    end
    A --> B --> C --> D --> E
```

---

### 시리즈 이어보기 처리

`PlaylistStrategyService.getPlaylists()` 내부에서 시리즈 미디어에 대해:

1. `watchHistoryRepository.findLatestContentMediaIdByMemberIdAndSeriesMediaId()`로 마지막 시청 에피소드 조회
2. 없으면 `getFirstEpisodeMediaId()`로 1화 조회
3. 에피소드가 아직 없는 시리즈는 `null` 반환 (NPE 방어)

---

### `TopTagPlaylistResponse` — 태그 메타데이터 포함 응답

`/playlists/tags/top` 엔드포인트는 미디어 목록 외에 **태그/카테고리 정보**도 함께 반환합니다.  
이는 프론트엔드에서 *"OO님이 좋아하는 #스릴러 드라마"* 형태의 섹션 제목을 렌더링하기 위한 것으로,  
`PlaylistStrategyService.getTopTagPlaylistWithMetadata()`에서 별도로 처리합니다.
![](https://github.com/user-attachments/assets/038bec9a-b1bd-4612-b2f3-f908fcc57b48)


