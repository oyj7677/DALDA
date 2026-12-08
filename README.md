# DALDA (달다) — Android

주류 정보 탐색·기록 Android 팀 프로젝트 (**Team Goody**).  
단일 `app` 모듈 중심 구조를 `app / domain / data / di` **4개 멀티모듈 Clean Architecture**로 전환하고, 이종 외부 API 격리 및 `ViewBinding`·`Jetpack Compose` 점진 공존 구조를 구현한 애플리케이션입니다.

---

## 1. 프로젝트 개요 & 본인 기여 범위 (Ownership)

- **전체 프로젝트 기간**: `2024.07 – 2025.04` (전체 382커밋)
- **본인 참여·기여 구간**: `2024.08 – 2025.04` (300커밋, 주 기여자)

| 구분 | 범위 및 상세 내용 |
| :--- | :--- |
| **본인 핵심 기여** | • **4개 멀티모듈 전환**: `:app` · `:domain` · `:data` · `:di` 모듈 분리 및 의존성 역전 구성<br>• **Domain 계층 설계**: Repository 인터페이스 6종, UseCase 25종, 순수 Kotlin/JVM 엔티티 모델 6종 정의<br>• **이종 외부 API 격리**: DALDA 서버 API · Naver Search API를 Hilt `@Qualifier`로 분리하고 DTO–Domain–UI 매퍼 구성<br>• **뷰·컴포즈 공존 구조**: `BaseActivity<VB>` / `BaseFragment<VB>` ViewBinding 생명주기 관리(`onDestroyView()` 해제) 및 `SearchFragment` 등 주요 화면 `ComposeView`(`DisposeOnViewTreeLifecycleDestroyed`) 적용<br>• **검색 상태 & 로컬 DB**: `SearchViewModel` 다중 `StateFlow` + `debounce(500L)` 파이프라인, `Room`(`DaldaDatabase`, `SearchDao`, `BookmarkDao`) 구현 |
| **팀원 담당 영역 (구분)** | • CameraX / ML Kit 한국어 텍스트 인식 기반 주류 라벨 OCR 스캔 파이프라인 핵심 구현 |

---

## 2. 주요 기능

- **홈 / 카테고리 탐색**: 소주·맥주·사케·와인·위스키·전통주 6개 카테고리별 주류 조회, 추천 주류 및 북마크 연동
- **주류 검색**: 최근 검색어 로컬 저장(중복 제거·최신순 최대 5건), 입력 기반 `500ms` 디바운스 추천 검색어, 검색 결과 목록 탐색
- **주류 상세 & 블로그 후기 연동**: 주류 상세 정보 제공 및 Naver Search API 기반 블로그 리뷰 검색 연동
- **북마크 & 계정 관리**: Room 기반 북마크 로컬 영속화(`Flow<Boolean>` 상태 구독), 카카오 OAuth 로그인·온보딩·공지사항 조회

---

## 3. 멀티모듈 아키텍처

```mermaid
flowchart TB
    APP[":app\nUI · Fragments · Compose Screens · ViewModels"]
    DI[":di\nHilt Modules · NetworkModule · DynamicConverterFactory"]
    DATA[":data\nRetrofit Services · Room DAO · DataSources · RepositoryImpl · Mappers"]
    DOMAIN[":domain (Pure Kotlin/JVM)\nEntities · Repository Interfaces · UseCases"]

    APP --> DOMAIN
    APP --> DI
    DI --> DOMAIN
    DI --> DATA
    DATA --> DOMAIN
```

- `:domain`: Android 프레임워크 의존성이 없는 순수 Java/Kotlin 라이브러리 모듈로 비즈니스 모델·Repository 계약·UseCase를 보유합니다.
- `:data`: Remote/Local DataSource, Room(`DaldaDatabase`), Retrofit Service, DTO 및 Mapper를 구현합니다.
- `:di`: Hilt(`@SingletonComponent`) 바인딩과 네트워크·DB 인스턴스 제공 책임을 캡슐화합니다.

---

## 4. 핵심 기술 설계 포인트 (Why / How)

### ① 이종 외부 API 네트워크 격리 (`Hilt @Qualifier`)
- **문제**: Base URL과 인증 헤더 규격이 서로 다른 자체 서버(Bearer 토큰)와 Naver Search API(`X-Naver-Client-Id` / `X-Naver-Client-Secret`)를 동일 Retrofit/OkHttp 설정으로 공유할 수 없었습니다.
- **해결**: `QualifierAnnotation.kt`에 `@DaldaOkHttp` / `@DaldaRetrofit`과 `@NaverSearchOkHttp` / `@NaverSearchRetrofit`을 정의하고 `NetworkModule`에서 `HeaderInterceptor`와 `NaverSearchHeaderInterceptor`를 별도 클라이언트로 조립·주입했습니다.

### ② 다형성 JSON 파싱 & 혼합 직렬화 (`DynamicConverterFactory` + `DataDeserializer`)
- **문제**: 블로그 검색 응답(`BlogSearchDto`)은 `kotlinx.serialization`을 사용하고, 주류 응답 `Data`는 소주·맥주·사케·와인·위스키·전통주 6종에 따라 필드 구조가 달랐습니다.
- **해결**: `DynamicConverterFactory`에서 타입에 따라 `kotlinx.serialization`과 커스텀 `GsonBuilder`를 분기하고, `DataDeserializer`가 JSON 키 존재 여부(`aroma`/`finish`/`appearance`/`mouthfeel`/`acid`/`body`/`brewery` 등)를 판별해 6개 하위 DTO로 역직렬화한 뒤 계층별 Mapper로 변환합니다.

### ③ XML/ViewBinding ↔ Jetpack Compose 점진 공존
- **해결**: `BaseFragment<VB : ViewBinding>`의 `onDestroyView()`에서 `_binding = null`을 보장해 Fragment View 재생성 시 바인딩 참조 누수를 차단하고, `SearchFragment`를 비롯한 Compose 적용 화면에서는 `ComposeView`에 `ViewCompositionStrategy.DisposeOnViewTreeLifecycleDestroyed`를 명시해 Fragment View 생명주기와 Composition 폐기 시점을 일치시켰습니다.

### ④ 검색 상태 파이프라인 & Room 로컬 영속성 (`SearchViewModel` + `Room`)
- **상태 분리**: `SearchViewModel`에서 `query`, `uiState`, `recentSearchWordList`, `recommendAlcoholList`, `searchResultList`, `sideEffect`를 `StateFlow`로 분리하고 Compose 화면에서 `collectAsStateWithLifecycle()`로 안전하게 구독합니다.
- **불필요 호출 제어**: 추천 검색어 스트림에 `@OptIn(FlowPreview::class)` `debounce(500L)`과 `stateIn(viewModelScope, SharingStarted.WhileSubscribed(), emptyList())`를 적용해 타이핑 중 과도한 추천 갱신을 억제했습니다.
- **로컬 저장**: `SearchLocalDataSourceImpl` + `SearchDao`에서 기존 검색어 중복 여부를 확인·삭제 후 `OnConflictStrategy.IGNORE`로 재삽입해 최신순(`ORDER BY id DESC LIMIT 5`)을 유지하며, `BookmarkDao`는 `Flow<Boolean>`으로 북마크 상태를 반응형으로 제공합니다.

---

## 5. 기술 스택

| 분류 | 기술 및 버전 (`gradle/libs.versions.toml` 기준) |
| :--- | :--- |
| **Language / Build** | Kotlin `2.1.0`, AGP `8.5.2`, `compileSdk / targetSdk 34`, `minSdk 24`, Java 8 / 11 |
| **UI / Navigation** | Jetpack Compose (BOM `2024.06.00`, Material3 `1.3.0`), ViewBinding, Navigation SafeArgs (`2.7.7` / `2.8.4`), Coil `2.7.0` |
| **Architecture / DI** | Multi-module Clean Architecture (`app` · `domain` · `data` · `di`), Hilt `2.56` + KSP `2.1.0-1.0.29` |
| **Async / Reactive** | Kotlin Coroutines `1.10.1`, Flow / `StateFlow`, `collectAsStateWithLifecycle` |
| **Network / Serialization** | Retrofit `2.9.0`, OkHttp Logging `4.5.0`, `kotlinx-serialization-json` `1.8.0`, Gson `2.10.1` |
| **Local Storage** | Room `2.6.1`, SharedPreferences |
| **External SDK / Lint** | Kakao SDK `2.20.6`, CameraX `1.2.2`, ML Kit Korean Text Recognition `16.0.1`, ktlint `12.1.2` |

---

## 6. 모듈 구조 요약

```text
DALDA/
├── app/       # Fragment · Compose Screen · ViewModel · Navigation · ViewBinding Base
├── domain/    # Pure Kotlin/JVM Entity · Repository Interface · UseCase
├── data/      # RetrofitService · NaverSearchRetrofitService · Interceptors · Room DAO/Entity · RepositoryImpl
└── di/        # NetworkModule · RepositoryModule · DataSourceModule · DataModule · DynamicConverterFactory
```

---

## 7. 로컬 빌드 설정 (`local.properties`)

API 키와 서버 주소는 보안상 Git 추적에서 제외되어 있으며, 루트 경로의 `local.properties`에 아래 항목을 설정해야 빌드됩니다.

```properties
KAKAO_NATIVE_APP_KEY="..."
KAKAO_REDIRECT_URI="..."
SERVER_API_URL="..."
NAVER_SEARCH_API_URL="..."
NAVER_CLIENT_ID="..."
NAVER_CLIENT_SECRET="..."
```
