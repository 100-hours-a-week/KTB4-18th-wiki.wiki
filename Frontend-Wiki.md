# 프로젝트 이름 Frontend Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[Frontend Repository](여기에_프론트엔드_레포_URL_삽입)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [사용 라이브러리](#사용-라이브러리)
> - [디자인 시스템](#디자인-시스템)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)
> - [테스트 전략](#테스트-전략)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| MM/DD ~ | 작업 내용 |

<br />

<h2>컨벤션 룰</h2>
<h3>코드 컨벤션 (Prettier &amp; ESLint)</h3>
<p><strong>네이밍 규칙</strong></p>

<br />

항목 | 케이스 규칙
-- | --
폴더명, 일반 파일명, 변수 및 함수명, 서버 응답 데이터 | camelCase
React 컴포넌트명 및 컴포넌트 파일명 | PascalCase
React Hook | use + PascalCase
Interface / Type | PascalCase
Props 타입 | 컴포넌트명 + Props
Boolean 변수 | is, has, should 접두사
상수 | UPPER_SNAKE_CASE
환경 변수 | VITE_ + UPPER_SNAKE_CASE

<br />

예시:
<pre><code>
components/
├── common/
│   └── Button.tsx
features/
└── orderHistory/
    ├── OrderList.tsx
    ├── orderApi.ts
    ├── orderTypes.ts
    └── useOrderList.ts
</code></pre>

<pre><code>
interface UserProfileProps {
  userId: number;
  onClick: () => void;
}

const API_BASE_URL = import.meta.env.VITE_API_BASE_URL;

const isLoading = true;
const getUserData = async () => {};
</code></pre>

<br />

**Prettier**

옵션 | 값 | 설명
-- | -- | --
trailingComma | all | 마지막 요소 뒤에 쉼표를 추가합니다.
tabWidth | 2 | 들여쓰기는 공백 2칸을 사용합니다.
semi | true | 문장 끝에 세미콜론을 사용합니다.
singleQuote | true | 문자열에 작은따옴표를 사용합니다.
bracketSpacing | true | 객체 중괄호 내부에 공백을 둡니다.
jsxBracketSameLine | false | JSX 닫는 꺾쇠괄호를 다음 줄에 배치합니다.
printWidth | 100 | 한 줄 최대 길이는 100자로 제한합니다.

<br />

> 최신 Prettier에서는 jsxBracketSameLine 대신 bracketSameLine 옵션을 사용합니다.

<br />

**ESLint**


항목 | 설정 내용
-- | --
기본 설정 | ESLint 권장 규칙과 React 권장 규칙을 적용합니다.
TypeScript 설정 | typescript-eslint 권장 규칙을 적용합니다.
글로벌 환경 | Browser, ES2021 환경을 사용합니다.
무시 폴더 | node_modules, dist, coverage는 검사에서 제외합니다.
플러그인 | react, react-hooks, react-refresh, @typescript-eslint를 사용합니다.
커스텀 룰 | 미사용 변수·import는 오류로 처리하고, console.log는 경고로 처리합니다.
Hooks 규칙 | Hook은 컴포넌트 최상위에서만 호출하며, 의존성 배열을 준수합니다.
Props 검증 | TypeScript 타입을 사용하므로 react/prop-types 규칙은 비활성화합니다.

<br />

## 깃 브랜치 전략

**기본 브랜치**

브랜치 | 설명
-- | --
main | 운영 배포를 위한 안정 브랜치입니다. 직접 push하지 않습니다.
dev | 기능 개발 내용을 통합하고 테스트하는 브랜치입니다.

<br />

**작업 브랜치 네이밍 규칙**

브랜치 타입 | 네이밍 패턴 | 예시
-- | -- | --
기능 추가 | feature/#이슈번호 | feature/#12
버그 수정 | bug/#이슈번호 | bug/#24
리팩토링 | refactor/#이슈번호 | refactor/#31

<br />

- 하나의 브랜치는 하나의 이슈 또는 작업 목적만 담당합니다.
- 작업 브랜치는 최신 `dev` 브랜치를 기준으로 생성합니다.
- 작업 완료 후 PR을 통해 `dev` 브랜치에 병합합니다.

<br />

## 커밋 메시지

<p>커밋 메시지는 type: 제목 (#이슈번호) 형식을 따릅니다.</p>

<pre><code>feat: 메인 페이지 UI 구현 (#12)<code><pre>

<br />

커밋 유형 | 설명
-- | --
feat | 새로운 기능 추가
fix | 버그 수정
docs | README, 문서, 주석 외 문서 수정
style | 포맷팅, 공백, 세미콜론 등 기능 변화 없는 스타일 수정
refactor | 기능 변화 없이 코드 구조 개선
test | 테스트 코드 추가 또는 수정
chore | 설정, 패키지, 빌드 등 기타 작업
design | UI, CSS, 스타일 컴포넌트 등 디자인 변경
comment | 코드 주석 추가 또는 수정
rename | 파일·폴더·변수 등의 이름 변경
remove | 파일·코드·기능 제거
BREAKING CHANGE | 하위 호환성이 깨지는 변경
HOTFIX | 운영 환경의 긴급 버그 수정

<br />

- 제목 끝에 마침표를 사용하지 않습니다.
- 제목은 간결하고 변경 내용을 명확하게 작성합니다.
- 하나의 커밋에는 하나의 목적만 담습니다.
- 필요하면 본문에 변경 배경, 영향 범위, 주의사항을 작성합니다.

<br />

## PR 컨벤션
<p>PR 제목은 아래 형식을 사용합니다.</p>
<pre><code>태그 - 작업 내용<code><pre>
<p>예시:</p>
<pre><code>
Feature - 메인 페이지 UI 구현
Fix - 로그인 토큰 만료 오류 수정
Design - 주문 상세 페이지 반응형 스타일 적용
<code><pre>

<br />

태그 | 의미 | 설명
-- | -- | --
Refactor | 코드 구조 개선 | 기능 변화 없이 구조, 가독성, 재사용성을 개선합니다.
Perf | 성능 개선 | 렌더링, 로딩, API 요청 등 성능을 개선합니다.
Remove | 코드/파일 제거 | 사용하지 않는 코드, 파일, 의존성을 제거합니다.
Fix | 버그 수정 | 의도와 다르게 동작하는 문제를 수정합니다.
Hotfix | 긴급 수정 | 운영 환경에서 즉시 대응이 필요한 문제를 수정합니다.
Feature | 기능 추가 | 신규 화면, 기능, 사용자 흐름을 구현합니다.
Design | UI/스타일 수정 | CSS, 레이아웃, 반응형, 디자인 시스템을 수정합니다.
Revert | 변경 사항 되돌리기 | 이전 커밋 또는 PR의 변경을 되돌립니다.
Merge | 브랜치 병합 | 브랜치 간 병합을 위한 PR입니다.
Comment | 주석 추가/수정 | 코드 주석 또는 설명을 추가·수정합니다.
DB | DB 관련 변경 | API 데이터 구조, DB 스키마 등 연동 변경을 포함합니다.

<br />

<p>PR 본문에는 다음 내용을 포함합니다.</p>
<pre><code>## 작업 내용 / 이슈
- 관련 이슈: Closes #
- 작업 목적:

## 변경 요약
- 변경 전:
- 변경 후:

## 테스트 방법
- 실행 명령어:
- 테스트 결과:

## 스크린샷 또는 데모
&gt; UI 또는 사용자 흐름 변경 시 첨부합니다.
&gt; 변경이 없으면 `해당 없음`으로 작성합니다.

## 체크리스트
- [ ] 하나의 목적에 집중된 PR입니다.
- [ ] 린트 및 빌드 검사를 완료했습니다.
- [ ] 필요한 테스트를 추가·수정했습니다.
- [ ] UI 변경 시 스크린샷 또는 데모를 첨부했습니다.
- [ ] 민감 정보, 디버그 코드, 불필요한 파일을 제거했습니다.
</code></pre>
<ul>
<li>PR은 최소 1명 이상의 Approve 후 병합합니다.</li>
<li><code>main</code>, <code>dev</code> 브랜치에는 직접 push하지 않습니다.</li>
<li>병합 전 <code>npm run lint</code>, <code>npm run build</code>를 실행합니다.</li>
</ul>
<!-- notionvc: c39e5387-843f-49bc-8013-e7c9a288201e -->

<br />

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)

<br />

## 사용 라이브러리

| 라이브러리 | 역할 / 설명 |
|------------|------------------|
| 예시 라이브러리명 | 설명 작성 |
|  |  |
|  |  |

<br />

## 디자인 시스템
- [1. 컬러 시스템](링크)
- [2. 폰트 시스템](링크)
- [3. 컴포넌트 구조](링크)

<br />

## 배포 환경 및 CI/CD 파이프라인
> 구성 내용 작성

<br />

## 코드 품질 관리 도구
| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| 도구명 |  |  |
|  |  |  |

<br />

## 테스트 전략
| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| 도구명 |  |  |
|  |  |  |
