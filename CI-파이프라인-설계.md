# 2단계. CI(지속적 통합) 파이프라인 설계

---

# 1. 서비스 상황과 CI 설계 원칙

## 1.1 현재 개발 환경

머문음은 현재 AI 2명, Fullstack 2명, Cloud 2명으로 구성된 6명의 초기 팀이며, V1의 목표는 복잡한 개발·운영 체계를 구축하는 것보다 빠르게 서비스를 출시하고 사용자 피드백을 반영하는 것이다.

GitHub의 Source Repository는 다음과 같이 분리하여 관리한다.

- Frontend: React
- Backend: Spring Boot
- AI Server: FastAPI

배포 환경은 단일 App EC2에서 Nginx와 Docker Compose를 통해 Backend와 AI Server Container를 운영하는 구조다.

Frontend는 정적 Build 파일을 Nginx에서 제공하며, Backend와 AI Server의 배포 단위는 Container Image다.

따라서 CI의 최종 산출물은 다음과 같이 정의한다.

- Frontend: 배포 가능한 정적 Build Artifact
- Backend / AI Server: 배포 가능한 Container Image
- 모든 Artifact가 어떤 Commit에서 생성되었는지 확인할 수 있는 Commit SHA 기반 식별 정보

---

## 1.2 CI 도입 배경

서비스 초기에는 기능 추가와 오류 수정이 자주 발생할 것으로 예상된다.

개발자가 매번 수동으로 Lint, Test, Build, Docker Image 생성 여부를 확인하면 다음과 같은 문제가 발생할 수 있다.

| 문제 V1 대응                                           |                                                 |
| -------------------------------------------------- | ----------------------------------------------- |
| Build되지 않는 코드가 `main`에 Merge되는 문제                  | PR CI + Branch Protection으로 차단                  |
| 개발자 환경에서는 동작하지만 CI 또는 운영 환경에서는 Build되지 않는 문제       | 동일한 CI 환경에서 Build 검증                            |
| Dockerfile 또는 Dependency 변경으로 Image Build가 실패하는 문제 | PR 단계 Docker Image Build 검증                     |
| 배포된 Image의 Source Commit 추적이 어려운 문제                | Commit SHA 기반 Tag 정책으로 해결                       |
| Backend와 AI Server의 API 변경으로 연동 오류가 발생하는 문제        | V1에서는 Schema 변경 감지까지만 수행하고 실제 연동 동작 검증은 범위에서 제외 |

---

## 1.3 V1 CI 목표

V1 CI의 목표를 다음과 같이 정의한다.

> **PR 단계에서는 변경된 코드가** **`main`** **Branch에 Merge 가능한 상태인지 검증하고,** **`main`** **Merge 이후에는 실제** **`main`** **Commit을 기준으로 배포 가능한 Artifact를 생성한다.**

다음 두 가지를 전제로 한다.

1. 아직 자동화 Test가 충분하지 않은 초기 프로젝트라는 점을 고려하여, V1의 실질적인 품질 Gate는 **Lint와 Build 성공 여부**로 둔다.
2. CI는 검증 결과를 제공하며, 실제 Merge를 차단하는 것은 GitHub의 **Branch Protection과 Required Status Check**다. 따라서 CI와 Branch Protection을 하나의 품질 Gate로 구성한다.

자동화 Test는 각 Repository에 테스트가 추가되는 시점부터 CI Gate에 포함한다.

---

# 2. CI 도구 선택 및 필요성

## 2.1 평가 기준

CI 도구는 다음 기준으로 검토한다.

### 1. PR 및 Branch Protection과의 연동

CI 결과를 GitHub의 Required Status Check와 직접 연결할 수 있어야 한다.

PR 검증에 실패한 코드가 `main`에 Merge되지 않도록 하는 것이 V1 CI의 핵심 목적이기 때문이다.

### 2. 별도 CI Server 운영 여부

현재 Cloud 담당자는 2명이며 서비스 인프라 구축과 운영 환경 구성도 함께 담당한다.

따라서 CI 자체를 운영하기 위한 별도의 Server 구축, 장애 대응, Plugin 관리 등의 업무는 최소화한다.

### 3. 비용

전체 프로젝트 자금과 월 Cloud 예산을 고려했을 때, 3개 Repository의 CI를 지속적으로 실행할 수 있어야 한다.

---

## 2.2 후보 비교

| 후보 GitHub PR 연동 별도 Server 운영 비용 구조 판단  |                         |     |                         |        |
| -------------------------------------- | ----------------------- | --- | ----------------------- | ------ |
| **GitHub Actions**                     | 동일 플랫폼에서 직접 연동          | 불필요 | GitHub 정책에 따른 무료 사용량 제공 | **채택** |
| Jenkins                                | Plugin/Webhook 설정 필요    | 필요  | 별도 Server 비용 발생         | 미채택    |
| CircleCI                               | GitHub App 연동           | 불필요 | 무료 사용량 제공               | 미채택    |
| AWS CodeBuild                          | CodeConnections 등 별도 연동 | 불필요 | 사용량 기준 과금               | 미채택    |

---

## 2.3 GitHub Actions 채택

머문음은 Source Repository와 PR을 모두 GitHub에서 관리한다.

따라서 **GitHub Actions를 기본 선택으로 두고, 이를 벗어나야 할 이유가 있는지를 검토하는 방식**으로 판단했다.

### Jenkins

Jenkins는 높은 자유도를 제공하지만 CI를 구성하기 전에 Jenkins 자체를 운영할 Server를 구축해야 한다.

Server 구축 이후에도 Jenkins Server 관리가 Cloud 담당자의 운영 업무로 남는다.

Cloud 담당자가 2명뿐인 현재 상황에서는 CI 인프라 자체를 운영하기보다 서비스 인프라와 배포 안정성에 집중하는 것이 유리하다고 판단했다.

### CircleCI

GitHub App을 통한 PR 연동이 가능하고 별도 Server도 필요하지 않다.

하지만 GitHub Actions를 사용하는 경우와 비교해 외부 서비스의 계정과 Secret 관리 지점이 하나 더 증가하며, 현재 머문음의 CI 요구사항에서 이를 감수할 만큼 뚜렷한 이점이 없다.

### AWS CodeBuild

배포 환경이 AWS라는 장점은 있지만 GitHub와 별도로 IAM, CodeConnections, Build 설정 등을 관리해야 한다.

현재 필요한 CI 기능은 GitHub Actions만으로 충분하므로 추가적인 AWS CI 서비스를 도입하지 않는다.

---

## 2.4 예상되는 단점과 완화 방안

| 단점 완화 방안                                |                                              |
| --------------------------------------- | -------------------------------------------- |
| 3개 Repository에 유사한 Workflow가 중복될 수 있음   | 중복 관리가 실제 부담이 되는 시점에 Reusable Workflow 도입    |
| Workflow 수정 자체도 Commit/Push해야 검증 가능     | 별도 작업 Branch에서 검증 후 Squash Merge             |
| Private Repository 사용 시 무료 사용량을 초과할 가능성 | 실제 CI 사용량을 확인하고 필요 시 Runner 및 Workflow 최적화   |
| GitHub Actions에 대한 의존성이 생김              | CI 단계 자체는 표준 Build/Test 명령으로 유지하여 이전 가능성을 확보 |

---

# 3. 전체 CI 파이프라인

## 3.1 파이프라인 개요

머문음의 Source Repository는 Frontend, Backend, AI Server로 분리되어 있지만 실제 배포 단위는 각 Repository가 생성한 Artifact다.

따라서 CI의 역할은 다음으로 제한한다.

> **코드 변경을 배포 가능한 Artifact로 고정하고, 그 Artifact가 어떤 Commit에서 생성되었는지 식별 가능하게 만든다.**

서비스 초기에는 기능 추가와 오류 수정이 잦을 것으로 예상한다.

배포 단계에서 처음 Build 또는 Image Build 실패를 발견하면 수정과 Artifact 재생성만큼 사용자 피드백 반영이 늦어진다.

따라서 가능한 실패를 `main` Merge 이전 PR 단계에서 발견한다.

```mermaid
flowchart TD

    DEV["개발자<br/>작업 Branch"] --> PR["main 대상 PR"]

    PR --> CHECK{"Repository별<br/>PR CI"}

    CHECK -->|"실패"| FAIL["Status Check 실패<br/>Merge 차단"]
    FAIL --> DEV

    CHECK -->|"통과"| BP["Branch Protection<br/>Required Status Check"]

    BP --> MERGE["Squash Merge"]

    MERGE --> MAIN{"main CI"}

    MAIN -->|"실패"| MF["Artifact 생성 실패<br/>Discord 알림<br/>기존 운영 버전 유지"]

    MAIN -->|"Frontend"| FE["React Build"]
    MAIN -->|"Backend"| BE["Spring Build<br/>Docker Image Build"]
    MAIN -->|"AI"| AI["FastAPI Test/Lint<br/>Docker Image Build"]

    FE --> FEA["GitHub Actions Artifact<br/>frontend:commit-sha"]

    BE --> BET["backend:commit-sha"]
    AI --> AIT["ai-server:commit-sha"]

    BET --> ECR[("Amazon ECR<br/>최근 SHA Image 20개 보존")]
    AIT --> ECR

    FEA --> READY["배포 후보"]
    ECR --> READY

    READY -.-> CD["CD Pipeline<br/>배포 · 검증 · Rollback"]

```

---

## 3.2 단계별 책임

| 단계 검증 대상 산출물 실패 시  |                             |                      |                      |
| ------------------ | --------------------------- | -------------------- | -------------------- |
| PR Gate            | 변경된 코드가 Merge 가능한 상태인지      | 없음                   | Merge 차단             |
| Branch Protection  | Required Status Check 통과 여부 | 없음                   | Merge 불가             |
| `main` Workflow    | 실제 Merge 결과 Commit          | Image 또는 정적 Artifact | 해당 Commit의 배포 후보 미생성 |

PR 단계에서는 Docker Image를 Build하여 **Image 생성 가능 여부까지만 검증하고 Registry에는 Push하지 않는다.**

Merge되지 않은 PR의 Image까지 ECR에 저장하면 실제 배포 후보와 검증용 Image가 함께 누적되기 때문이다.

`main` Merge 이후에는 실제 배포 기준이 되는 Commit을 다시 검증하고, 성공한 경우에만 배포 가능한 Artifact를 생성한다.

Frontend 역시 `main` Workflow에서 생성한 정적 Build 결과를 GitHub Actions Artifact에 저장하며, CD에서는 이를 다시 Build하지 않고 동일 Artifact를 사용한다.

---

## 3.3 CI와 CD의 경계

`main` Merge는 해당 Commit이 **배포 가능한 상태임을 확인한 것**이며, 실제 운영 환경에 배포되었다는 의미는 아니다.

```mermaid
flowchart LR
    subgraph CI["CI 범위"]
        A["PR 검증"] --> B["main 재검증"] --> C["Artifact 생성"]
    end

    subgraph CD["CD 범위"]
        D["배포 시점 판단"] --> E["Container / 정적 파일 교체"] --> F["Rollback"]
    end

    C -.-> D

```

다음과 같은 현재 머문음 서비스의 App EC2의 실행 환경 특성으로 인해 CI의 역할을 제한한다.

- Backend 배포 시 신규·기존 Container가 일시적으로 함께 실행될 수 있어 가용 자원을 확인해야 한다.
- DB Schema 변경이 포함된 경우 배포 전 호환성 검토가 필요하다.
- Frontend와 Backend가 함께 변경된 경우 배포 순서를 조율해야 할 수 있다.

---

# 4. Branch 및 Merge 정책

## 4.1 Branch 전략

머문음은 `main` 하나의 장수 Branch와 짧게 유지되는 작업 Branch를 사용하는 **GitHub Flow** 방식을 사용한다.

`develop` Branch를 추가하는 Git Flow 계열도 검토했으나 V1에서는 사용하지 않는다.

현재 별도의 Staging 환경이 없으므로 `develop` Branch를 추가하더라도 이에 대응하는 독립적인 배포 환경이 존재하지 않는다.

Staging 환경이 도입되는 시점에 Branch 전략을 다시 검토한다.

| Branch 역할 수명  |                           |            |
| ------------- | ------------------------- | ---------- |
| `main`        | 배포 가능한 상태를 유지하는 기준 Branch | 영구         |
| 작업 Branch     | 기능 개발 및 오류 수정             | Merge 후 삭제 |

---

## 4.2 Branch 명명 규칙

`<type>/<issue-summary>` 형식을 사용한다.

| Type 용도 예시  |                     |                          |
| ----------- | ------------------- | ------------------------ |
| `feat`      | 기능 추가               | `feat/login`             |
| `fix`       | 오류 수정               | `fix/token-expire`       |
| `refactor`  | 동작 변경 없는 구조 개선      | `refactor/service-layer` |
| `chore`     | Build, 설정, CI 등의 작업 | `chore/ci-workflow`      |

---

## 4.3 PR 규칙

- 모든 변경은 PR을 통해 `main`에 반영한다.
- PR 본문에는 변경 내용과 확인 방법을 기재한다.
- V1에서는 팀원 Approve를 Merge 필수 조건으로 두지 않고 자동 리뷰를 보조적으로 활용한다.
- Repository별 실질 담당자가 1\~2명인 상황에서 형식적인 Approve 대기로 개발 속도가 저하되는 것을 피한다.
- PR은 리뷰 가능한 변경 단위로 유지한다.
- Required Status Check가 실패한 PR은 Merge할 수 없다.

---

## 4.4 Merge 방식

**Squash Merge로 통일한다.**

Squash Merge는 하나의 PR에서 발생한 여러 작업 Commit을 하나의 변경 단위로 정리한다.

이를 통해 다음 관계를 유지한다.

```
PR 1건
   ↓
main Commit 1개
   ↓
배포 Artifact 1개

```

Commit SHA만으로 Artifact 추적이 가능하기 때문에 Squash Merge가 기술적으로 필수적인 것은 아니다.

다만 V1에서는 PR, `main` Commit, 배포 Artifact의 변경 단위를 단순하게 대응시켜 History와 Rollback 기준을 이해하기 쉽게 유지하기 위해 사용한다.

Merge가 완료된 작업 Branch는 삭제한다.

---

## 4.5 Hotfix

V1에서는 별도의 Hotfix Branch를 두지 않는다.

긴급 수정도 동일하게 `fix/` Branch → PR → CI → Merge 과정을 거친다.

다만 운영 장애로 즉시 복구가 필요한 경우 코드 수정과 복구를 분리한다.

```
운영 장애
   ↓
이전 Commit SHA Artifact로 Rollback
   ↓
fix Branch에서 원인 수정
   ↓
PR → CI → Merge

```

즉, 서비스 복구를 위해 새로운 수정 Commit이 완료될 때까지 기다리지 않는다.

---

# 5. CI Trigger 정책

## 5.1 Trigger 설계 원칙

CI는 실행 횟수를 늘리는 것이 목적이 아니라 **다음 단계로 넘어가기 전에 필요한 검증을 수행하는 것**이 목적이다.

따라서 각 Trigger에는 명확한 역할을 부여한다.

| Trigger 대상 실행 내용 목적  |         |                                      |                                  |
| -------------------- | ------- | ------------------------------------ | -------------------------------- |
| `pull_request`       | `main`  | Lint / Test / Build / Image Build 검증 | 문제가 있는 코드의 Merge 차단              |
| `push`               | `main`  | Test / Build / Artifact 생성           | 실제 Merge Commit 기준 배포 후보 생성      |
| 작업 Branch Push       | 사용하지 않음 | -                                    | PR 이전의 모든 Push에 CI를 실행할 필요가 없음   |
| Git Tag 생성           | 사용하지 않음 | -                                    | V1은 Commit SHA를 Artifact 식별자로 사용 |

---

## 5.2 Pull Request Trigger

`main`을 대상으로 PR이 생성되거나 변경되면 CI를 실행한다.

목적은 **문제가 있는 코드가** **`main`****에 들어가기 전에 발견하는 것**이다.

검증에 실패하면 Required Status Check를 통과하지 못하므로 Merge를 차단한다.

PR 단계에서는 다음을 확인한다.

- Lint 통과 여부
- 자동화 Test가 존재하는 경우 Test 통과 여부
- 애플리케이션 Build 가능 여부
- Backend / AI Server의 Docker Image Build 가능 여부

PR 단계에서 생성한 Image는 ECR에 Push하지 않는다.

---

## 5.3 Main Branch Trigger

PR이 `main`에 Merge되어 새로운 Commit이 생성되면 다시 CI를 실행한다.

PR CI가 검증한 것은 Merge 이전의 코드 상태이며, 실제 배포 기준은 `main`에 생성된 최종 Commit이다.

따라서 실제 `main` Commit을 기준으로 Build하고 배포 Artifact를 생성한다.

- Frontend는 정적 Build 결과를 GitHub Actions Artifact로 저장한다.
- Backend와 AI Server는 Docker Image를 생성하여 ECR에 Push한다.

---

## 5.4 사용하지 않는 Trigger

### 작업 Branch Push

작업 중인 모든 Commit마다 전체 CI를 실행하지 않는다.

개발자는 Local 환경에서 기본적인 검증을 수행하고, 공유 및 Merge 후보가 된 PR부터 CI Gate를 적용한다.

### Git Tag

V1에서는 별도의 Release Tag 기반 CI를 사용하지 않는다.

배포 Artifact를 Commit SHA로 식별하기 때문에 Git Tag가 없어도 Source와 Artifact를 추적할 수 있다.

향후 `v1.1.0`, `v1.2.0`과 같이 정식 Release 단위를 운영하게 되면 Semantic Version과 Release Tag 도입을 검토한다.

---

# 6. Repository별 CI Pipeline

## 6.1 Frontend CI

Frontend는 React 애플리케이션이며 Nginx에서 정적 Build 파일을 제공한다.

따라서 Container Image를 만들지 않는다.

### PR

```
Checkout
↓
Node 환경 설정
↓
Dependency Install
↓
Lint
↓
Test
↓
Build
↓
PR Gate 통과

```

Test가 아직 존재하지 않는 경우 Test 단계는 생략하며, 테스트가 추가되는 시점부터 Required Check에 포함한다.

### Main

```
Checkout
↓
Node 환경 설정
↓
Dependency Install
↓
Lint / Test
↓
Build
↓
정적 Build Artifact 생성
↓
GitHub Actions Artifact Upload
↓
frontend-<commit-sha>

```

Frontend의 정적 Build 결과는 **`frontend-<commit-sha>`** **형식의 GitHub Actions Artifact로 저장한다.**

예:

```
frontend-a1b2c3d

```

CD에서는 Source Code를 다시 Checkout하여 Build하지 않고, CI에서 생성한 동일 Artifact를 다운로드하여 Nginx 정적 파일 경로에 배치한다.

이를 통해 다음 관계를 유지한다.

```
Source Commit
      ↓
CI에서 Build
      ↓
frontend-<commit-sha>
      ↓
CD에서 동일 Artifact 사용
      ↓
Nginx 배포

```

따라서 CI에서 검증한 결과물과 실제 운영 환경에 배포되는 결과물이 달라지는 것을 방지한다.

V1에서는 별도의 S3 Artifact 저장소를 추가하지 않고 이미 사용 중인 GitHub Actions의 Artifact 기능을 사용하여 운영 구성을 단순하게 유지한다.

장기적인 Artifact 보관이나 배포 이력 관리가 필요한 시점에는 S3 등의 별도 Artifact Storage 도입을 검토한다.

---

## 6.2 Backend CI

Backend는 Spring Boot 애플리케이션이며 최종 배포 단위는 Docker Image다.

### PR

```
Checkout
↓
JDK 설정
↓
Dependency Cache
↓
Test
↓
Build
↓
Docker Image Build
↓
PR Gate 통과

```

PR에서는 Image 생성 가능 여부까지만 확인하고 ECR에는 Push하지 않는다.

### Main

```
Checkout
↓
JDK 설정
↓
Dependency Cache
↓
Test
↓
Build
↓
Docker Image Build
↓
Commit SHA Tag
↓
Amazon ECR Push

```

최종 Image는 다음 형식으로 식별한다.

```
backend:<commit-sha>

```

---

## 6.3 AI Server CI

AI Server는 FastAPI 기반 Python 애플리케이션이며 Backend와 마찬가지로 Docker Image를 배포 단위로 사용한다.

### PR

```
Checkout
↓
Python 환경 설정
↓
Dependency Install
↓
Lint
↓
Test
↓
Docker Image Build
↓
PR Gate 통과

```

### Main

```
Checkout
↓
Python 환경 설정
↓
Dependency Install
↓
Lint
↓
Test
↓
Docker Image Build
↓
Commit SHA Tag
↓
Amazon ECR Push

```

최종 Image는 다음 형식으로 식별한다.

```
ai-server:<commit-sha>

```

---

## 6.4 Repository 간 통합 검증

Frontend, Backend, AI Server는 서로 다른 Repository에서 독립적으로 변경되므로 Repository 단위 CI만으로는 서비스 전체의 연동을 완전히 보장할 수 없다.

특히 Backend ↔ AI Server의 API 명세가 변경되면 각 Repository가 개별적으로 Build에 성공하더라도 실제 연동에서는 실패할 수 있다.

다만 V1에서는 세 Repository를 모두 실행하는 전체 E2E CI 환경까지 구축하지 않는다.

현재는 자동화 Test가 충분하지 않고, AI Server의 변경 빈도도 상대적으로 낮을 것으로 예상되므로 전체 통합 CI 구축 비용에 비해 얻는 효과가 제한적이라고 판단한다.

V1에서는 다음 수준까지만 검증한다.

- 각 Repository의 독립 Build
- Docker Image Build
- API Schema 변경 여부 확인
- 변경된 API 명세에 대한 담당 영역 간 확인

서비스가 안정화되고 자동화 Test가 확보되는 시점에 Backend ↔ AI Server Contract Test 또는 전체 통합 Test 도입을 검토한다.

---

# 7. Docker Image 관리 전략

## 7.1 Registry 선정

Backend와 AI Server의 Container Image Registry로 **Amazon ECR**을 사용한다.

현재 운영 환경이 AWS EC2에 구성되어 있어 ECR을 사용하면 별도의 외부 Registry 계정을 추가하지 않고 AWS IAM 기반으로 Image Push/Pull 권한을 관리할 수 있다.

V1에서는 Registry 자체의 고급 기능보다 **배포 가능한 Image를 안정적으로 저장하고 EC2에서 가져올 수 있는 것**이 중요하므로 AWS 환경과 직접 연결되는 ECR을 사용한다.

---

## 7.2 Repository 구성

Backend와 AI Server의 배포 주기와 Rollback 단위를 독립적으로 관리하기 위해 ECR Repository를 분리한다.

```
Amazon ECR
├── mumeuneum-backend
└── mumeuneum-ai

```

Frontend는 Container Image를 사용하지 않으므로 ECR Repository를 생성하지 않는다.

---

## 7.3 Image Tag 정책

배포 Artifact와 Source Code를 직접 연결할 수 있도록 **Git Commit SHA 기반 Tag를 사용한다.**

```
mumeuneum-backend:<commit-sha>
mumeuneum-ai:<commit-sha>

```

예:

```
mumeuneum-backend:a1b2c3d
mumeuneum-ai:93ab12f

```

Commit SHA를 사용하면 다음 관계를 추적할 수 있다.

```
운영 Image
    ↓
Image Tag
    ↓
Git Commit
    ↓
실제 Source Code

```

장애 발생 시에도 이전 Commit SHA의 Image를 지정하여 Rollback할 수 있다.

---

## 7.4 `latest` Tag

`latest` Tag를 실제 배포 대상 지정에 사용하지 않는다.

`latest`는 새로운 Image가 Push될 때 가리키는 대상이 변경될 수 있으므로 시간이 지난 후 동일한 Tag만으로 정확한 배포 버전을 확인하기 어렵다.

따라서 배포와 Rollback에는 변경되지 않는 Commit SHA Tag를 사용한다.

필요한 경우 사람이 최근 Image를 확인하기 위한 보조 Tag를 사용할 수 있지만, 실제 배포 기준은 항상 Commit SHA로 유지한다.

---

## 7.5 Semantic Version

V1에서는 `v1.1.0`, `v1.2.0` 형태의 Semantic Version을 기본 Image 식별자로 사용하지 않는다.

현재는 기능 추가와 수정이 빠르게 이루어지는 초기 단계이며 CI의 주요 목적은 각 배포 Artifact가 어느 Commit에서 생성되었는지 추적하는 것이다.

따라서 Commit SHA만으로 충분하다고 판단한다.

향후 정식 Release 단위를 관리해야 하는 시점에는 Semantic Version을 보조 Tag로 추가할 수 있다.

---

## 7.6 오래된 Image 관리

Image가 지속적으로 누적되지 않도록 **ECR Lifecycle Policy**를 적용한다.

머문음 V1은 기능 추가와 오류 수정으로 배포 빈도가 높을 것으로 예상되지만, 오래된 모든 Image를 장기간 보관할 필요는 없다.

따라서 Backend와 AI Server Repository별로 **Commit SHA Tag가 지정된 최근 20개의 Image를 보존**한다.

```
mumeuneum-backend
→ 최근 SHA Image 20개 보존

mumeuneum-ai
→ 최근 SHA Image 20개 보존

```

20개를 초과한 오래된 Image는 ECR Lifecycle Policy를 통해 자동으로 삭제한다.

V1의 Rollback 역시 최근 배포 Artifact를 기준으로 수행하며, 최근 20개의 Image를 Rollback 후보 범위로 유지한다.

기본 정책은 다음과 같다.

- Backend Repository의 Commit SHA Image 최근 20개 보존
- AI Server Repository의 Commit SHA Image 최근 20개 보존
- 최근 20개를 초과한 오래된 Image 자동 삭제
- Tag가 없는 Image는 배포 대상으로 사용할 수 없으므로 1일 후 자동 삭제
- PR 단계에서 생성한 검증용 Image는 ECR에 Push하지 않음

이를 통해 무제한 Image 누적을 방지하면서도 장애 발생 시 최근 버전으로 즉시 Rollback할 수 있는 범위를 확보한다.

서비스 운영 이후 실제 배포 빈도와 Rollback 패턴을 확인하여 20개의 보존 개수가 부족하거나 과도하다고 판단되는 경우 Lifecycle 기준을 조정한다.

---

# 8. CI 실패 처리 정책

## 8.1 기본 원칙

CI 실패는 단순한 알림이 아니라 **다음 단계로 진행하지 못하도록 하는 Gate**로 처리한다.

PR 단계와 `main` 단계의 실패는 서로 다르게 처리한다.

```
PR CI 실패
→ Merge 차단

main CI 실패
→ 이미 Merge된 상태
→ 새로운 Artifact 생성 및 배포 후보 등록 중단

```

---

## 8.2 단계별 실패 처리

| 실패 단계 처리 Merge / 배포 영향 확인 방법  |                        |                      |                          |
| ----------------------------- | ---------------------- | -------------------- | ------------------------ |
| Lint 실패                       | Workflow 중단            | PR Merge 차단          | GitHub PR Status         |
| Test 실패                       | Workflow 중단            | PR Merge 차단          | GitHub PR Status         |
| Application Build 실패          | 이후 단계 중단               | PR Merge 차단          | GitHub PR Status         |
| Docker Image Build 실패         | 이후 단계 중단               | PR Merge 차단          | GitHub PR Status         |
| `main` Build 실패               | Artifact 생성 중단         | 신규 배포 후보 없음          | GitHub Actions + Discord |
| `main` Docker Image Build 실패  | Image 생성 중단            | 신규 배포 후보 없음          | GitHub Actions + Discord |
| Frontend Artifact Upload 실패   | Artifact 생성 실패         | 신규 Frontend 배포 후보 없음 | GitHub Actions + Discord |
| ECR Push 실패                   | 해당 SHA를 배포 후보로 사용하지 않음 | 신규 배포 중단             | GitHub Actions + Discord |

---

## 8.3 PR CI 실패

PR CI에 실패하면 해당 PR 작성자가 원인을 수정한다.

Required Status Check가 성공하기 전에는 Merge할 수 없다.

실패한 Job의 Log는 GitHub Actions에서 확인한다.

Required Status Check의 우회 Merge는 원칙적으로 허용하지 않는다.

---

## 8.4 Main CI 실패

`main` Workflow가 실패한 경우 이미 Merge가 완료된 상태일 것이므로 Merge 자체를 되돌리는 것이 기본 대응은 아니다.

대신 해당 Commit의 Artifact가 정상적으로 생성되지 않았으므로 **배포 후보로 취급하지 않는다.**

기존 운영 버전은 그대로 유지하고 신규 Merge보다 `main` 복구를 우선한다.

```
main CI 실패
↓
신규 Artifact 생성 중단
↓
Discord 실패 알림
↓
기존 운영 버전 유지
↓
원인 수정
↓
새 PR
↓
CI 통과
↓
새 Artifact 생성

```

---

## 8.5 CI 실패 알림 정책

모든 CI 실패를 Discord로 알리지 않는다.

PR 단계의 실패는 PR 작성자가 GitHub의 Required Status Check와 GitHub Actions Log를 통해 즉시 확인할 수 있으므로 별도의 Discord 알림을 전송하지 않는다.

반면 `main` Workflow 실패는 배포 가능한 Artifact 생성이 중단된 상태이므로 팀 전체가 빠르게 인지할 필요가 있다.

따라서 다음과 같이 알림 범위를 구분한다.

| 실패 상황 알림 대상 알림 방법            |        |                          |
| ---------------------------- | ------ | ------------------------ |
| PR Lint / Test / Build 실패    | PR 작성자 | GitHub PR Status         |
| PR Docker Image Build 실패     | PR 작성자 | GitHub PR Status         |
| `main` Build 실패              | 팀      | GitHub Actions + Discord |
| Frontend Artifact Upload 실패  | 팀      | GitHub Actions + Discord |
| `main` Docker Image Build 실패 | 팀      | GitHub Actions + Discord |
| ECR Push 실패                  | 팀      | GitHub Actions + Discord |

Discord 알림은 **Discord Webhook**을 사용한다.

`main` Workflow에서 Build, Artifact Upload, Docker Image Build 또는 ECR Push가 실패하면 GitHub Actions가 Discord Webhook을 호출하여 팀의 CI 알림 채널에 실패 사실을 전송한다.

```
GitHub Actions
↓
main Workflow 실패
↓
failure() 조건 확인
↓
Discord Webhook 호출
↓
팀 CI 알림 채널

```

V1에서는 별도의 Alerting 시스템을 추가하지 않고 **GitHub Status Check + Discord Webhook** 조합으로 CI 실패를 전달한다.

---