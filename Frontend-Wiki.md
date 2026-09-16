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

### 코드 컨벤션 (Prettier & ESLint)

**네이밍 규칙**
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
