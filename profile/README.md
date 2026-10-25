<div align="center">

<br/>

# 🌏 온하루 · Segye World

### 하루의 **일정**과 **소비**를 하나의 타임라인으로

일정 관리와 가계부를 따로 쓰면 *언제, 무엇을 하다 쓴 돈인지* 맥락이 사라집니다.<br/>
**온하루**는 스케줄 · 투두 · 가계부를 연결해, 하루의 계획과 실천, 소비의 맥락을 함께 기록하는 모바일 앱입니다.

<br/>

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Java](https://img.shields.io/badge/Java_21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)

<br/>

</div>

---

## 📦 Repositories

| Repository | 설명 | 스택 |
|:---|:---|:---|
| [**front**](https://github.com/segye-world/front) | Flutter 모바일 앱 — 화면 · 라우팅 · API 클라이언트 | `Flutter` `Dart` `Dio` `http` |
| [**back**](https://github.com/segye-world/back) | Spring Boot REST API — 인증 · 도메인 로직 · 영속성 | `Java 21` `Spring Boot` `JPA` `PostgreSQL` |

---

## ✨ 하루를 연결하는 기능

**계획하기 → 할 일 실행하기 → 소비 기록하기 → 하루 돌아보기**

약속이나 운동 같은 일정을 만들고, 그 일정의 할 일을 관리하며, 같은 활동에서 발생한 지출을 연결합니다. 날짜별 타임라인과 월별 가계부로 하루의 흐름과 소비 패턴을 함께 살펴볼 수 있습니다.

### 현재 구현한 기능

| 기능 | 서비스에서 할 수 있는 일 |
|---|---|
| 🗓️ **일정 타임라인** | 날짜를 선택해 시간대별 일정을 조회하고, 시간 구간을 골라 일정·할 일을 추가합니다. 펼치고 접는 타임라인과 공통 하단 탭으로 화면을 이동합니다. |
| ✅ **할 일 관리** | 일정에 연결된 할 일과 독립적인 할 일을 등록하고, 라벨 수정·삭제·완료 체크를 합니다. 일정이 삭제되어도 할 일은 보존됩니다. |
| 💰 **수입·지출 기록** | 금액·카테고리·수입원·메모를 기록하고, 날짜별 또는 카테고리별 목록을 조회하며 선택한 기록을 삭제합니다. |
| 🔗 **일정과 소비 연결** | 일정 등록 과정에서 수입·지출을 함께 기록해 어떤 활동에서 발생한 소비인지 연결합니다. |
| 📊 **월별 가계부** | 수입·지출 합계, 카테고리별 금액·비율, 최근 거래, 저축률을 조회합니다. |
| 🎯 **월 지출 목표** | 월별 지출 한도를 설정하고 잔여 예산을 확인합니다. |
| 🔔 **로컬 알림** | 미완료 할 일을 기준으로 일정 시작 30분 전·종료 10분 전·22시 하루 마무리 알림을 예약합니다. 알림을 누르면 해당 날짜로 이동합니다. 현재 Android에서 지원합니다. |
| 👤 **이메일 계정** | 이메일 회원가입·로그인, 비밀번호 변경, 로그아웃, 회원 탈퇴 기능을 제공합니다. |

### 앞으로 확장할 기능

| 영역 | 예정 기능 |
|---|---|
| **개인화된 분류** | 회원별 카테고리·수입원 분리, 가입 시 기본 카테고리 생성, 사용자 삭제 정책 |
| **편리한 로그인** | 카카오 로그인, 토큰 만료 대응·자동 로그인, 내 정보 조회 |
| **더 읽기 쉬운 타임라인** | 알약 모양 일정, 겹치는 일정의 폭 분할, 전날 스크롤과 날짜 전환, 일정 추가 팝업 |
| **연결 기록 편집** | 일정 삭제 UI, 수입·지출 추가·수정 시 일정 선택, 연결 일정 제목 표시 |
| **소비 피드백** | 월말까지 포함하는 요약 범위 정비, 전체보기의 지출 한도 진행 바·초과 경고, FCM 기반 주간 소비 리포트 |
| **안정적인 사용 경험** | API 오류 안내, 새로고침·거래 시각 저장 등 기본 흐름 정비, 예산 설정 회원의 탈퇴 및 일정 삭제 후 연결 기록 처리 |
| **출시와 운영** | 온하루 앱 이름·로고·아이콘 적용, 릴리즈 서명·HTTPS, 정책 페이지, Crashlytics, DB 마이그레이션·백업, CI/CD·롤백 |

구현 표시는 develop에 포함된 코드를 기준으로 하며, 출시·배포 완료를 뜻하지 않습니다. 앱 이름·applicationId의 실제 반영과 주간 리포트는 예정 작업입니다.

---

## 🏗️ 아키텍처

Flutter 앱이 Spring Boot REST API를 호출하고, 일정·할 일·소비 기록을 PostgreSQL에 저장합니다. 로컬 알림은 기기에서 예약하며, 서버 푸시·소셜 로그인·운영 배포 구성을 확장할 계획입니다.

```mermaid
flowchart LR
    subgraph MOBILE["Flutter 앱"]
        UI["일정 · 할 일 · 가계부 · 마이페이지"]
        CLIENT["API 클라이언트<br/>Dio · http · JWT"]
        LOCAL["Android 로컬 알림<br/>기기 설정 저장 · 예약"]
        UI --> CLIENT
        UI --> LOCAL
        LOCAL -->|"앞으로 7일 데이터 조회"| CLIENT
    end

    subgraph BACKEND["Spring Boot API"]
        AUTH["Spring Security<br/>JWT 인증 필터"]
        CONTROLLER["REST Controller"]
        SERVICE["도메인 Service"]
        REPO["Spring Data JPA"]
        AUTH --> CONTROLLER --> SERVICE --> REPO
    end

    CLIENT -->|"현재: HTTP + JWT"| AUTH
    REPO --> DB[("PostgreSQL")]

    KAKAO["예정: 카카오 로그인"] -.-> AUTH
    SERVICE -.-> FCM["예정: FCM 주간 리포트"]
    FCM -.-> UI
    CLIENT -.-> CADDY["예정: Caddy · HTTPS"]
    CADDY -.-> AUTH
    ACTIONS["예정: GitHub Actions<br/>테스트 · 배포 · 롤백"] -.-> BACKEND
    DB -.-> BACKUP["예정: 정기 백업<br/>서버 밖 보관"]
```

**실선은 현재 구성**, **점선은 예정 확장**입니다. Caddy 도입 후에는 앱이 HTTPS 프록시를 통해 API에 접근하는 구성을 목표로 합니다.

| 구성 요소 | 역할 |
|---|---|
| **화면·공통 UI** | 일정 타임라인, 수입·지출 목록, 예산, 계정·알림 설정과 공통 내비게이션 |
| **API 클라이언트** | 도메인별 요청·응답 모델, 인증 토큰 저장과 헤더 첨부 |
| **인증·도메인 API** | JWT 검증, 회원별 일정·할 일·기록·예산 처리, 공통 응답·예외 변환 |
| **PostgreSQL** | 회원·일정·할 일·카테고리·수입/지출·월별 예산 영속화 |
| **로컬 알림** | 로그인·데이터 변경·설정 저장 시 앞으로 7일 알림 재계산, 로그아웃 시 예약 해제 |
| **운영 확장 예정** | Flyway 스키마 관리, 운영 프로필, Docker Compose·HTTPS, CI/CD, 외부 백업·오류 수집 |

현재 카테고리는 공통 목록을 사용하며 회원별 분리는 예정입니다. 로컬 알림과 FCM 서버 푸시는 별도 구성입니다.

---

## 🗂️ 데이터 모델

아래 ERD는 현재 구현 모델입니다. 회원을 중심으로 일정·할 일·소비 기록·월별 예산을 연결합니다.

```mermaid
erDiagram
    MEMBER ||--o{ SCHEDULE : "일정 작성"
    MEMBER ||--o{ TODO : "할 일 작성"
    MEMBER ||--o{ ACCOUNT_RECORD : "수입과 지출 기록"
    MEMBER ||--o{ BUDGET : "월 한도 설정"
    SCHEDULE o|--o{ TODO : "선택적 연결"
    SCHEDULE o|..o{ ACCOUNT_RECORD : "논리 연결"
    CATEGORY ||--o{ ACCOUNT_RECORD : "수입과 지출 분류"
    CATEGORY o|--o{ ACCOUNT_RECORD : "수입원 참조"

    MEMBER {
        Long id PK
        String email UK
        String password "BCrypt"
    }
    SCHEDULE {
        Long id PK
        Long member_id FK
        String title
        LocalDate date
        int start_hour
        int end_hour
        String color_hex
    }
    TODO {
        Long id PK
        Long member_id FK
        Long schedule_id FK "nullable"
        String label
        boolean is_done
        LocalDate date
    }
    CATEGORY {
        Long id PK
        String name
        CategoryType type "INCOME 또는 EXPENSE"
    }
    ACCOUNT_RECORD {
        Long id PK
        Long member_id FK
        Long category_id FK
        Long source_category_id FK "nullable"
        Long amount
        LocalDateTime transaction_time
        Long schedule_id "nullable, 논리 연결"
        String memo "최대 500자 컬럼"
    }
    BUDGET {
        Long id PK
        Long member_id FK
        int year
        int month
        Long limit_amount
    }
```

- **기록의 분류와 수입원**: category_id는 수입·지출 종류를, source_category_id는 지출이 빠져나간 수입원(INCOME 카테고리)을 나타냅니다.
- **선택적인 일정 연결**: 할 일의 schedule_id는 일정 삭제 시 NULL이 되는 FK입니다. 가계부의 schedule_id는 현재 DB FK가 없는 논리 연결이며, 일정 삭제 후 정리 정책을 보완할 예정입니다.
- **월별 예산**: 회원·연도·월 조합을 유니크로 관리해 한 회원의 같은 달에 한도를 하나만 둡니다.
- **조회 인덱스**: 회원+날짜, 회원+거래 시각 기준으로 일정·할 일·가계부 조회를 지원합니다.

### 예정된 모델 확장

| 확장 | 목적 |
|---|---|
| **Category의 회원 소유 관계** | 개인별 분류·수입원과 기본 카테고리를 관리 |
| **소셜 계정·인증 수명 관리** | 카카오 계정 연결과 만료 대응 설계. 리프레시 토큰 도입 여부를 포함해 상세 모델 확정 예정 |
| **연결 일정 제목 응답** | 수입·지출에서 연결 일정의 이름을 함께 표시 |
| **삭제·마이그레이션 정책** | 예산·일정·연결 기록 정리, 기존 데이터 이관과 Flyway 버전 관리 |
| **주간 리포트·푸시 정보** | FCM 기반 리포트의 데이터·발송 대상 설계 예정 |

---

## 🔌 API

Base URL: `http://{host}:8080/api/v1`<br/>
인증: `Authorization: Bearer {accessToken}`

현재 구현된 백엔드 API입니다. 운영 HTTPS 주소는 배포 구성에서 확정할 예정입니다.

### 인증·회원

| Method | Endpoint | 인증 | 기능 |
|---|---|---|---|
| POST | `/auth/signup` | 불필요 | 이메일 회원가입 |
| POST | `/auth/login` | 불필요 | 로그인·JWT 발급 |
| PUT | `/members/me/password` | 필요 | 비밀번호 변경 |
| DELETE | `/members/me` | 필요 | 회원 탈퇴 |

### 일정·할 일

| Method | Endpoint | 기능 |
|---|---|---|
| POST | `/schedules` | 일정 등록 |
| GET | `/schedules?date=YYYY-MM-DD` | 날짜별 일정 조회 |
| PUT / DELETE | `/schedules/{id}` | 일정 수정 / 삭제 |
| POST | `/todos` | 할 일 등록 |
| GET | `/todos?date=YYYY-MM-DD` | 날짜별 할 일 조회 |
| PUT / DELETE | `/todos/{id}` | 라벨·완료 상태 수정 / 삭제 |

위 API는 인증이 필요합니다.

### 가계부·분류·예산

| Method | Endpoint | 인증 | 기능 |
|---|---|---|---|
| POST | `/account-records` | 필요 | 금액·거래 시각·메모·일정·수입원을 포함한 기록 등록 |
| GET | `/account-records?from=YYYY-MM-DD&to=YYYY-MM-DD` | 필요 | 기간별 기록 조회 |
| GET | `/account-records/monthly?year=YYYY&month=M` | 필요 | 월별 기록 조회 |
| GET | `/account-records/summary?year=YYYY&month=M` | 필요 | 월 수입·지출·잔여 예산·저축률·카테고리별 금액·최근 기록 |
| GET | `/account-records/category-summary?type=EXPENSE&year=YYYY&month=M` | 필요 | 수입 또는 지출의 카테고리별 금액·비율 |
| PUT / DELETE | `/account-records/{id}` | 필요 | 기록 수정 / 삭제 |
| GET | `/categories?type=INCOME` | 불필요 | 분류 목록 조회. type 생략 시 전체 |
| POST | `/categories` | 필요 | 카테고리·수입원 등록 |
| PUT / DELETE | `/categories/{id}` | 필요 | 카테고리·수입원 수정 / 삭제 |
| POST / PUT | `/budgets` | 필요 | 월별 지출 한도 저장 / 수정 |
| GET | `/budgets?year=YYYY&month=M` | 필요 | 월별 지출 한도 조회 |

카테고리별 집계의 type은 INCOME / EXPENSE이며, year·month는 함께 지정하거나 모두 생략할 수 있습니다. 수입원은 Category로 관리하므로 별도 payment-methods API는 사용하지 않습니다. 카테고리 조회 인증과 소유권 정책은 회원별 분리 시 변경할 예정입니다.

### 공통 응답과 API 문서

도메인 API는 공통 응답을 사용하며, 예외는 일관된 오류 형식으로 변환합니다.

```json
{
  "success": true,
  "data": {},
  "error": null
}
```

- **Swagger UI**: 서버 실행 후 `http://localhost:8080/swagger-ui/index.html`
- **헬스 확인**: 인증 없이 `GET /health`. API 접두어 밖의 별도 경로이며, 공통 응답 대신 상태·시각을 반환합니다.

### 예정 API·계약 확장

| 기능 | 예정 범위 |
|---|---|
| **내 정보** | `GET /members/me` 추가 |
| **기간별 일정·할 일** | 일정·할 일 조회에 from/to 기간 조건 지원 |
| **카카오 로그인** | 소셜 인증 및 계정 연계 API. 경로·요청/응답은 확정 예정 |
| **토큰 만료 대응** | 만료 정책 조정 또는 리프레시 토큰, 프론트 자동 로그인과 연계 |
| **회원별 카테고리** | 인증 회원 기준 조회·기본값 생성·삭제 정책과 소유권 검증 |
| **기록의 일정 제목** | 수입·지출 응답에 scheduleTitle 추가 |
| **주간 소비 리포트** | 리포트 조회·FCM 발송을 위한 계약 설계 예정 |

구현 기준: 2026-10-25 확인한 [front develop · c395559](https://github.com/segye-world/front/tree/c3955595c55fc3933e3d4887cee6782ed535bbd4), [back develop · 97813b5](https://github.com/segye-world/back/tree/97813b576c4b15c716263f395d60e2f6a7404c2a). 예정 기능은 개발 이슈 기준이며 출시 일정은 별도 확정합니다.

---

## 🌱 협업 방식

**브랜치** — 기능 브랜치 → Pull Request → `develop` 통합 → 출시 시 `main` 반영

**커밋 컨벤션** — `feat` · `fix` · `chore` · `refactor` · `docs`

```
feat: 일정 상세페이지 구현
fix: AuthApi 정적 호출 오류 및 deleteAccount 메서드 누락 수정
chore: 필요없는 내용들 삭제
```

변경은 Issue → 브랜치 → PR 리뷰 흐름으로 관리합니다.

---

## 👥 Team

<div align="center">

| <img src="https://github.com/sunny-sally.png" width="110" /> | <img src="https://github.com/Chaewon5227.png" width="110" /> |
|:---:|:---:|
| **김경민** | **채원** |
| [@sunny-sally](https://github.com/sunny-sally) | [@Chaewon5227](https://github.com/Chaewon5227) |
| Backend · Frontend | Frontend · Backend |

</div>

---

<div align="center">

<sub>**온하루 · Segye World** · 2026 · 일정과 소비를 하나의 타임라인으로.</sub>

</div>
