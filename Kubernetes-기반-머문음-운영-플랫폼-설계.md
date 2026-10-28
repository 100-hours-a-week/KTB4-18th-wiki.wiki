# Kubernetes 기반 머문음 운영 플랫폼 설계

## 1. Kubernetes 도입 목적

**현재 부하를 처리하기 위한 필수 전환보다, 실제 서비스에서 배포/확장/장애 대응을 운영하는 경험을 목표로 Kubernetes를 선택.**

기존 환경에는 EC2·Docker Compose와 ECS 기반 실행 구성이 있다. 

머문음은 채팅의 장기 연결과 AI의 외부 API 호출을 함께 다룬다. 

평균 CPU 사용률이 낮더라도 배포 시 연결 종료나 처리 중 요청의 유실은 사용자 경험에 직접 영향을 준다. 

따라서 최대 처리량보다 **배포 연속성, 상태 정합성, 장애 이후 복구 가능성**을 우선했다.

| 후보 | 장점 | 판단 |
| --- | --- | --- |
| 기존 EC2·ECS 유지 | 기존 배포·확장 기능 활용, 전환 부담이 작음 | 현재 서비스 운영에는 유효한 대안 |
| Kubernetes 전환 | Pod 배치·확장·종료·복구 정책을 서비스에 적용 | 프로젝트의 운영 경험 목표에 맞춰 선택 |


<br>
<br>

## 2. 배포 중 채팅 연속성

**현재 계획된 배포에서는 사용자가 직접 재접속하지 않고, 메시지가 1~2초 안에 나타나는 수준을 목표로 한다.(어느 정도의 지연은 허용)** 

WebSocket은 연결 수명이 길어 자연 종료만 기다리면 배포 완료 시점을 통제하기 어렵다. 

짧은 지연과 자동 재접속을 허용한다는 서비스 조건에 따라 **Connection Draining과 자동 재연결**을 선택했다. 

연결 자체의 영구 유지보다 대화 상태와 메시지의 연속성을 보존한다.

| 결정 대상 | 비교한 방향 | 선택과 이유 |
| --- | --- | --- |
| 메시지 재전송 | 재전송 제한 / 동일 ID로 재전송 | 메시지 ID를 Idempotency Key로 사용하고, 공유 DB의 Unique Constraint로 중복 저장 방지 |
| 저장 이후 전달 | 즉시 전송만 수행 / 전달할 작업도 영속화 | 메시지와 전달 작업을 같은 트랜잭션으로 저장하는 Transactional Outbox로, 저장 직후 서버가 종료돼도 재처리 가능하게 구성 |
| 연결 전환 | 자연 종료까지 대기 / 종료를 안내하고 자동 재접속 | 신규 연결 유입을 중단하고 기존 연결을 정리한 뒤 자동 재접속·누락 메시지 복구 |

전달은 At-least-once를 전제로 재시도하며, 수신 측도 메시지 ID로 Deduplication을 수행한다. **저장과 사용자 화면에서 유실·중복이 없는 상태**를 목표로 하고, 전송 계층의 Exactly-once를 보장한다고 표현하지 않는다.

새 서버에서의 참여자 확인과 이전 연결 정리가 새 연결에 영향을 주지 않는 조건은 필요하다. 구체적인 세션 소유권·정리 방식은 애플리케이션 상세 설계에 남긴다.


<br>
<br>

## 3. 클러스터와 노드 관리 방식

### 3.1 관리형 클러스터: EKS

| 후보 | 직접 관리할 범위 | 판단 |
| --- | --- | --- |
| kubeadm 등 직접 구축 | API 서버·etcd·인증서·업그레이드·복구 | 클러스터 자체 구축 경험에 적합 |
| EKS | 워크로드·권한·네트워크·운영 정책 중심 | AWS 환경을 활용하고 서비스 운영에 집중하기 위해 선택 |


항목 | EKS Auto Mode | kubeadm — EC2 직접 구축 | 머문음 적용 
-- | -- | -- | --
Control Plane 운영 | AWS가 API Server·etcd 등과 다중 AZ 가용성을 관리 | Control Plane·etcd·인증서·백업·복구를 직접 관리. HA에는 별도 제어 노드와 Quorum 설계 필요 | CP 장애가 기존 Pod를 즉시 종료시키지는 않지만 배포·스케줄링·복구를 제한한다. CP 운영은 AWS에 위임, 서비스 복구에 집중한다.
워커 노드 관리 | NodePool·NodeClass로 조건을 선언하고 노드 확보·교체·수리를 AWS에 위임 | OS·런타임·kubelet·노드 편입·패치·확장 도구를 직접 관리 | 기본 2대에서 배포·장애 시 추가 용량을 확보하는 경험이 중요하다. 노드 수가 많아서가 아니라 관리 범위를 줄이기 위해 Auto Mode를 선택한다.
버전 업그레이드 | CP 업그레이드 개시 후 노드 교체와 내장 구성요소 갱신을 관리. 앱·직접 설치한 Controller는 별도 | kubeadm·kubelet 업그레이드와 drain·재기동·검증 절차를 직접 운영·자동화 | Argo CD·ESO·Alloy와 API 호환성은 여전히 검증해야 한다. 관리형을 선택해도 업그레이드 계획이 없어지지는 않는다.
CNI·Pod IP·NetworkPolicy | 내장 네트워킹과 VPC IP 사용. NodeClass와 NetworkPolicy로 제어하며 대체 CNI는 지원하지 않음 | CNI를 선정·운영하고 Pod 주소·라우팅·정책 집행을 구성 | Core→AI, 앱→DB, 외부 AI API 통신을 구분한다. 기존 VPC를 재사용하되 Pod·노드 교체용 IP와 Egress 경로를 확보해야 한다.
Pod 스케줄링·확장 | 표준 affinity·taint/toleration·topology spread와 Auto Mode 노드 확장 | 같은 스케줄링 기능 사용 가능. 노드 확장 연동은 별도 구성 | 평시 분산·장애 시 Co-location과 N-1 Capacity는 어느 방식에서도 설계해야 한다. HPA 기준과 requests는 플랫폼이 대신 정하지 않는다.
Gateway·Load Balancer | Gateway API와 관리형 ALB를 연동. 별도 Gateway Controller 운영 부담 축소 | Gateway/Ingress 구현체와 AWS LB 연동·IAM을 직접 구성 | 채팅의 Connection Draining·재접속·타임아웃 검증이 핵심이다. ALB 사용만으로 배포 중 1~2초 목표가 보장되지는 않는다.
장애 대응 | CP 복구는 AWS 담당. 노드 수리에는 제한이 있으며 Pod 복구·용량·Runbook은 직접 설계 | CP·etcd·노드·앱 장애를 모두 대응 범위에 포함 | 작은 NodePool의 자동 수리 제한을 감안해 외부 알림과 운영자 복구를 둔다. RDS Single-AZ 등 외부 장애 지점은 EKS 도입으로 없어지지 않는다.



**Control Plane 운영을 AWS에 맡기는 EKS를 선택했다.** 

이미 AWS의 데이터·네트워크 자원에 의존하고 있고, etcd 복구나 인증서 수명 관리가 핵심 학습 목표는 아니다. 

다음주(11/8)까지 운영 범위를 제한하고, 서비스 배포와 장애 대응을 검증하는 데 시간을 사용한다.

### 3.2 노드 운영: Auto Mode

| 후보 | 장점 | 운영 부담 |
| --- | --- | --- |
| Managed Node Groups | 노드 그룹과 교체 정책을 세밀하게 통제 | 확장 도구와 네트워크·스토리지 구성요소의 관리 범위가 큼 |
| Auto Mode | 노드 확보·교체와 주요 인프라 구성요소를 관리형으로 운영 | 추가 관리 요금, 설정 제약과 자동 교체 동작을 수용해야 함 |

항목 | Managed Node Groups | EKS Auto Mode | 머문음 적용  |
| --- | --- | --- | --- |
| CNI·네트워크 | VPC CNI Add-on의 설정·업데이트 관리. 요구에 따라 대체 CNI 검토 가능 | 내장 네트워킹 사용. NodeClass로 서브넷·SG 등을 설정하며 대체 CNI 미지원 | 기존 VPC와 전용 서브넷을 활용하는 범위에서 충분하다. 커스텀 CNI 요구가 없으므로 유연성보다 운영 단순화를 우선한다. |
| Gateway·ALB | AWS Load Balancer Controller 등 구현체를 설치하고 IAM·버전·CRD 관리 | Gateway API와 관리형 ALB 연동 제공 | Gateway·HTTPRoute와 정책은 팀이 관리하되 Controller 자체 운영을 줄인다. 기능 지원 범위와 연결 종료 동작은 구축 시 검증한다. |
| 스토리지·AWS 인증 | EBS CSI·Pod Identity Agent 등을 Add-on으로 구성·관리 가능 | EBS 연동과 Pod Identity 기능 내장 | 초기에는 외부 RDS를 유지하므로 스토리지는 보조 근거다. ESO의 AWS 접근은 Pod Identity를 활용하되 IAM 최소 권한은 직접 설정한다. |
| 앱·운영 도구 | Argo CD·ESO·Alloy와 앱의 설치·버전·권한·상태를 팀이 관리 | 동일하게 팀이 관리 | Auto Mode가 GitOps·Secrets·관측 스택까지 운영해 주지는 않는다. 남는 운영 범위를 명확히 한다. |
| 노드 접근·관측 | AMI와 접근 설정에 따라 SSH·SSM·호스트 진단 도구 사용 가능 | 노드에 직접 SSH·SSM 접속 불가. API·이벤트·로그·진단 기능 중심으로 대응 | Alloy 수집과 외부 PLG 알림을 검증하고, 호스트에 접속해 수동 복구하는 절차에 의존하지 않는다. 기존 SSM 복구 경로는 외부 접속용 EC2에 적용된다. |
| 비용 | MNG 자체의 별도 관리 요금 없음. EC2·EBS·EKS 등 사용료 발생 | 공통 인프라 비용에 Auto Mode 관리 요금 추가 | 작은 2노드 구성에서는 추가 요금 대비 편익을 확인해야 한다. 컴퓨팅 절감액은 입증되지 않았으며, 운영 도구·패치 관리 부담 감소를 위해 비용을 수용한다.

**Auto Mode를 선택했다.** 노드 운영의 세부 구현보다 서비스 배치·확장·복구 정책 검증을 우선한다. 

자동 관리에 맡기는 범위가 늘어도 용량 산정과 장애 시 운영 책임은 남는다.

Managed Node Groups의 제어 범위도 장점이지만, 현재는 커스텀 노드 이미지나 특수 네트워킹보다 운영 구성요소를 줄이는 가치가 크다고 판단했다.
Auto Mode의 관리 비용과 교체 제약을 수용하고, **NodePool·Scheduling·Disruption 정책으로 서비스 가용성을 제어하는 경험**에 집중한다.


<br>
<br>

## 4. 기본·확장·교체 용량

**기본 용량은 두 AZ에 한 대씩 유지하고, 부하와 배포에 필요한 용량을 추가한다.**

채팅은 기존 연결이 한 서버에 남아 있어 신규 노드가 생겨도 부하가 즉시 균등해지지 않는다. 따라서 최소 실행 기반은 상시 확보하고, 배포 때에는 추가 용량 확보와 신규 Pod의 Readiness 확인을 마친 뒤 연결을 전환한다. 노드 프로비저닝 시간을 사용자의 재접속 대기 시간에 포함하지 않도록 설계한다.

| 후보 | 장점 | 선택 여부와 이유 |
| --- | --- | --- |
| 기본 1대 | 고정비 최소화 | 노드 장애 시 실행 기반이 사라져 제외 |
| 기본 2대 + 필요 시 확장 | 평시 비용과 노드 장애 대응의 균형 | 선택 |
| 기본 3대 이상 | 배포·장애 중 상시 여유가 큼 | 현재 부하와 예산에서 우선 도입할 근거 부족 |

| 용량 구분 | 초기 설계 |
| --- | --- |
| 기본 Desired Capacity | 총 2대: 2a·2c에 On-Demand 각 1대, 노드당 4 vCPU / 16 GiB급 |
| 유지 방식 | AZ별 Static NodePool의 `replicas: 1`로 목표 대수 선언 |
| Scale-out Capacity | 동일 크기급으로 추가 0~2대 계획 |
| Replacement Headroom | 기본 노드 교체 시 기존·신규 노드가 겹칠 공간 확보 |
| 임시 복구 | 정상 기본 용량 복원이 지연되면 운영 판단으로 임시 노드 추가 |

**N-1 Capacity**를 기준으로, Core·AI의 최소 운영 Pod와 시스템·DaemonSet의 requests 합계가 남은 한 노드의 Allocatable 안에 들어가도록 설계한다. 4 vCPU / 16 GiB 전부를 앱에 배정하지 않는다. 스케줄링 가능 여부와 실제 처리 성능은 별개이므로, 한 노드에서 지연·오류·메모리 사용량을 검증한다.

기본 용량에는 Spot 중단이라는 추가 변수를 넣지 않기 위해 On-Demand를 사용한다. Desired Capacity는 운영상 목표 대수이며, Auto Mode에는 ASG의 `DesiredCapacity`가 아닌 Static NodePool의 `replicas`로 표현한다.

Static NodePool은 Pod 수요와 별개로 지정한 노드 수를 유지하는 용도로 사용한다. 동적 확장 상한과 교체·임시 용량은 구분해서 관리한다. [AWS Static Capacity NodePool](https://docs.aws.amazon.com/eks/latest/userguide/auto-static-capacity.html)



<br>
<br>
## 5. Pod 배치 정책

**평상시에는 Core·AI를 분산하고, 장애 시에는 남은 노드에 함께 배치할 수 있게 한다.** 다중 실행 검증 후 Core·AI 각각 2개 Pod를 기본 목표로 둔다.

| 후보 | 정상 상태 | 노드 장애 시 | 판단 |
| --- | --- | --- | --- |
| Hard Anti-affinity | 같은 서비스 Pod의 동거 금지 | 남은 노드에 배치하지 못하고 Pending 가능 | 제외 |
| 분산 조건 없음 | 한 노드에 집중될 수 있음 | 남은 노드 활용 가능 | 평상시 가용성에 불리 |
| Soft Topology Spread | 노드·AZ 분산을 우선 | 필요하면 같은 노드에 배치 | 선택 |

Core·AI별로 hostname과 zone 기준의 topology spread를 두고, `maxSkew: 1`, `whenUnsatisfiable: ScheduleAnyway`를 초기 정책으로 사용한다. 장애 노드는 분산 계산에서 적절히 제외하도록 taint 처리도 함께 확인한다.

두 노드에서 강한 분산 제약은 Fault Isolation에는 유리하지만, 한 노드 장애 시 복구 Pod를 Pending으로 남길 수 있다. **정상 시 분산과 장애 시 Co-location을 함께 허용**하는 것을 우선했다. Core·AI 간 자원 경쟁은 requests/limits와 부하 시험으로 통제한다.

선호 정책은 항상 한 대씩 배치된다는 보장은 아니다. 배포 후 분포를 확인하고, 노드 복원 후에는 통제된 재배포로 분산을 회복한다.


<br>
<br>
## 6. 장애 판정과 기본 노드 복원

### 6.1 Pod 퇴거 대기: 60초

| 후보 | 장점 | 단점 |
| --- | --- | --- |
| 기본 300초 유지 | 일시적인 통신 장애에 보수적으로 대응 | 장애 노드의 Pod 복구 시작이 늦음 |
| 60초 | 일시 장애를 일부 기다리면서 복구 시작을 앞당김 | 일시 장애에서도 재배치가 발생할 수 있음 |
| 즉시 또는 매우 짧게 | 빠른 재배치 시도 | 불필요한 종료·재접속 위험 증가 |

**Core·AI의 `not-ready`·`unreachable` NoExecute toleration을 60초로 선택했다.** 이는 해당 taint를 허용하는 시간이며, 장애 발생부터 복구 완료까지 60초를 보장하는 설정은 아니다. 감지·스케줄링·이미지 다운로드·기동 시간이 별도로 필요하다.

채팅 서비스에서 300초의 퇴거 대기는 복구를 늦출 수 있지만, 일시적인 네트워크 단절마다 재배치하면 재접속과 중복 실행 위험이 커진다. 60초는 이 사이의 초기 절충값이다. 단절 중 기존 프로세스가 살아 있을 가능성도 있어 메시지 멱등성과 세션 소유권 검증을 전제로 한다.

### 6.2 자동 수리 제한 시 운영 대응

| 후보 | 판단 |
| --- | --- |
| Auto Mode 수리만 대기 | 작은 NodePool에서는 수리 제한에 걸릴 수 있어 단독 사용하지 않음 |
| 자동 감지·알림 + 운영자 복구 | 원인을 확인하고 제한된 범위에서 복원할 수 있어 선택 |
| 자체 자동 노드 삭제·교체 | 공통 장애에서 반복 교체할 위험이 있어 초기에는 제외 |

Auto Mode는 NodePool의 비정상 노드 비율이 20%를 넘으면 자동 수리가 제한된다. 한 노드로 구성된 기본 풀은 그 노드가 비정상이면 이 조건에 해당한다. Ready 이상에 대한 기본 수리 대기와 Pod의 60초 퇴거 대기는 다른 기능이며, Auto Mode의 자동 수리 설정은 직접 변경할 수 없다. [AWS 노드 자동 수리](https://docs.aws.amazon.com/eks/latest/userguide/node-repair.html)

자동 수리 제한을 피하기 위해 노드를 늘리면 서비스 수요와 무관한 고정비가 발생한다. 현재 규모에서는 **Pod Failover와 Desired Capacity 복원을 분리**하고, 자동 수리의 빈틈을 Runbook으로 보완한다.

운영 절차는 다음과 같이 정했다.

1. 기본 Ready 노드 부족이 1분 지속되면 알리고, 서비스 Ready Pod가 0개이면 즉시 대응한다. 5분 이상 지속되면 대응을 격상한다.
2. 배포를 멈추고 개별 노드 문제인지 네트워크·IAM·이미지 등의 공통 문제인지 확인한다.
3. 남은 노드에서 서비스를 먼저 유지하고, 용량이 부족하면 임시 복구 용량을 확보한다.
4. 개별 노드 문제는 검증된 NodeClaim 교체 절차로 처리한다. 공통 원인이 해결되지 않은 상태에서 교체를 반복하지 않는다.
5. 두 AZ의 기본 용량과 Pod 분산을 복원한 뒤 임시 용량을 정리한다.

<br>
<br>
## 7. 모니터링 구성

**기존 외부 모니터링 EC2에 Prometheus·Loki·Grafana·Alertmanager를 두고, EKS 내부 수집은 Alloy로 구성한다.**

| 후보 | 장점 | 판단 |
| --- | --- | --- |
| EKS 내부에 저장·조회까지 배치 | 클러스터 리소스로 함께 관리 | EKS 장애와 관측 시스템 장애가 겹칠 수 있음 |
| 기존 외부 EC2 재사용 | 기존 자산 활용, EKS 외부에 관측 데이터 보관 | 선택 |
| 관리형 관측 서비스 | 저장소 운영 부담 감소 | 추가 비용과 전환 범위 때문에 우선 제외 |

노드 상태·Pod 가용성·Pending·재시작·NodeClaim 상태와 애플리케이션 지연·오류를 관측한다. Alloy의 수집만으로 부족한 Kubernetes 상태 지표는 kube-state-metrics 등으로 보완한다.

CPU·메모리만으로는 채팅 전달 지연이나 AI 외부 API 실패를 판단하기 어렵다. 인프라 지표와 서비스 지표를 함께 보고, 노드 장애로 수집이 끊겼을 때도 직전 로그·메트릭을 외부 저장소에서 확인하는 데 중점을 뒀다.

모니터링 EC2는 2a의 단일 서버이므로 관측 시스템 자체의 고가용성을 확보한 것은 아니다. 수집 중단을 정상으로 해석하지 않도록 하고, 별도 경로의 생존 확인 수단을 둔다. 보존 기간과 저장 용량은 이후 결정한다.

<br>
<br>
## 8. VPC와 서브넷

### 8.1 기존 VPC 재사용

| 후보 | 장점 | 판단 |
| --- | --- | --- |
| 기존 VPC + EKS 전용 자원 | 기존 DB·인증·모니터링과 사설 통신, 연결 구성 감소 | 선택 |
| EKS 전용 VPC | 네트워크 소유·변경 범위를 강하게 분리 | 기존 자원과 연결할 경로·보안·운영 부담 증가 |

**기존 VPC를 재사용하고 EKS용 서브넷·라우팅 테이블·보안 그룹을 분리한다.** 기존 VPC·인터넷 게이트웨이·서비스 자원은 EKS 삭제 범위에 포함하지 않는다.

전환 기간에는 기존 서비스와 EKS가 공존하며 같은 DB·인증·모니터링 자원에 접근해야 한다. 별도 VPC의 격리 이점보다 연결 경로와 장애 분석 지점을 줄이는 것이 유리하다고 판단했다. 전용 자원과 IaC 수명주기로 변경의 Blast Radius를 제한하되, 동일 VPC 안의 완전한 장애 격리를 의미하지는 않는다.

실제 VPC는 `vpc-05b2e8ab3b23c4dad`, CIDR은 `172.31.0.0/16`이다. 기존 7개 서브넷과 겹치지 않는 주소 공간을 확인했다. [조회 기록](network-inventory.json)

### 8.2 두 AZ의 서브넷 구성

기존 앱 네트워크와 맞춰 `ap-northeast-2a`와 `ap-northeast-2c`를 사용한다.

| 역할 | 2a | 2c | 서브넷당 사용 가능 IP |
| --- | --- | --- | ---: |
| 노드·Pod 프라이빗 | `172.31.96.0/23` | `172.31.100.0/23` | 507 |
| 클러스터 연결 ENI 프라이빗 | `172.31.104.0/27` | `172.31.104.32/27` | 27 |
| 퍼블릭 주소 계획 | `172.31.105.0/26` | `172.31.105.64/26` | 59 |

퍼블릭 주소 범위는 계획에 포함한다. Gateway API·ALB는 선택했으며, 실제 ALB 수·공개 범위·Subnet 배치와 NAT 구성은 상세 설계에서 확정한다. 클러스터 연결 서브넷은 AWS 관리 제어부와 VPC 사이의 ENI용이며, 제어부 서버를 직접 배치하는 공간이 아니다.

| 노드·Pod 서브넷 후보 | 판단 |
| --- | --- |
| `/25` · 123 IP | 교체·복구 중첩을 포함한 주소 예산에 부족 |
| `/24` · 251 IP | 초기에는 가능하지만 추가 프리픽스 확보 여유가 작음 |
| `/23` · 507 IP | 주소 여유와 장애 대응을 고려해 선택 |
| `/22` · 1,019 IP | 현재 확장 계획에서 필요한 근거 부족 |

한 AZ에 기본 1대·동적 2대·기본 교체 1대·임시 복구 1대가 겹치는 **5대**를 주소 산정 기준으로 사용했다. Auto Mode의 프리픽스 선할당을 고려한 시험 예산은 AZ당 200~280 IP이며, 실제 할당량은 구축 후 확인한다. 5대는 도구가 강제하는 절대 상한이 아니다.

Subnet Sizing은 평시 Pod 수보다 Scale-out·Replacement·Failover가 겹치는 시점을 기준으로 했다. 미할당 VPC 주소 공간이 충분하고 서브넷 CIDR은 생성 후 확장할 수 없으므로, `/24`의 주소 절약보다 `/23`의 IP Headroom을 우선했다.

클러스터 연결 ENI는 `/27`로 분리해 Pod 증가와 주소를 경쟁하지 않게 했다. 퍼블릭 `/26`은 ALB 등의 주소 여유를 고려했다. 현재 VPC의 기본 라우팅은 인터넷 게이트웨이로 향하므로, 프라이빗 서브넷에는 전용 라우팅 테이블을 명시적으로 연결한다. [상세 산정과 대안](subnet-proposal.md)

<br>
<br>

## 9. 운영자 접속 경로

**EKS API는 Private-only로 운영하고, Tailscale을 기본 접속 경로, SSM을 복구 경로로 사용한다.** 사용자 서비스의 공개 접속 경로와 클러스터 관리 API를 구분한다.

| 후보 | 장점 | 판단 |
| --- | --- | --- |
| Public + Private API, 허용 IP 제한 | 로컬 접속이 단순함 | 유효한 대안이나 IP 변경·공개 접근 범위 관리 필요 |
| AWS Client VPN 등 | 내부 네트워크 전반에 접근하기 편리 | 현재 프로젝트에는 비용·구성 부담이 있음 |
| SSM 중심 | 공개 SSH 없이 관리 명령 실행 | 기본 경로 후보였으나 여러 내부 UI를 반복 사용할 때 불편 |
| Tailscale 중심 | 승인 기기에서 로컬 kubectl·브라우저 사용 | 선택. SSM을 보조 경로로 유지 |
| CloudShell VPC | 별도 관리 서버 없이 내부 셸 사용 | Router 자체 장애 시 보조 수단 후보 |

```text
승인된 노트북 → Tailscale → VPC의 Subnet Router → EKS Private API·내부 관리 UI
운영자       → SSM      → Router 복구 또는 별도 터널 접근
```

Argo CD·Grafana 등 여러 내부 도구를 사용할 계획이므로, 서비스마다 터널을 구성하는 것보다 VPN 연결을 재사용하는 편이 적합하다. Subnet Router는 EKS 외부에 두어 클러스터 장애와 관리 접속 장애가 겹치는 것을 줄인다. [Tailscale AWS 권장 구조](https://tailscale.com/docs/reference/reference-architectures/aws)

**Device Approval과 Grants를 함께 적용한다.** 기기 가입 승인과 자원 접근 허용은 별개이며, 필요한 목적지·포트만 허용한다. 사용자 그룹만 허용하면 같은 사용자의 다른 기기도 포함될 수 있어 특정 기기 조건을 함께 검토한다. EKS와 관리 UI의 자체 인증도 유지한다. [기기 승인](https://tailscale.com/docs/features/access-control/device-management/device-approval) · [Grants](https://tailscale.com/docs/reference/syntax/grants)

Router 한 대로 시작하는 것은 초기 후보이며, 정확한 대수·AZ·사양·요금제는 미정이다. SSM도 같은 EC2를 사용하면 EC2 자체 장애는 우회하지 못하므로 재생성·CloudShell VPC 등의 경로를 검증한다. Router·SSM의 외부 통신 의존성도 NAT 설계에 포함한다.

## 10. Gateway API와 관리형 ALB

**Gateway API와 EKS Auto Mode 관리형 ALB를 선택했다.**

| 기준 | Ingress | Gateway API |
| --- | --- | --- |
| 기본 라우팅 | Host·Path 중심 | Host·Path·헤더 매칭·트래픽 분할 등을 표준 API로 표현 |
| 책임 분리 | 공통 설정·앱 설정의 경계를 별도로 구성 | GatewayClass·Gateway·Route로 역할 구분 |
| 초기 복잡도 | 상대적으로 낮음 | 리소스 관계와 Route 연결 정책 학습 필요 |
| AWS 설정 | Annotation·IngressClassParams 활용 | 표준 API와 AWS 확장 리소스 활용 |
| Auto Mode | 관리형 ALB 지원 | 현재 공식 가이드상 관리형 ALB 지원 |

현재 기능은 Ingress로도 충족할 수 있다. Gateway API는 **플랫폼의 진입점 설정과 애플리케이션의 Route 변경을 분리**하고, Argo CD·RBAC의 관리 경계와 맞추기 위해 선택했다. Ingress API의 기능 동결은 제거 예정이라는 의미가 아니다. [Ingress 상태](https://kubernetes.io/docs/concepts/services-networking/ingress/)

| 관리 대상 | 책임과 초기 범위 |
| --- | --- |
| GatewayClass | 플랫폼이 Auto Mode ALB 구현 선택 |
| Gateway | 플랫폼이 Listener·진입점·Route 연결 범위 관리 |
| HTTPRoute | 서비스별 Host·Path·Backend 선언, Git 변경으로 반영 |
| AWS 확장 설정 | Subnet·SG·Health Check·Deregistration Delay 등 관리 |

별도 Gateway Controller나 프록시 Pod를 추가하지 않는 Auto Mode 관리형 구성을 사용하고, Gateway API CRD도 AWS 관리 방향으로 둔다. 초기에는 HTTPS와 기본 라우팅에 집중하며, Canary 등은 필요할 때 추가한다. 실제 ALB 수와 관리 UI의 내부 노출 방식은 미정이다. [Auto Mode Gateway API](https://docs.aws.amazon.com/eks/latest/userguide/auto-configure-gateway-api.html)

> **지원 범위 검증:** 과거 Auto Mode 릴리스 노트에는 Gateway API 미지원 기록이 있다. 이번 결정은 현재 전용 구성 가이드를 기준으로 하며, 구축 환경의 활성화·필수 필드 지원을 확인한다. 검증에 문제가 있으면 Ingress를 대안으로 재검토한다.

WebSocket·SSE의 연속성은 API 선택만으로 확보되지 않는다. Readiness·Target 등록과 해제·Idle Timeout·Heartbeat·Draining을 함께 검증한다. 기존 연결이 새 Pod로 자동 이동하는 것은 아니며, 앞서 정한 재접속·메시지 복구 절차를 사용한다.
