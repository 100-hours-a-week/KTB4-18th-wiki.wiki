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
<h3>1. 코드 스타일 가이드</h3>
<blockquote>
<p>Spring Boot + Java 기준으로 작성합니다.</p>
</blockquote>
<ol>
<li>EditorConfig 설정</li>
</ol>

설정 항목 | 값 | 설명
-- | -- | --
charset | utf-8 | 모든 소스 파일은 UTF-8 인코딩을 사용합니다.
end_of_line | lf | 운영체제와 관계없이 줄바꿈은 LF로 통일합니다.
indent_style | space | 탭 대신 공백을 사용합니다.
indent_size | 4 | Java 코드 들여쓰기는 공백 4칸을 사용합니다.
insert_final_newline | true | 모든 파일 마지막에는 개행을 추가합니다.
trim_trailing_whitespace | true | 줄 끝의 불필요한 공백을 제거합니다.
max_line_length | 120 | 한 줄 최대 길이는 120자입니다.

<p>추가 네이밍 규칙입니다.</p>

대상 | 규칙 | 예시
-- | -- | --
프로젝트/모듈명 | kebab-case | meomuneum-backend
Gradle Group | 역도메인 형식 | com.muse
Artifact | kebab-case | meomuneum-api
Java 클래스 | 명사형 PascalCase | MemberController
구현 클래스 | Impl 접미사 | MemberServiceImpl
DTO | Request, Response 접미사 | MemberCreateRequest
Entity | 단수형 명사 PascalCase | Member, OrderItem
메서드/변수 | camelCase | findUserById, createdAt
설정 속성 | kebab-case | spring.datasource.url
DB 테이블/컬럼 | snake_case | order_items, created_at
REST API 경로 | 복수형 명사 kebab-case | /api/v1/order-items


<!-- notionvc: 2c0fa5cf-8067-4137-9fd8-ad6c8b64f624 -->

<h4>커밋 메시지 형식</h4>
<pre><code>type: 제목 (#이슈번호)

본문 (선택 사항)
</code></pre>
<p>예시:</p>
<pre><code>feat: 회원 가입 API 추가 (#12)

회원 정보 검증 및 회원 저장 기능을 구현
</code></pre>
<h3>4. 추가 규칙</h3>
<ul>
<li>PR 제목은 커밋 메시지와 동일한 <code>type: 제목 (#이슈번호)</code> 형식을 유지합니다.</li>
<li>한 번의 PR은 하나의 목적만 가집니다.</li>
<li><code>main</code>, <code>dev</code> 브랜치에는 직접 push하지 않고 PR을 통해 병합합니다.</li>
<li>최소 1명 이상의 코드 리뷰 및 Approve 후 병합합니다.</li>
<li>API 변경 시 Swagger/OpenAPI 문서를 함께 갱신합니다.</li>
<li>API 응답 필드는 <code>camelCase</code>, DB 테이블 및 컬럼은 <code>snake_case</code>를 사용합니다.</li>
<li>성공·실패 응답은 프로젝트의 공통 응답 형식을 따릅니다.</li>
<li>주요 비즈니스 로직은 단위 테스트를 작성하고, API 변경 시 통합 테스트를 보완합니다.</li>
<li>PR 병합 전 아래 명령어를 실행하여 테스트와 빌드 성공을 확인합니다.</li>
</ul>
<pre><code>./gradlew clean test --no-daemon
./gradlew bootJar --no-daemon
</code></pre>
<ul>
<li>DB 비밀번호, JWT Secret, 외부 API Key 등 민감 정보는 환경 변수로 관리하며 Git에 커밋하지 않습니다.</li>
<li><code>.env.example</code> 또는 설정 예시 파일에 필요한 환경 변수 목록만 공유합니다.</li>
</ul>
<p>이 컨벤션을 준수하여 팀의 코드 품질을 유지하고 원활한 협업을 진행합시다.</p>
<!-- notionvc: f4577561-22ae-4e26-9952-afe53125d13e -->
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
