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
<!-- notionvc: 4b31432c-de23-44b1-a0ff-f0b9a0c8d9b7 -->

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
