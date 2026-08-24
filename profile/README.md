<div align="center">

<br/>

# 🌏 Segye World

### 하루의 **일정**과 **소비**를 하나의 타임라인으로

일정 관리와 가계부를 따로 쓰면 *언제, 무엇을 하다 쓴 돈인지* 맥락이 사라집니다.<br/>
Segye World는 스케줄 · 투두 · 가계부를 한 화면에서 관리하는 모바일 앱입니다.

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
| [**front**](https://github.com/segye-world/front) | Flutter 모바일 앱 — 화면 · 라우팅 · API 클라이언트 | `Flutter` `Dart` `Dio` |
| [**back**](https://github.com/segye-world/back) | Spring Boot REST API — 인증 · 도메인 로직 · 영속성 | `Java 21` `Spring Boot` `JPA` `H2` |

---

## ✨ 핵심 기능

| | |
|---|---|
| 🗓️ **일정 관리** | 시간대(시작~종료) 기반 일정 등록, 색상 태깅, 일자별 조회 |
| ✅ **투두 관리** | 일정에 연결된 할 일 관리, 완료 체크, 일정 삭제 시 투두는 보존 |
| 💰 **가계부** | 수입/지출 기록, 카테고리 분류, 기간 · 월별 집계 |
| 🔗 **일정 ↔ 지출 연동** | 지출 기록에 일정을 연결해 "무엇을 하다 쓴 돈인지" 추적 |
| 👤 **회원 관리** | JWT 기반 회원가입 · 로그인, 비밀번호 변경, 회원 탈퇴 |

---

## 🏗️ 아키텍처

```
┌──────────────────────────────┐          ┌──────────────────────────────┐
│       Flutter (front)        │          │     Spring Boot (back)       │
│                              │          │                              │
│  screen/   화면 (UI)          │          │  Controller  ─ REST API      │
│  widgets/  공통 레이아웃        │  HTTP    │  Service     ─ 비즈니스 로직   │
│  services/ 도메인 API 클라이언트  │ ───────▶ │  Repository  ─ JPA 영속성     │
│  api/      Dio · 토큰 · 인터셉터 │   JWT    │  Entity      ─ 도메인 모델     │
│  models/   응답 모델            │          │                              │
│  routes/   라우팅              │          │      H2 (in-memory, MySQL)   │
└──────────────────────────────┘          └──────────────────────────────┘
```

- **인증** — 로그인 시 JWT 발급 → 클라이언트 인터셉터가 `Authorization: Bearer` 자동 부착 → 서버 필터가 검증 후 `memberId` 주입
- **응답 규격** — 모든 API가 `{ success, data, error }` 형태로 통일, 예외는 전역 핸들러가 일괄 변환
- **소유권 검증** — 모든 조회 · 수정 · 삭제를 토큰의 `memberId` 기준으로 필터링

---

## 🗂️ 도메인 모델

```mermaid
erDiagram
    MEMBER ||--o{ SCHEDULE : "작성"
    MEMBER ||--o{ TODO : "작성"
    MEMBER ||--o{ ACCOUNT_RECORD : "작성"
    SCHEDULE ||--o{ TODO : "포함(nullable)"
    CATEGORY ||--o{ ACCOUNT_RECORD : "분류"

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
        Long schedule_id FK "ON DELETE SET NULL"
        String label
        boolean is_done
        LocalDate date
    }
    CATEGORY {
        Long id PK
        String name
        CategoryType type "INCOME | EXPENSE"
    }
    ACCOUNT_RECORD {
        Long id PK
        Long member_id FK
        Long category_id FK
        Long amount
        LocalDateTime transaction_time
        Long schedule_id "nullable"
    }
```

---

## 🌱 협업 방식

**브랜치** — `main` ← Pull Request ← `feat/{이슈번호}/{기능명}`

**커밋 컨벤션** — `feat` · `fix` · `chore` · `refactor` · `docs`

```
feat: 일정 상세페이지 구현
fix: AuthApi 정적 호출 오류 및 deleteAccount 메서드 누락 수정
chore: 필요없는 내용들 삭제
```

모든 변경은 Issue → 브랜치 → PR 리뷰를 거쳐 `main`에 병합합니다.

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

<sub>**Segye World** · 2026 · 일정과 소비를 하나의 타임라인으로.</sub>

</div>
