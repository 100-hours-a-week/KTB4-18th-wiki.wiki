# 3단계. CD(지속적 배포) 파이프라인 설계

---

# 1. 서비스 상황과 CD 설계 원칙

머문음 V1의 운영 환경은 다음과 같다.

- Frontend: React 정적 Build 파일
- Backend: Spring Boot Container
- AI Server: FastAPI Container
- Reverse Proxy: Nginx
- Application Server: 단일 EC2
- Database: Amazon RDS MySQL
- Backend / AI Image Registry: Amazon ECR
- Frontend Artifact: GitHub Actions Artifact
- Application 실행: Docker Compose

CI가 완료되면 다음과 같은 배포 가능한 Artifact가 생성된다.

```
Frontend
→ frontend-<commit-sha>

Backend
→ mumeuneum-backend:<commit-sha>

AI Server
→ mumeuneum-ai:<commit-sha>

```

CD에서는 Source Code를 다시 Build하지 않고 **CI에서 검증한 Artifact를 그대로 운영 환경에 배포하는 것**을 원칙으로 한다.

수동 배포만 사용할 경우 배포할 때마다 운영자가 EC2에 접속해 Image를 Pull하고 Container를 교체해야 한다. 이 과정이 반복되면 잘못된 Image 배포, Health Check 누락, Rollback 절차 차이와 같은 운영 실수가 발생할 수 있다.

따라서 CD의 목적은 단순히 배포 명령을 자동화하는 것이 아니라 다음과 같이 정의한다.

> **CI에서 생성된 Artifact를 항상 동일한 절차로 배포하고, 신규 Version을 검증한 뒤 운영 Traffic을 전환하며, 문제가 발생하면 기존 Version으로 빠르게 복구한다.**

---

# 2. CD 방식 및 Trigger 정책

## 2.1 Continuous Deployment 선택

머문음 V1은 출시 이후 사용자 피드백을 빠르게 반영하면서 기능 추가와 오류 수정을 자주 반복해야 하는 초기 서비스다.

배포할 때마다 별도의 실행이나 승인을 기다리면 수정이 끝나도 실제 운영 반영까지 시간이 더 걸릴 수 있다.

따라서 `main` Branch는 **언제든 운영에 배포할 수 있는 상태**로 유지하며, `main` CI가 성공해 Artifact 생성까지 완료되면 CD Pipeline을 자동으로 실행하는 **Continuous Deployment 방식**을 사용한다.

```
PR
↓
PR CI
↓
Required Status Check
↓
main Merge
↓
main CI
↓
Artifact 생성
↓
CD 자동 실행

```

다만 자동 배포가 곧바로 신규 Version을 사용자에게 노출한다는 의미는 아니다.

CD에서는 기존 Version을 유지한 상태에서 신규 Version을 먼저 실행하고, Readiness Check와 Smoke Test를 통과한 경우에만 Traffic을 전환한다. 검증에 실패하면 기존 Version을 유지하고, 전환 이후 문제가 발생하면 이전 Version으로 Rollback한다.

즉, 수동 승인 대신 다음 Gate를 사용한다.

```
PR CI
→ main 재검증
→ 신규 Version 선기동
→ Readiness Check
→ Smoke Test
→ Traffic Switching
→ 배포 후 검증
→ 필요 시 Rollback

```

자동 배포를 위해 다음 원칙을 함께 적용한다.

- 미완성 기능은 `main`에 Merge하지 않는다.
- 필요한 경우 Feature Flag를 사용한다.
- Repository 간 변경은 일정 기간 Backward Compatibility를 유지한다.
- 기존 API나 DB Column을 즉시 제거하는 파괴적 변경은 피한다.

V1에서는 별도의 Staging 환경을 운영하지 않는다. 초기 서비스에서 Staging까지 상시 운영하기보다 CI와 배포 과정의 자동 검증을 우선하며, 서비스 성장으로 배포 실패 비용이 커지는 시점에 도입을 검토한다.

---

# 3. 배포 전략

## 3.1 전략 비교

| 전략 장점 현재 머문음에서의 판단          |                                 |                               |
| --------------------------- | ------------------------------- | ----------------------------- |
| Recreate                    | 구현이 가장 단순함                      | 신규 Container 기동 동안 서비스 중단 발생  |
| Rolling Update              | 점진적인 교체 가능                      | 다중 Instance 환경에서 효과적          |
| 완전한 Blue-Green              | 전환과 Rollback이 명확함               | 별도 EC2 또는 이중 환경 운영이 V1 대비 과도함 |
| **Nginx Traffic Switching** | 단일 EC2에서도 신/구 Version을 함께 실행 가능 | **채택**                        |

머문음은 초기 서비스로 기능 추가와 오류 수정에 따라 배포가 자주 발생할 것으로 예상한다.

기존 Container를 먼저 종료하면 Spring Boot가 기동되는 동안 서비스가 중단될 수 있으므로, 정상적인 배포 과정에서 Application 재기동으로 인한 중단을 최소화하는 것을 목표로 한다.

다만 단일 EC2 자체 장애에 대한 무중단까지 V1에서 보장하지는 않는다.

---

## 3.2 Traffic Switching 방식

현재 운영 중인 Container를 바로 종료하지 않고 신규 Container를 별도의 Slot에 먼저 실행한다.

예를 들어 현재 Blue Slot이 운영 중이라면 Green Slot에 신규 Version을 실행한다.

```
현재

Nginx
  ↓
backend-blue
  ↓
Backend v1

신규 배포

Nginx
  ↓
backend-blue
  ↓
Backend v1

backend-green
  ↓
Backend v2

```

이때 신규 Version은 아직 실제 사용자 Traffic을 받지 않는다.

신규 Version이 Readiness Check와 Smoke Test를 통과한 경우에만 Nginx의 Upstream을 변경한다.

```
Before

Nginx
  ↓
backend-blue
  ↓
v1

```

```
After

Nginx
  ↓
backend-green
  ↓
v2

```

신규 Version 검증에 실패하면 Green Slot만 종료하고 기존 Blue Slot은 그대로 유지한다.

즉, 현재 전략은 **Blue / Green 두 Slot을 단일 EC2 안에서 사용하고, 실제 Version 전환은 Nginx Traffic Switching으로 수행하는 방식으로 결정했다.**

---

## 3.3 배포 전략의 전제: 메모리 여유

Traffic Switching 방식은 배포 중 일정 시간 동안 기존 Version과 신규 Version을 동시에 실행해야 한다.

평상시에는 다음과 같이 하나의 Backend Container만 실행된다.

```
Nginx
Backend v1
AI Server
OS / Docker

```

Backend 배포 중에는 잠시 다음과 같은 상태가 된다.

```
Nginx
Backend v1
Backend v2 # 생성
AI Server
OS / Docker

```

따라서 평상시 서비스 운영에 필요한 자원만 확보하면 되는 것이 아니라, **배포 대상 Container 하나를 추가로 실행할 수 있는 Memory 여유까지 확보해야 한다.**

EC2 용량은 다음 기준으로 판단한다.

```
평상시 최대 Memory 사용량
+
배포 대상 신규 Container Memory
+
운영 안전 여유

```

평상시 Backend가 약 1.5GB를 사용한다면 Backend 배포 시에는 기존 Container와 신규 Container가 동시에 실행되어 약 1.5GB의 Memory가 추가로 필요할 수 있다.

따라서 Traffic Switching 방식은 **신/구 Container를 동시에 실행할 수 있는 자원 여유가 있다는 것을 전제로 한다.**

---

## 3.4 메모리 부족 시 배포 정책

배포 전 현재 EC2의 Memory, Disk, Docker 상태를 확인한다.

다음 조건을 만족하지 못하면 신규 Slot을 실행하지 않는다.

- 신규 Container를 실행할 Memory 여유가 있음
- Disk 공간이 충분함
- Docker Daemon이 정상 상태임

자원이 부족한 경우 자동으로 Recreate 방식으로 전환하지 않는다.

```
Memory 충분
↓
신규 Slot 실행
↓
Traffic Switching 배포 진행

```

```
Memory 부족
↓
신규 Slot 실행하지 않음
↓
기존 Version 유지
↓
배포 실패 처리
↓
Discord 알림

```

자동으로 기존 Container를 종료한 뒤 신규 Container를 실행하면 예상하지 못한 서비스 중단이 발생할 수 있기 때문이다.

따라서 V1에서는 **신/구 Container를 동시에 실행할 자원이 없으면 배포 자체를 중단하고 기존 Version을 유지하는 것**을 원칙으로 한다.

---

## 3.5 Docker Compose Slot 구성

Backend와 AI Server는 각각 Blue와 Green 두 개의 Service Slot을 Docker Compose에 정의한다.

```yaml
services:
  backend-blue:
    image: ${BACKEND_BLUE_IMAGE}
    container_name: backend-blue
    env_file:
      - /run/mumeuneum/backend.env
    ports:
      - "127.0.0.1:8081:8080"

  backend-green:
    image: ${BACKEND_GREEN_IMAGE}
    container_name: backend-green
    env_file:
      - /run/mumeuneum/backend.env
    ports:
      - "127.0.0.1:8082:8080"

```

두 Container를 항상 동시에 실행하지는 않는다.

현재 Blue가 운영 중이라면 다음 배포에서는 Green Slot에 신규 Image를 실행한다.

```
backend-blue
→ backend:a1b2c3d
→ 운영

backend-green
→ backend:f7e8d9c
→ 신규 배포 후보

```

EC2에는 배포 Script를 둔다.

```
/opt/mumeuneum/deploy-backend.sh <commit-sha>

```

GitHub Actions는 SSM Run Command를 통해 이 Script를 실행한다.

```
GitHub Actions
↓
SSM Run Command
↓
deploy-backend.sh f7e8d9c

```

배포 Script는 현재 Active Slot을 확인하고 반대쪽 Slot을 신규 배포 대상으로 선택한다.

```
Nginx → Blue
↓
EC2 자원 확인
↓
Green 선택
↓
신규 Image Pull
↓
Green 실행
↓
Readiness / Smoke Test
↓
Nginx → Green
↓
기존 Blue 종료

```

다음 배포에서는 반대로 Blue Slot을 사용한다.

---

# 4. Component별 배포 흐름

## 4.1 Backend

Backend `main` CI에서 ECR Push가 성공하면 CD를 자동 실행한다.

```
main CI 성공
↓
ECR Push
↓
SSM Run Command
↓
Active Slot 확인
↓
EC2 자원 확인
↓
Inactive Slot 선택
↓
신규 Image Pull
↓
신규 Container 실행
↓
Readiness Check
↓
Smoke Test
↓
Nginx 설정 변경
↓
nginx -t
↓
Traffic Switching
↓
배포 후 검증
↓
기존 Container 종료

```

배포 전에는 다음을 확인한다.

- 신규 Container를 추가로 실행할 수 있는 Memory 여유
- Disk 여유 공간
- Docker Daemon 상태

자원이 부족하면 신규 Container를 실행하지 않고 기존 Version을 유지하며 배포 실패로 처리한다.

---

## 4.2 AI Server

AI Server 역시 Backend와 동일한 방식으로 별도의 Slot을 사용한다.

```
AI main CI
↓
ECR Push
↓
EC2 자원 확인
↓
Inactive AI Slot 실행
↓
Readiness Check
↓
Smoke Test
↓
Backend 연결 대상 전환
↓
기존 AI Container 종료

```

Backend와 AI Server가 함께 변경되는 경우 어느 쪽이 먼저 배포되더라도 동작할 수 있도록 일정 기간 API 호환성을 유지한다.

---

## 4.3 Frontend

Frontend는 Container가 아니라 GitHub Actions Artifact를 배포한다.

```
frontend-<commit-sha>

```

배포 흐름은 다음과 같다.

```
Frontend main CI
↓
Artifact 생성
↓
CD 자동 실행
↓
Artifact Download
↓
신규 Release Directory 배치
↓
current Symbolic Link 전환
↓
Smoke Test
↓
배포 완료

```

정적 파일은 기존 경로에 바로 덮어쓰지 않는다.

```
/var/www/mumeuneum/releases/
├── a1b2c3d/
├── f7e8d9c/
└── 93ab12f/

/var/www/mumeuneum/current
→ /var/www/mumeuneum/releases/f7e8d9c

```

문제가 발생하면 `current` Symbolic Link를 이전 Release Directory로 되돌린다.

---

# 5. 배포 검증 및 Rollback

## 5.1 배포 검증

Container가 실행 중이라는 사실만으로 배포 성공으로 판단하지 않는다.

```
Container Running
≠
Application Ready
≠
Service 정상 동작

```

신규 Version에 대해 다음을 확인한다.

### Readiness Check

```
GET /actuator/health

```

확인 항목:

- Application 정상 기동
- RDS 연결 가능
- 필수 설정 적용
- 필수 외부 의존성 연결 가능

### Smoke Test

- 기본 API 응답 확인
- 인증이 필요 없는 Read API 확인
- Backend ↔ AI 최소 연결 확인
- 기대하는 HTTP `2xx` 응답 여부 확인

운영 데이터를 변경하는 Write Test는 기본 Smoke Test에서 제외한다.

---

## 5.2 실패 시 처리

| 실패 상황 처리                  |                                  |
| ------------------------- | -------------------------------- |
| EC2 자원 부족                 | 신규 Slot 실행 안 함, 기존 Version 유지    |
| 신규 Container 실행 실패        | 신규 Container 제거, 기존 Version 유지   |
| Readiness / Smoke Test 실패 | Traffic 전환하지 않음                  |
| Nginx 설정 검증 실패            | 기존 Upstream 유지                   |
| Traffic 전환 후 검증 실패        | 이전 Slot으로 자동 Rollback            |
| 기존 Container 종료 후 문제 발견   | 이전 SHA Image를 Inactive Slot에 재배포 |
| Frontend 검증 실패            | 이전 Release로 Symbolic Link 복구     |

Traffic Switching 이후 기존 Container는 바로 종료하지 않고 짧은 안정화 구간 동안 유지한다.

---

## 5.3 자동 Rollback 기준

자동 Rollback 대상:

- 신규 Version Health Check 실패
- 배포 후 Smoke Test 실패
- 신규 Container 비정상 종료 또는 반복 Restart
- Nginx 설정 검증 / Reload 실패
- 주요 API가 기대한 응답을 반환하지 않음

다음 항목은 V1에서 운영 참고 지표로 사용하며 자동 Rollback 기준으로 사용하지 않는다.

- 일시적인 CPU 상승
- Memory 증가
- 단일 5xx
- 개별 Error Log
- 사용자 행동 지표 변화

운영 Baseline이 확보되면 향후 다음 기준을 추가한다.

- 5xx Error Rate
- p95 / p99 Latency
- CPU / Memory 지속 임계치
- 주요 비즈니스 Metric

---

## 5.4 DB Schema 변경

Application만 이전 Version으로 Rollback했을 때 DB Schema와 호환되지 않을 수 있으므로 파괴적인 Schema 변경을 한 번에 적용하지 않는다.

```
1차
신규 Column 추가
↓
기존 Application도 정상 동작

2차
신규 Application에서 새 Column 사용

3차
기존 Column 제거

```

자동 Deployment에서는 **Backward Compatible Migration을 기본 원칙**으로 한다.

---

# 6. 배포 보안

## 6.1 GitHub Actions → EC2

EC2에 직접 SSH Key를 저장하고 접속하는 방식은 기본으로 사용하지 않는다.

```
GitHub Actions
↓
OIDC
↓
CD IAM Role
↓
SSM Run Command
↓
App EC2
↓
배포 Script

```

이를 통해 장기 AWS Access Key와 EC2 SSH Key 사용을 줄인다.

운영 EC2의 SSH 22 Port는 기본 차단하며, 운영자의 직접 접근이 필요한 경우 Session Manager를 우선 사용한다.

---

## 6.2 ECR Credential

```
CI Role
→ ECR Push

EC2 Instance Role
→ ECR Pull

```

EC2에 장기 Registry Credential을 저장하지 않는다.

---

## 6.3 Application Secret

Application Secret은 Parameter Store 또는 Secrets Manager에서 관리한다.

```
GitHub Actions
↓
Commit SHA
↓
SSM Run Command
↓
EC2 배포 Script
↓
Parameter Store / Secrets Manager
↓
Runtime env 파일
↓
Container

```

예:

```
/run/mumeuneum/backend.env

```

파일 권한은 다음과 같이 제한한다.

```bash
chmod 600 /run/mumeuneum/backend.env

```

Docker Compose에서는 `env_file`로 주입한다.

```yaml
env_file:
  - /run/mumeuneum/backend.env

```

Secret은 Source Code, Docker Image, CI Artifact, GitHub Actions Log와 분리한다.

---

# 7. 전체 CI/CD Pipeline

```mermaid
flowchart TD

    DEV["작업 Branch"] --> PR["main 대상 PR"]

    PR --> PRCI{"PR CI<br/>Lint / Test / Build / Image Build"}

    PRCI -->|"실패"| FAIL["Merge 차단"]
    FAIL --> DEV

    PRCI -->|"성공"| BP["Branch Protection"]

    BP --> MERGE["Squash Merge"]

    MERGE --> MAINCI{"main CI<br/>Commit 재검증"}

    MAINCI -->|"실패"| CIFAIL["Artifact 생성 실패<br/>CD 실행 안 함"]

    MAINCI --> ART["Artifact 생성"]

    ART --> CD["CD 자동 실행"]

    CD --> RESOURCE{"EC2 자원 확인"}

    RESOURCE -->|"부족"| KEEP["기존 Version 유지<br/>배포 실패"]

    RESOURCE -->|"충분"| NEW["Inactive Slot에<br/>신규 Version 실행"]

    NEW --> HC{"Readiness Check<br/>Smoke Test"}

    HC -->|"실패"| KEEP

    HC -->|"성공"| SWITCH["Traffic / Release Switching"]

    SWITCH --> VALIDATE{"배포 후 검증"}

    VALIDATE -->|"성공"| COMPLETE["배포 완료"]

    VALIDATE -->|"실패"| ROLLBACK["이전 Version Rollback"]

```

---

# 8. 현재 구조의 한계

## 8.1 단일 EC2

Blue와 Green Container가 모두 하나의 EC2에서 실행되므로 EC2 자체 장애에는 대응할 수 없다.

---

## 8.2 배포 중 자원 경쟁

현재 Traffic Switching 방식은 신/구 Container를 동시에 실행할 Memory 여유가 필요하다.

따라서 평상시 Application만 실행할 수 있는 수준으로 EC2를 선정해서는 안 되며, **배포 시 추가 Container까지 실행할 수 있는 자원 여유를 Instance 선정 기준에 포함해야 한다.**

Memory 여유가 부족하면 배포 자체가 중단되므로 배포 실패가 자주 발생할 수 있다.

이 상황이 반복되면 다음 순서로 개선한다.

```
Container Memory 사용량 최적화
↓
EC2 Scale-Up
↓
다중 Application Instance 또는 ECS 검토

```

---

## 8.3 Repository 간 Version 차이

Frontend, Backend, AI Server가 각각 독립 배포되므로 Repository 간 일정 기간 Version 차이가 발생할 수 있다.

따라서 API와 데이터 구조는 Backward Compatibility를 유지한다.

---

## 8.4 자동 검증의 한계

Health Check와 Smoke Test는 기동 실패나 명확한 장애는 탐지하지만 모든 비즈니스 로직 오류나 성능 저하를 발견하지는 못한다.

서비스 성장으로 배포 실패 비용이 커지면 자동화 Test, Contract Test, E2E Test, Staging, Metric 기반 검증을 추가한다.
