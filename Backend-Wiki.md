# 프로젝트 이름 Backend Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[Backend Repository](여기에_백엔드_레포_URL_삽입)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [ERD](#ERD)
> - [API](#API)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| MM/DD ~ | 작업 내용 작성 |

<br />

<h2>컨벤션 룰</h2>
<ul>
<li>
<p>프론트엔드</p>
</li>
<li>
<p>백엔드</p>
</li>
</ul>
<h3>1. 코드 스타일 가이드</h3>
<blockquote>
<p>Frontend는 Prettier + ESLint를 사용하며, Backend는 IntelliJ formatter와 Checkstyle 설정을 사용합니다.</p>
</blockquote>
<h4>1. EditorConfig 설정</h4>

설정 항목 | 값 | 설명
-- | -- | --
charset | utf-8 | 모든 소스 파일은 UTF-8을 사용합니다.
end_of_line | lf | 운영체제와 관계없이 줄바꿈은 LF로 통일합니다.
indent_style | space | 탭 대신 공백을 사용합니다.
indent_size | 2 (Frontend), 4 (Backend) | React/TypeScript는 2칸, Java는 4칸 들여쓰기를 사용합니다.
insert_final_newline | true | 모든 파일 마지막에는 개행을 추가합니다.
trim_trailing_whitespace | true | 줄 끝의 불필요한 공백을 제거합니다.
max_line_length | 120 | 한 줄 최대 길이는 120자입니다.


<h4>커밋 메시지 형식</h4>
<pre><code>type: 제목 (#이슈번호)

본문 (선택 사항)
</code></pre>
<p>예시:</p>
<pre><code>feat: 사용자 로그인 API 추가 (#12)

JWT 기반 로그인 및 액세스 토큰 발급 기능을 구현
</code></pre>
<h3>4. 추가 규칙</h3>
<h4>브랜치 전략</h4>
<ul>
<li><code>main</code>: 운영 배포용 브랜치</li>
<li><code>develop</code>: 개발 통합 브랜치</li>
<li><code>feature/기능명</code>: 단일 기능 개발 브랜치 (예: <code>feature/login-page</code>)</li>
<li><code>fix/버그명</code>: 버그 수정 브랜치 (예: <code>fix/order-date-filter</code>)</li>
</ul>
<h4>PR 및 코드 리뷰</h4>
<ul>
<li>PR 제목은 커밋 메시지와 동일하게 <code>type: 제목 (#이슈번호)</code> 형식을 사용합니다.</li>
<li>하나의 PR은 하나의 목적에 집중합니다.</li>
<li><code>main</code>과 <code>develop</code> 브랜치에는 직접 push하지 않습니다.</li>
<li>최소 1명 이상의 Approve 후 병합합니다.</li>
<li>UI 또는 사용자 흐름 변경 시 스크린샷·데모를 첨부합니다.</li>
<li>민감 정보, 디버그 코드, 사용하지 않는 import 및 불필요한 파일은 PR에 포함하지 않습니다.</li>
</ul>
<p>기본 PR 템플릿은 아래 형식을 사용합니다.</p>
<pre><code class="language-markdown">## 작업 내용 / 이슈
- 관련 이슈: Closes #
- 작업 목적:

## 변경 요약
- 변경 전:
- 변경 후:

## 영향 범위
- 영향받는 기능 또는 화면:
- API / DB / 외부 연동:
- 영향 없음:

## 리뷰어가 꼭 봐야 할 부분 (선택)
- `파일명:라인`:
- 검토가 필요한 이유:
- 고려한 대안 또는 질문:

## 테스트 방법
### 자동화 테스트
- 실행 명령어:
- 결과:

### 수동 테스트
1.
2.
3.

- 기대 결과:
- 실제 결과:

## 스크린샷 또는 데모
| 변경 전 | 변경 후 |
| --- | --- |
|  |  |

## 체크리스트
- [ ] 하나의 목적에 집중된 PR입니다.
- [ ] 필요한 테스트를 추가·수정하고 실행했습니다.
- [ ] UI 변경 시 스크린샷 또는 데모를 첨부했습니다.
- [ ] 민감 정보, 디버그 코드, 불필요한 파일이 포함되지 않았습니다.
</code></pre>
<p>복잡하거나 배포 위험이 있는 PR은 기본 템플릿에 아래 내용을 추가합니다.</p>
<ul>
<li>핵심 설계 또는 구현 방식</li>
<li>성능·보안·개인정보·외부 시스템 영향</li>
<li>알려진 제한 사항과 후속 작업</li>
<li>배포 순서 및 Feature Flag 사용 여부</li>
<li>DB 마이그레이션 여부</li>
<li>롤백 방법</li>
</ul>
<h4>API 및 데이터 통신</h4>
<ul>
<li>REST API는 자원 중심의 복수형 명사를 사용합니다. (예: <code>/users</code>, <code>/posts</code>, <code>/order-items</code>)</li>
<li>HTTP 메서드의 역할을 준수합니다.
<ul>
<li><code>GET</code>: 조회</li>
<li><code>POST</code>: 생성</li>
<li><code>PUT</code>: 전체 수정</li>
<li><code>PATCH</code>: 부분 수정</li>
<li><code>DELETE</code>: 삭제</li>
</ul>
</li>
<li>API 요청·응답 필드명은 <code>camelCase</code>로 통일합니다.</li>
<li>성공·실패 응답은 공통 JSON 구조를 사용합니다.</li>
</ul>
<pre><code class="language-json">{
  &quot;success&quot;: true,
  &quot;data&quot;: {},
  &quot;error&quot;: null
}
</code></pre>
<ul>
<li>에러는 HTTP 상태 코드와 서비스 내부 Custom Code, 사용자 메시지를 함께 제공합니다.</li>
<li>Swagger/OpenAPI를 기준으로 API 명세를 관리하며, API 변경 시 함께 갱신합니다.</li>
</ul>
<h4>환경 변수·테스트·CI/CD</h4>
<ul>
<li><code>.env.example</code>에 필요한 환경 변수 목록을 공유합니다.</li>
<li>실제 API Key, DB 비밀번호, 토큰 등 민감 정보는 Git에 커밋하지 않습니다.</li>
<li>주요 비즈니스 로직에는 단위 테스트를 작성합니다.</li>
<li>백엔드 API 변경 시 통합 테스트를 작성하거나 기존 테스트를 보완합니다.</li>
<li><code>pre-commit</code>에서 린트와 포맷팅을 수행합니다.</li>
<li><code>pre-push</code>에서 기본 테스트 통과 여부를 확인합니다.</li>
</ul>
<pre><code class="language-bash">cd frontend
npm run lint
npm run build

cd backend
./gradlew clean test --no-daemon
./gradlew bootJar --no-daemon
</code></pre>
<p>이 컨벤션을 준수하여 코드 품질을 유지하고 원활한 협업을 진행합니다.</p>
<hr>
<p><a href="https://app.notion.com/p/3dd20cf707ec808685edd50675ec1afe?pvs=21">컨벤션 정의(이전 버전)</a></p>
<!-- notionvc: 8b8fdd18-40c7-4221-933e-52cc42324cb2 -->## 컨벤션 룰

- 프론트엔드
    
    
- 백엔드

### 1. 코드 스타일 가이드

> Frontend는 Prettier + ESLint를 사용하며, Backend는 IntelliJ formatter와 Checkstyle 설정을 사용합니다.
> 

#### 1. EditorConfig 설정

| 설정 항목 | 값 | 설명 |
| --- | --- | --- |
| charset | utf-8 | 모든 소스 파일은 UTF-8을 사용합니다. |
| end_of_line | lf | 운영체제와 관계없이 줄바꿈은 LF로 통일합니다. |
| indent_style | space | 탭 대신 공백을 사용합니다. |
| indent_size | 2 (Frontend), 4 (Backend) | React/TypeScript는 2칸, Java는 4칸 들여쓰기를 사용합니다. |
| insert_final_newline | true | 모든 파일 마지막에는 개행을 추가합니다. |
| trim_trailing_whitespace | true | 줄 끝의 불필요한 공백을 제거합니다. |
| max_line_length | 120 | 한 줄 최대 길이는 120자입니다. |

#### 2. 네이밍 컨벤션

저장소·폴더는 `kebab-case`, React 컴포넌트와 Java 클래스는 `PascalCase`, Java 패키지는 소문자로 통일합니다.

#### Frontend — React + TypeScript

| 대상 | 규칙 | 예시 |
| --- | --- | --- |
| 프로젝트/저장소 | `kebab-case` | `meomuneum-frontend` |
| 폴더 | `kebab-case` | `user-profile`, `order-history` |
| React 컴포넌트 | `PascalCase` | `UserProfile.tsx` |
| 일반 TS 파일 | `camelCase` + 역할 접미사 | `user.api.ts`, `user.types.ts` |
| React Hook | `use` + `PascalCase` | `useAuth.ts`, `useOrderDetail.ts` |
| Interface / Type | `PascalCase` | `User`, `OrderStatus` |
| Props 타입 | 컴포넌트명 + `Props` | `UserProfileProps` |
| Event Handler Props | `on` 접두사 | `onClick`, `onSubmit` |
| 변수 / 함수 | `camelCase` | `getUserData`, `submitOrder` |
| Boolean 변수 | `is`, `has`, `should` 접두사 | `isLoading`, `hasError` |
| 상수 | `UPPER_SNAKE_CASE` | `API_BASE_URL` |
| 환경 변수 | `VITE_` + `UPPER_SNAKE_CASE` | `VITE_API_BASE_URL` |

```
frontend/
└── src/
    ├── app/
    ├── pages/
    │   └── OrderDetailPage.tsx
    ├── features/
    │   └── order/
    │       ├── OrderList.tsx
    │       ├── order.api.ts
    │       ├── order.types.ts
    │       └── useOrderList.ts
    ├── components/
    │   └── common/
    │       └── Button.tsx
    └── assets/
```

#### Backend — Spring Boot

| 대상 | 규칙 | 예시 |
| --- | --- | --- |
| 프로젝트/모듈 | `kebab-case` | `meomuneum-backend` |
| Gradle Group | 역도메인 형식 | `com.muse` |
| Artifact | `kebab-case` | `meomuneum-api` |
| 기본 패키지 | 소문자 | `com.muse.meomuneum` |
| 도메인 패키지 | 소문자, 도메인 기준 분리 | `com.muse.meomuneum.user` |
| 클래스 | 명사형 `PascalCase` | `MemberController` |
| 구현체 | `Impl` 접미사 | `MemberServiceImpl` |
| Controller | `Controller` 접미사 | `MemberController` |
| Service | `Service` 접미사 | `MemberService` |
| Repository | `Repository` 접미사 | `MemberRepository` |
| DTO | `Request`, `Response` 접미사 | `MemberCreateRequest` |
| Entity | 단수형 명사 `PascalCase` | `Member`, `OrderItem` |
| 메서드 / 변수 | 동사형 `camelCase` | `findUserById`, `createdAt` |
| 상수 | `UPPER_SNAKE_CASE` | `MAX_LOGIN_ATTEMPTS` |
| 설정 속성 | `kebab-case` | `spring.datasource.url` |
| DB 테이블 / 컬럼 | `snake_case` | `order_items`, `created_at` |
| REST API 경로 | 복수형 명사 `kebab-case` | `/api/v1/users` |

```
backend/
└── src/main/java/com/muse/meomuneum/
    ├── user/
    │   ├── UserController.java
    │   ├── UserService.java
    │   ├── UserRepository.java
    │   ├── User.java
    │   ├── UserCreateRequest.java
    │   └── UserResponse.java
    ├── order/
    ├── global/
    │   ├── config/
    │   ├── exception/
    │   └── response/
    └── MeomuneumApplication.java
```

프론트엔드와 백엔드 모두 기술 계층보다 `user` 같은 **도메인 중심 구조**를 우선합니다.

### 2. CheckStyle 설정

| 항목 | 규칙 |
| --- | --- |
| 클래스명 | `PascalCase`를 사용합니다. |
| 변수명 및 메서드명 | `camelCase`를 사용하며, 메서드는 동사로 시작합니다. |
| 상수명 | `UPPER_SNAKE_CASE`를 사용합니다. |
| 패키지명 | 모두 소문자를 사용하고 도메인 단위로 구성합니다. |
| 탭 사용 | 탭 대신 공백을 사용합니다. Java는 4칸, TypeScript는 2칸입니다. |
| 줄 바꿈 | 120자를 초과하면 의미 있는 단위로 줄을 나눕니다. |
| 최대 라인 길이 | 최대 120자입니다. URL 등 불가피한 문자열은 예외로 합니다. |
| 제어문 블록 `{}` | 모든 `if`, `for`, `while` 문에 중괄호를 사용합니다. |
| 연산자 배치 | 연산자는 줄 앞이 아닌 이전 줄 끝에 배치합니다. |
| import 순서 | Java 표준 → 외부 라이브러리 → 프로젝트 내부 순서로 작성합니다. 와일드카드 import는 사용하지 않습니다. |
| 주석 스타일 | 코드의 동작보다 의도·제약사항·결정 배경을 설명합니다. 오래된 주석은 수정 또는 제거합니다. |

### 3. 커밋 메시지 컨벤션

**커밋 메시지는 `type: 제목` 형식을 따릅니다.**

**제목 규칙**

- 제목은 영어 `lower-case` 또는 자연스러운 한국어 문장형으로 작성합니다.
- 제목 끝에 마침표(`.`)를 사용하지 않습니다.
- 제목은 최소 5자 이상, 전체 헤더는 72자 이하로 작성합니다.
- 하나의 커밋에는 하나의 목적만 포함합니다.

| 타입 | 설명 |
| --- | --- |
| build | 빌드 설정, 의존성, Gradle·npm 설정 변경 |
| chore | 코드 동작과 무관한 설정 및 기타 작업 |
| content | 이미지, 문구, 정적 콘텐츠 수정 |
| docs | README, API 명세 등 문서 수정 |
| feat | 새로운 기능 추가 |
| fix | 버그 수정 |
| refactor | 기능 변경 없는 코드 구조 개선 |
| style | 포맷팅, 공백 등 동작과 무관한 스타일 수정 |
| test | 테스트 코드 추가 또는 수정 |
| deploy | CI/CD, 배포 환경, 인프라 관련 변경 |

#### 커밋 메시지 형식

```
type: 제목 (#이슈번호)

본문 (선택 사항)
```

예시:

```
feat: 사용자 로그인 API 추가 (#12)

JWT 기반 로그인 및 액세스 토큰 발급 기능을 구현
```

### 4. 추가 규칙

#### 브랜치 전략

- `main`: 운영 배포용 브랜치
- `develop`: 개발 통합 브랜치
- `feature/기능명`: 단일 기능 개발 브랜치 (예: `feature/login-page`)
- `fix/버그명`: 버그 수정 브랜치 (예: `fix/order-date-filter`)

#### PR 및 코드 리뷰

- PR 제목은 커밋 메시지와 동일하게 `type: 제목 (#이슈번호)` 형식을 사용합니다.
- 하나의 PR은 하나의 목적에 집중합니다.
- `main`과 `develop` 브랜치에는 직접 push하지 않습니다.
- 최소 1명 이상의 Approve 후 병합합니다.
- UI 또는 사용자 흐름 변경 시 스크린샷·데모를 첨부합니다.
- 민감 정보, 디버그 코드, 사용하지 않는 import 및 불필요한 파일은 PR에 포함하지 않습니다.

기본 PR 템플릿은 아래 형식을 사용합니다.

```markdown
## 작업 내용 / 이슈
- 관련 이슈: Closes #
- 작업 목적:

## 변경 요약
- 변경 전:
- 변경 후:

## 영향 범위
- 영향받는 기능 또는 화면:
- API / DB / 외부 연동:
- 영향 없음:

## 리뷰어가 꼭 봐야 할 부분 (선택)
- `파일명:라인`:
- 검토가 필요한 이유:
- 고려한 대안 또는 질문:

## 테스트 방법
### 자동화 테스트
- 실행 명령어:
- 결과:

### 수동 테스트
1.
2.
3.

- 기대 결과:
- 실제 결과:

## 스크린샷 또는 데모
| 변경 전 | 변경 후 |
| --- | --- |
|  |  |

## 체크리스트
- [ ] 하나의 목적에 집중된 PR입니다.
- [ ] 필요한 테스트를 추가·수정하고 실행했습니다.
- [ ] UI 변경 시 스크린샷 또는 데모를 첨부했습니다.
- [ ] 민감 정보, 디버그 코드, 불필요한 파일이 포함되지 않았습니다.
```

복잡하거나 배포 위험이 있는 PR은 기본 템플릿에 아래 내용을 추가합니다.

- 핵심 설계 또는 구현 방식
- 성능·보안·개인정보·외부 시스템 영향
- 알려진 제한 사항과 후속 작업
- 배포 순서 및 Feature Flag 사용 여부
- DB 마이그레이션 여부
- 롤백 방법

#### API 및 데이터 통신

- REST API는 자원 중심의 복수형 명사를 사용합니다. (예: `/users`, `/posts`, `/order-items`)
- HTTP 메서드의 역할을 준수합니다.
    - `GET`: 조회
    - `POST`: 생성
    - `PUT`: 전체 수정
    - `PATCH`: 부분 수정
    - `DELETE`: 삭제
- API 요청·응답 필드명은 `camelCase`로 통일합니다.
- 성공·실패 응답은 공통 JSON 구조를 사용합니다.

```json
{
  "success": true,
  "data": {},
  "error": null
}
```

- 에러는 HTTP 상태 코드와 서비스 내부 Custom Code, 사용자 메시지를 함께 제공합니다.
- Swagger/OpenAPI를 기준으로 API 명세를 관리하며, API 변경 시 함께 갱신합니다.

#### 환경 변수·테스트·CI/CD

- `.env.example`에 필요한 환경 변수 목록을 공유합니다.
- 실제 API Key, DB 비밀번호, 토큰 등 민감 정보는 Git에 커밋하지 않습니다.
- 주요 비즈니스 로직에는 단위 테스트를 작성합니다.
- 백엔드 API 변경 시 통합 테스트를 작성하거나 기존 테스트를 보완합니다.
- `pre-commit`에서 린트와 포맷팅을 수행합니다.
- `pre-push`에서 기본 테스트 통과 여부를 확인합니다.

```bash
cd frontend
npm run lint
npm run build

cd backend
./gradlew clean test --no-daemon
./gradlew bootJar --no-daemon
```

이 컨벤션을 준수하여 코드 품질을 유지하고 원활한 협업을 진행합니다.

<br />

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)

<br />

## ERD
> [ERD 이미지 또는 링크 삽입](https://www.erdcloud.com/d/EQXuiyMRWbgdPSDm2)

<br />

## API
1. [API 인증 흐름](API 인증 흐름 링크)
2. [API 응답 규격](응답 규격 링크)
3. [에러 메세지 목록](에러 목록 링크)

<br />

## 배포 환경 및 CI/CD 파이프라인
> 관련 구성 및 파이프라인 설명 작성

<br />

## 코드 품질 관리 도구
> 예시 <br>

| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| .editorconfig |  |  |
| Checkstyle |  |  |
| JaCoCo |  |  |
| Java Test Fixtures |  |  |
| SonarQube |  |  |
