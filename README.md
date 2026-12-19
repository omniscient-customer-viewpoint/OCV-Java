# 전지적 손님 시점

가게에 들어가기 전, 배달을 시키기 전에 잠깐 열어서
내가 특히 꺼리는 점이 그 식당에 없는지 마지막으로 확인하는 앱입니다.

한성대학교 앞 식당을 담은 Java Swing 데스크톱 앱입니다.
한성대학교 수업의 팀 프로젝트(학교 과제)로 만들었습니다.

## 주요 기능

- **가기 전에 확인하기**: 후기에서 아쉬운 점을 가격, 맛, 음식량, 웨이팅, 위생 등 열 가지 항목으로 찾아, 근거가 된 문장에 형광펜을 칠해 보여 줍니다.
- **직접 가서 남기기**: 방문과 배달을 나눠 묻고, 아쉬웠던 항목을 버튼으로 고릅니다. 별점은 없습니다.
- **지도**: 직접 가 본 가게에 불이 켜지고, 불 켠 가게 수에 따라 지도가 6단계로 바뀝니다.
- **정령**: 같은 가게에 다시 가더라도 후기를 남길 때마다 정령이 자랍니다. 8단계입니다.

## 실행 방법

Java 17이 필요합니다.

| | 실행 | 테스트 |
|---|---|---|
| 맥 | `run.command` | `test.command` |
| 윈도우 | `run.bat` | `test.bat` |

## 폴더 구성

| 폴더 | 내용 |
|---|---|
| `src` | Java 소스 83개 |
| `test` | 자동 테스트 4개 |
| `demo` | 지도 미리보기 |
| `icons`, `map` | 음식·화면 그림, 지도와 건물 그림 |
| `sounds`, `fonts` | 정령 효과음, 글꼴 |

## 자료에 대하여

저장소에는 실제 후기 원문을 넣지 않았습니다. 후기는 쓴 사람의 글이기 때문입니다.
그래서 저장소를 받아 실행하면 저희가 실제 자료로 실행한 화면과 다르게 보입니다.

| | 저장소를 받아 실행하면 | 실제 자료로 실행하면 |
|---|---|---|
| 식당 | 가상 식당 100곳 | 한성대학교 앞 실제 식당 80곳 |
| 후기 | 시연용으로 지어낸 후기 | 네이버 플레이스 방문자 리뷰 10,533건 |
| 아쉬운 점 | 가상 자료에 적어 둔 것 | 앱이 켜질 때 직접 분류한 336건 |
| 지도 | 가상 배치 | 실제 가게 위치에 맞춘 배치 |

앱은 `real-data` 폴더가 있으면 실제 자료를, 없으면 저장소의 가상 자료를 읽습니다.
화면과 기능, 성장 규칙은 두 경우가 같습니다.
후기 분류가 실제로 어떻게 판단하는지는 `test.command`로 분류 예문 94개를 돌려 확인할 수 있습니다.

## 역할 분담

### 함께

기획 방향과 범위 결정, 클래스 구조 설계, 식당 80곳 조사, 자동 테스트와 실행 확인

| 구분 | 파일 |
|---|---|
| 시작과 화면 전환 | Main, AppFrame, AppState, AppPath, NavBar, StatusBar |
| 자료 구조 | Restaurant, RestaurantList, Experience, ExternalReview, UseMode, User, Votes |
| 계정 | AccountService, EmailVerifier, UserFile, LoginScreen, AccountIcon, SchoolScreen |
| 공통 화면 부품 | Style, RoundPanel, GradientPanel, ScrollPanel, DragScroll, WrapText, Pill, Chevron, Hover, MotionButton, Toast |
| 시연 도구 | DemoControls, DemoDialog, SampleFeedback |
| 테스트 | ReviewAudit, ReviewClassifierTest, RuleTest, WalkSceneTest |

### 강한준

식당 목록과 상세 화면, 후기 작성 화면, 후기 불러오기와 기록 저장, 지도의 가게 카드에 내 후기를 보여 주는 아이디어 제안, 화면 문구와 디자인

| 구분 | 파일 |
|---|---|
| 식당 목록과 상세 | ListScreen, DetailScreen, StoryFilters, DishIcon, ImageTile, IconTile, LetterTile, NaverMapLink |
| 후기 보기 | ReviewScreen, ReviewItem, ReviewPages, ReviewTopics, HighlightText, Quote, VoicesScreen, ShopVoices |
| 후기 작성 | ExperienceDialog, ComplaintLevels, VotePanel |
| 불러오기와 저장 | ReviewFile, NaverReviews, ReviewLoadThread, ExperienceFile, VoteFile |

### 윤기수

지도와 정령 화면, 성장 규칙, 후기 분류, 효과음

| 구분 | 파일 |
|---|---|
| 후기 분류 | ReviewClassifier |
| 성장 규칙 | ProgressService, SpiritStage, MapMilestone |
| 지도 | MapScreen, NeighborhoodMapPanel, WalkScene, MapLayout, MapObject, MapTerrain, MapStream, MapSeason, MapFestival, StreetSurface, TerraceGarden, WinterTrees, ShopBlock, ShopFront, MapPreview |
| 정령 | SpiritScreen, SpiritAvatar, SpiritEffect, SpiritGallery, SpiritImages, SpiritMotion, GrowthScene |
| 효과음 | MotionSound |

## 커밋과 PR 규칙

### 브랜치

- `main`에는 직접 올리지 않습니다. 기능마다 브랜치를 만들고 PR로 합칩니다.
- 브랜치 이름은 `종류/내용`으로 짓습니다.

| 종류 | 쓰는 때 | 예 |
|---|---|---|
| `feat` | 기능을 새로 만들 때 | `feat/review-classifier` |
| `fix` | 잘못된 동작을 고칠 때 | `fix/windows-ui-scale` |
| `refactor` | 동작은 그대로 두고 코드를 정리할 때 | `refactor/map-readability` |
| `docs` | 문서만 바꿀 때 | `docs/readme` |
| `test` | 테스트만 더하거나 고칠 때 | `test/classifier-cases` |

### 커밋

- 커밋 하나에는 한 가지 일만 담습니다. 기능 파일 묶음 하나가 커밋 하나입니다.
- 메시지는 우리말 한 문장으로, 무엇을 했는지 씁니다.
  - 좋은 예: `후기에서 아쉬운 항목과 근거 구절을 찾는 분류 규칙 추가`
  - 나쁜 예: `수정`, `작업 중`
- 컴파일되지 않는 상태로는 커밋하지 않습니다.
- 실제 후기 원문(`real-data`), 사용자 기록(`user-data`), 컴파일 결과(`bin`)는 올리지 않습니다.

### PR

- 제목은 커밋 메시지와 같은 방식으로 씁니다.
- 본문에는 세 가지를 적습니다.
  1. 무엇을 했는가
  2. 어떻게 확인했는가 (`test.command` 결과, 직접 실행해 본 화면)
  3. 함께 봐 줄 부분
- 자기 PR은 스스로 합치지 않습니다. 다른 한 사람이 확인한 뒤 합칩니다.
- 합치기 전에 `test.command`가 통과해야 합니다.

### 처음 올린 PR에 대하여

개발을 마친 코드를 이 저장소로 정리해 옮기면서 기능별로 나눠 올렸습니다.
그래서 처음 올린 PR들은 차례로 모두 합쳐야 컴파일됩니다. 이후의 커밋부터 위 규칙을 지킵니다.

## 출처

- 글꼴: Pretendard (SIL Open Font License 1.1). `fonts/Pretendard-LICENSE.txt`
- 식당 사진: Unsplash (Unsplash License). `icons/CREDITS.txt`
- 아이콘: Thiings (출처 표시, 비상업적 사용 조건으로 학교 과제에 사용). `icons/CREDITS.txt`
- 효과음: Pixabay 효과음을 바탕으로 편집 (Pixabay Content License)
