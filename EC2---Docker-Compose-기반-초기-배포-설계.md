
## **1. 서비스 상황과 설계 원칙**

### **1.1 서비스 상황**

1. 6명의 초기 멤버로 구성된 팀이 총 300만 원의 자금으로 위치 기반 음악 기록 서비스 **머문음**을 제공한다.
2. 사용자는 특정 장소에서 들은 음악을 기록하고, 앨범 커버로 지도를 채워 나간다.
3. V1의 목표는 빠르게 출시하고 피드백을 반영하여 첫 기록 완료율과 재방문율을 높이는 것이다.
4. 장소 이동과 위치 권한이 필요한 서비스이므로 진입장벽과 초기 이탈 가능성이 있다.
5. 반대로 진입장벽을 넘고 유입된 초기 사용자는 일반 대중보다 사용 빈도가 높은 핵심 사용자일 수 있다.

### **1.2 설계 우선순위**

1. 사용자 기록의 보존
2. 출시 및 개선 속도
3. 월 고정비
4. 운영 난이도

먼저 V1의 전체 아키텍처를 개괄한 뒤, 사용자 규모와 트래픽을 산정하고 CSP, 인스턴스, 실행 환경, 네트워크, DB 및 배포 방식을 차례로 구체화한다.

---

## **2. V1 아키텍처 개요**

<img width="700" alt="스크린샷 2026-09-03 21 13 40" src="https://github.com/user-attachments/assets/bdaed4e4-2d71-40c1-8b58-12529fa96806" />


<br>
머문음 V1의 전체 배치 구조는 다음과 같다. 이후 절에서 사용자 규모, 트래픽, 비용, 데이터 보존 및 운영 난이도를 기준으로 각 선택의 근거와 세부 구성을 설명한다.

### **2.1 실행 자원 배치**

머문음 V1은 Nginx, Frontend 정적 빌드 파일, Spring Backend와 AI Server를 하나의 App EC2에서 실행한다. 사용자 기록을 저장하는 MySQL은 **RDS for MySQL Single-AZ**로 분리한다.

평균 요청량은 약 0.22 RPS이고 피크 상한도 1분간 60 RPS 수준이다. 현재 예상 부하만으로 Frontend, Backend와 AI Server를 각각 별도 EC2로 분리하면 사용자 부하가 확인되기 전에 월 고정비와 운영 대상이 먼저 증가한다.

반면 데이터베이스는 사용자 기록 보존과 복구가 서비스 핵심 가치에 직접 영향을 주므로 관리형 RDS로 분리한다.

### **2.2 구성요소별 역할**

| 구성요소 역할 배치     |                                               |                  |
| -------------- | --------------------------------------------- | ---------------- |
| Nginx          | HTTPS 진입점, 정적 파일 제공, **`/api`** Reverse Proxy | App EC2          |
| Frontend       | 정적 빌드 파일                                      | App EC2 파일시스템    |
| Spring Backend | 인증, 음악 기록, 지도 조회, 외부 API 및 AI 호출              | Docker Container |
| AI Server      | 상황/감정 기반 음악 추천 처리                             | Docker Container |
| RDS for MySQL  | 사용자, 위치, 음악 기록, 추천 결과 저장                      | Private Network  |
| 외부 음악 API      | 음악 검색 및 음악 메타데이터 제공                           | 외부 서비스           |

### **2.3 외부 진입점과 통신 경로**

외부 사용자는 Nginx에만 접근한다. Nginx는 요청 경로에 따라 Frontend 정적 파일을 제공하거나 Spring Backend로 요청을 전달한다.

```
GET /
→ Nginx
→ Frontend 정적 파일

GET /assets/*
→ Nginx
→ JavaScript/CSS/이미지 파일

/api/*
→ Nginx
→ Spring Backend

```

내부 통신 경로는 다음과 같다.

```
Spring Backend
├─ RDS for MySQL: 기록 조회/저장
├─ AI Server: 추천 요청
└─ 외부 음악 API: 음악 검색

```

AI Server와 RDS는 인터넷에 직접 공개하지 않는다. AI Server는 Docker Network를 이용해 Spring Backend에서만 접근하게 하고, RDS는 App EC2의 Security Group에서만 접근할 수 있게 한다.

---

## **3. 사용자 규모 및 트래픽 추정**

### **3.1 TAM — 스포티파이 기준**

| 단계 비율 남는 수              |     |        |
| ----------------------- | --- | ------ |
| 스포티파이 추정 사용자            | -   | 389만 명 |
| 10~20대               | 50% | 195만 명 |
| 그중 SNS에 기록을 활발히 남기는 비율  | 60% | 117만 명 |
| 그중 새 앱을 월 1회 이상 설치하는 비율 | 60% | 70만 명  |

<img width="434" height="274" alt="스포티파이 사용자 근거 자료 2" src="https://github.com/user-attachments/assets/aefb2eb1-d880-4082-97eb-49145339277c" />

<img width="450" height="387" alt="스포티파이 사용자 근거 자료 1" src="https://github.com/user-attachments/assets/8a5acaf0-90f5-4b48-8439-8fb2fbb222c3" />

### **3.2 MAU — 유사 신규 앱 기준**

출시 29일 차 신생 앱인 발자취의 실적을 참고한다. 출시 초기이므로 월간 이탈은 없다고 가정한다.

```
추정 다운로드 수 = 리뷰 수 78개 ÷ 리뷰 작성률
리뷰 작성률 1~3% → 다운로드 수 2,600~7,800회

```

여기에 MAU 전환율 40~80%를 적용한다.

| 다운로드 수 / MAU 전환율 40% 60% 80%     |        |        |        |
| -------------------------------- | ------ | ------ | ------ |
| 2,600회(리뷰 작성률 3%)                | 1,040명 | 1,560명 | 2,080명 |
| 7,800회(리뷰 작성률 1%)                | 3,120명 | 4,680명 | 6,240명 |

따라서 V1의 목표 MAU를 약 **6,000명**으로 산정한다.

```
평균 RPS = 일일 HTTP 요청 수 ÷ 86,400초
피크 RPS = 특정 시간에 발생한 HTTP 요청 수 ÷ 집중 시간(초)

```

전체 RPS는 EC2와 Nginx가 처리해야 하는 요청량을 판단하는 기준이다. 다만 같은 RPS라도 Read, Write, AI/외부 API 요청은 서버와 DB에 주는 부하가 다르므로 유형별로 구분한다.

### **3.3 1인당 요청 수**

사용자 행동 한 번이 여러 HTTP 요청을 발생시킬 수 있으므로 화면설계서와 API 명세를 기준으로 산정한다. 일반 사용자는 하루 1회, 핵심 사용자는 하루 3회 서비스를 이용한다고 가정한다.

```
일반 사용자 1회 이용
= Read 11건 + Write 2건 + AI/외부 API 2건
= 총 15건

핵심 사용자 1회 이용
= Read 19건 + Write 3건 + AI/외부 API 3건
= 총 25건

```

| 사용자 유형 DAU 내 비율 인원 일 이용 횟수 1인당 일 요청 일 요청 수       |          |          |    |     |             |
| ------------------------------------------------ | -------- | -------- | -- | --- | ----------- |
| 일반 사용자                                           | 90%      | 810명     | 1회 | 15건 | 12,150건     |
| 핵심 사용자                                           | 10%      | 90명      | 3회 | 75건 | 6,750건      |
| **전체**                                           | **100%** | **900명** | -  | -   | **18,900건** |

앨범 커버를 CDN이나 음악 제공사가 직접 제공하는 경우에는 백엔드 서버를 거치지 않으므로 백엔드 RPS에서 제외한다.

### **3.4 평균 RPS**

```
전체 평균 RPS
= 18,900건 ÷ 86,400초
≈ 0.219 RPS

```

따라서 하루 전체를 기준으로 한 평균 요청량은 약 **0.22 RPS**다.

### **3.5 요청 유형별 평균 RPS**

```
Read 일 요청 수
= (일반 사용자 810명 × 11건)
+ (핵심 사용자 90명 × 3회 × 19건)
= 14,040건

Write 일 요청 수
= (일반 사용자 810명 × 2건)
+ (핵심 사용자 90명 × 3회 × 3건)
= 2,430건

AI/외부 API 일 요청 수
= (일반 사용자 810명 × 2건)
+ (핵심 사용자 90명 × 3회 × 3건)
= 2,430건

```

| 요청 유형 일 요청 수 비율 평균 RPS 주요 고려사항      |             |          |           |                          |
| ----------------------------------- | ----------- | -------- | --------- | ------------------------ |
| Read                                | 14,040건     | 74.3%    | 0.163     | 조회 쿼리, 인덱스, 페이지네이션, 캐시   |
| Write                               | 2,430건      | 12.9%    | 0.028     | 트랜잭션, 락, DB 커넥션, 데이터 정합성 |
| AI/외부 API                           | 2,430건      | 12.9%    | 0.028     | 응답시간, 타임아웃, 비용, 호출 제한    |
| **전체**                              | **18,900건** | **100%** | **0.219** | EC2와 Nginx의 전체 요청 수용량    |

음악 검색과 AI 추천은 외부 서비스의 응답시간과 호출 제한에 영향을 받으므로 일반 Read/Write와 분리한다.

### **3.6 피크 RPS**

머문음은 평소 사용 빈도는 높지 않지만, 알림을 발송하면 짧은 시간에 사용자가 집중될 수 있다. 알림 대상 900명 중 20%가 발송 후 1분 안에 앱에 진입하고, 사용자당 백엔드 요청 20건을 발생시키는 상황을 피크 상한으로 산정한다.

```
알림 진입 사용자
= 900명 × 20%
= 180명

전체 요청 수
= 180명 × 20건
= 3,600건

1분 구간 평균 RPS
= 3,600건 ÷ 60초
= 60 RPS

```

따라서 알림 발송 후 1분 구간의 평균 요청량은 **60 RPS**다. 이는 60초 동안 요청이 균일하게 발생한다고 가정한 구간 평균이며, 특정 1초의 최대 요청량을 의미하지는 않는다.

### **3.7 요청 유형별 피크 RPS**

```
사용자당 피크 요청 20건
= Read 15건
+ Write 3건
+ AI/외부 API 2건

```

| 요청 유형 사용자당 요청 수 비율 피크 RPS     |         |          |            |
| ----------------------------- | ------- | -------- | ---------- |
| Read                          | 15건     | 75%      | 45 RPS     |
| Write                         | 3건      | 15%      | 9 RPS      |
| AI/외부 API                     | 2건      | 10%      | 6 RPS      |
| **전체**                        | **20건** | **100%** | **60 RPS** |

알림 목적에 따라 실제 요청 구성은 달라질 수 있다.

- 기록 회상 알림은 지도와 목록 조회로 인해 Read 비중이 증가한다.
- 기록 유도 알림은 음악 검색과 기록 저장으로 인해 Write와 외부 API 비중이 증가한다.

### **3.8 V1 설계 기준**

- 전체 평균: **0.22 RPS**
- Read 평균: **0.163 RPS**
- Write 평균: **0.028 RPS**
- AI/외부 API 평균: **0.028 RPS**
- 1분 구간 전체 피크: **60 RPS**
- 피크 Read: **45 RPS**
- 피크 Write: **9 RPS**
- 피크 AI/외부 API: **6 RPS**

### **3.9 피크 완화 및 푸시 알림 전략**

V1에서는 09시, 18시, 02시의 일괄 알림을 사용하지 않는다. 위치 기반 기록이라는 서비스 맥락과 맞지 않고, 잦은 알림은 피로와 이탈을 유발할 수 있기 때문이다.

초기에는 다음 상황을 중심으로 알림을 발송한다.

- 주말 오후 또는 저녁의 기록 유도 알림
- 여행/공연/축제 등 이동 맥락과 연결된 캠페인
- 첫 기록 후 일정 기간 추가 기록이 없는 사용자의 재방문 알림
- 여행/음악 콘텐츠 제작자와 협업한 초기 기록 사례 확보
- 기본 빈도는 알림 피로와 이탈을 줄이기 위해 1~2주에 1회로 제한

대량 알림은 한 시각에 모두 발송하지 않고 배치 단위로 분산해 사용자 경험과 서버 부하를 함께 관리한다. 3.6절의 60 RPS는 분산 발송을 적용하기 전의 보수적인 피크 상한이다.

---

## **4. CSP 선정**

### **4.1 V1 요구사항**

V1에서는 Frontend, Backend, AI Server를 실행하기 위한 일반적인 Compute 자원을 주로 필요로 한다. 특정 CSP에서만 제공하는 기술을 필수적으로 사용하지 않기 때문에 AWS, Azure, GCP 모두 V1 요구사항을 기술적으로 충족할 수 있다고 판단하였다.

비용 비교는 한국 리전의 **2 vCPU / 4GiB급 Linux VM을 월 730시간 동안 상시 운영**한다고 가정하였다. Storage, Network, Database 비용은 제외하고 순수 Compute 비용만 비교하였다.

| CSP 서버 성능 시간당 비용 월 730시간 기준 스타트업 크레딧       |                                |               |          |          |          |
| ------------------------------------------ | ------------------------------ | ------------- | -------- | -------- | -------- |
| AWS                                        | EC2 **`t3.medium`**            | 2 vCPU / 4GiB | 약 $0.052 | 약 $37.96 | 약 $1,000 |
| Azure                                      | VM **`Standard_B2s`**          | 2 vCPU / 4GiB | 약 $0.052 | 약 $37.96 | 약 $1,000 |
| GCP                                        | Compute Engine **`e2-medium`** | 2 vCPU / 4GiB | 약 $0.043 | 약 $31.39 | 약 $2,000 |

> 스타트업 크레딧은 각 CSP 프로그램의 자격을 충족할 때 제공되며, 세부 자격요건과 실제 지급 금액은 프로그램별로 다를 수 있다.

### **4.2 비용 비교**

순수 Compute 비용은 AWS와 Azure가 월 약 $37.96, GCP가 월 약 $31.39로 V1의 선택을 좌우할 만큼 큰 차이가 없다.

### **4.3 스타트업 크레딧**

초기 스타트업 크레딧은 CSP별로 약 $1,000~$2,000의 차이가 있다. 그러나 2 vCPU / 4GiB Compute 비용이 월 $30~40 수준이므로 모두 초기 운영에 충분하다고 판단하고 크레딧 차이를 주요 선정 기준으로 두지 않았다.

### **4.4 AWS 선택 이유**

세 CSP 모두 V1의 Compute 요구사항을 충족하며 월 Compute 비용에도 결정적인 차이가 없다. 따라서 초기 단계에서는 CSP 고유 기능보다 구축 속도와 학습비용을 우선한다.

클라우드 팀원이 이미 AWS 구축 경험을 보유하고 있어 별도의 학습 기간 없이 빠르게 V1 환경을 구성할 수 있으므로 AWS를 선택한다.

```
결정적인 기술 차이가 없음
→ 비용 차이가 크지 않음
→ 구축 속도와 학습비용 우선
→ AWS 선택

```

---

## **5. EC2 인스턴스 선정**

머문음 V1은 하나의 App EC2에서 Nginx, Frontend 정적 파일, Spring Backend Container 1개와 AI Server Container 1개를 운영한다. AI Server는 모델을 직접 실행하지 않고 외부 AI API를 호출하고 결과를 가공하므로 별도의 GPU나 고사양 연산 자원을 요구하지 않는다. MySQL은 RDS로 분리한다.

예상 트래픽만으로 필요한 인스턴스 크기를 정확히 결정하기는 어렵다. 특히 메모리 요구량은 RPS보다 Spring Backend의 JVM 설정과 배포 중 신/구 Backend Container의 동시 실행 여부에 더 큰 영향을 받는다.

따라서 `t3.medium`과 `t3.large`를 후보로 두고, 실제 Container의 CPU와 메모리 사용량을 측정하여 결정한다.

### **5.1 인스턴스 후보**

| 인스턴스 vCPU Memory 시간당 비용 월 730시간 기준      |       |          |              |              |
| --------------------------------------- | ----- | -------- | ------------ | ------------ |
| **`t3.medium`**                         | 2     | 4GiB     | 약 $0.052     | 약 $37.96     |
| **`t3.large`**                          | **2** | **8GiB** | **약 $0.104** | **약 $75.92** |
| **`t3.xlarge`**                         | 4     | 16GiB    | 약 $0.208     | 약 $151.84    |

> 월 비용은 EC2를 24시간 상시 운영한다고 가정하고 **`365일 × 24시간 ÷ 12개월 = 월평균 730시간`**을 기준으로 계산한 Compute 비용이다. EBS, 네트워크 트래픽 및 공인 IPv4 비용은 포함하지 않았다.

### **5.2 초기 사양**

초기 App EC2는 **`t3.large(2 vCPU / 8GiB)`**로 구성한다.

평상시에는 Backend와 AI Server를 각각 하나씩 실행하지만, Backend 배포 중에는 기존 Container를 유지한 상태에서 신규 Container를 먼저 실행하므로 Backend Container 두 개가 일시적으로 함께 실행된다.

`t3.large`는 반드시 필요한 최소 사양이 아니라, 초기 측정값이 없는 상황에서 배포 중 메모리 부족 가능성을 낮추기 위한 선택이다. RDS를 포함한 전체 예상 비용이 월 지원 예산 30만 원 이내이므로, 초기에는 비용 절감보다 안정적인 배포와 운영 여유를 우선한다.

### **5.3 조정 기준**

출시 전 실제 운영 Image를 사용하여 평상시와 배포 중의 자원 사용량을 확인한다.

- Spring Backend의 평상시 및 최대 메모리 사용량
- AI Server의 평상시 및 최대 메모리 사용량
- 신/구 Backend Container 동시 실행 시 전체 메모리 사용량
- 예상 피크 부하에서의 CPU, 메모리, 응답시간과 오류율
- OOM 및 CPU Credit 소진 여부

배포 중에도 충분한 여유가 확인되면 `t3.medium`으로 축소한다. 반대로 자원이 부족하면 `t3.large`를 유지하되, 먼저 JVM Heap과 Container 자원 제한이 적절한지 확인한다.

---

## **6. Docker Compose 기반 배포 구조 설계**

머문음 V1은 하나의 App EC2에서 Spring Backend와 AI Server를 Docker Compose로 실행한다. Nginx는 외부 요청을 받는 고정 진입점으로 사용하며, Frontend 정적 빌드 파일을 제공하고 Backend 요청을 활성 Container로 전달한다.

Docker Compose 설정은 개발 편의보다 **운영 환경의 재현성, Container 간 통신 제한, 자원 관리 및 신속한 롤백**을 기준으로 구성한다.

### **6.1 EC2 구성**

App EC2에는 다음 구성요소를 배치한다.

```
App EC2
├─ Nginx
├─ Frontend 정적 빌드 파일
├─ Docker Compose
│  ├─ Spring Backend Container
│  └─ AI Server Container
└─ 배포 및 운영 파일
   ├─ compose.yml
   ├─ Nginx Upstream 설정
   └─ 배포 스크립트

```

Nginx는 Host에서 실행하고, 변경이 잦으며 실행 환경 격리가 필요한 Backend와 AI Server는 Container로 실행한다.

EC2에는 애플리케이션 소스코드를 직접 배포하지 않는다. CI에서 생성한 Image와 Frontend 정적 빌드 결과물을 배포하며, 운영 서버에서 직접 빌드하지 않는다.

### **6.2 Docker Network**

Backend와 AI Server 간 내부 통신을 위해 전용 Bridge Network를 구성한다.

```
app-network
├─ backend
└─ ai-server

```

- Backend와 AI Server는 동일한 Docker Network에 연결한다.
- AI Server는 Host에 Port를 공개하지 않는다.
- Backend는 Docker DNS를 통해 Service Name으로 AI Server에 접근한다.
- Container IP는 재시작할 때 변경될 수 있으므로 직접 사용하지 않는다.

```
<http://ai-server:8000>

```

RDS는 Docker Network 외부에 존재하므로 Backend가 RDS Endpoint와 Port를 사용해 연결한다.

### **6.3 Container 간 통신**

| **출발지** **목적지** **주소** **용도**     |           |                                              |                  |
| --------------------------------- | --------- | -------------------------------------------- | ---------------- |
| Nginx                             | Backend   | **`127.0.0.1:8081`** 또는 **`127.0.0.1:8082`** | API 전달           |
| Backend                           | AI Server | **`http://ai-server:8000`**                  | 음악 추천 요청         |
| Backend                           | RDS       | **`<RDS_ENDPOINT>:3306`**                    | 데이터 조회/저장        |
| Backend                           | 외부 음악 API | HTTPS 443                                    | 음악 검색 및 메타데이터 조회 |

Backend에서 AI Server를 호출할 때는 연결 및 응답 Timeout을 설정한다. AI Server 장애가 Backend 전체 장애로 이어지지 않도록 호출 실패를 제한적으로 처리한다.

### **6.4 외부 진입 경로**

외부 사용자는 Nginx를 통해서만 서비스에 접근한다.

```
사용자
→ HTTPS 443
→ Nginx
├─ /             → Frontend 정적 파일
├─ /assets/*     → Frontend 정적 파일
├─ /api/*        → 활성 Backend Container
└─ /ws/*         → 활성 Backend Container

```

HTTP 80 요청은 HTTPS 443으로 Redirect한다. Backend, AI Server와 RDS는 인터넷에 직접 공개하지 않는다.

### **6.5 Port 구성**

| **구성요소** **Port** **공개 범위**    |      |                              |
| ------------------------------ | ---- | ---------------------------- |
| Nginx HTTP                     | 80   | 외부 공개, HTTPS Redirect        |
| Nginx HTTPS                    | 443  | 외부 공개                        |
| Backend                        | 8081 | EC2 Loopback에만 바인딩           |
| AI Server                      | 8000 | Docker Network 내부에서만 사용      |
| RDS MySQL                      | 3306 | App EC2 Security Group에서만 접근 |

Backend Port는 다음과 같이 Loopback 주소에만 Bind한다.

```
ports:
  -"127.0.0.1:8081:8080"

```

AI Server에는 `ports`*를 설정하지 않고 내부 통신을 위한* `expose`만 선언한다.

```
expose:
  -"8000"

```

### **6.6 Volume 정책**

애플리케이션 Container는 가능한 한 Stateless하게 운영한다.

| **대상** **저장 방식** **정책**    |                 |                          |
| -------------------------- | --------------- | ------------------------ |
| 사용자/음악 기록                  | RDS             | Container에 저장하지 않음       |
| 애플리케이션 로그                  | 표준 출력/표준 오류     | 로그 수집 대상으로 전달            |
| 사용자 업로드 파일                 | 외부 저장소          | Container 내부에 영구 저장하지 않음 |
| 임시 파일                      | Container 임시 영역 | 재시작 시 삭제 가능              |
| Nginx 설정                   | Host Bind Mount | 배포 스크립트가 관리              |
| Frontend 정적 파일             | Host Directory  | 버전별 Directory로 배포        |

Backend와 AI Server Container에는 영구 데이터 저장을 위한 Volume을 두지 않는다. Container를 삭제하고 다시 생성해도 서비스 데이터가 유실되지 않아야 한다.

Docker 로그가 디스크를 모두 사용하는 상황을 방지하기 위해 로그 Rotation을 설정한다.

```
logging:
  driver: json-file
  options:
    max-size:"10m"
    max-file:"5"

```

### **6.7 Secret 관리**

V1에서는 AWS Systems Manager Parameter Store의 **`SecureString`**으로 운영 Secret을 관리한다.

- EC2 IAM Role에 필요한 Parameter만 읽을 수 있는 권한을 부여한다.
- EC2와 CI/CD에 장기 AWS Access Key를 저장하지 않는다.
- 배포 시 필요한 Secret을 조회하여 Container 실행 환경에 주입한다.
- Secret 값은 Image, Git Repository와 CI/CD 로그에 출력하지 않는다.
- GitHub Actions는 가능하면 OIDC 기반 단기 자격 증명을 사용한다.
- Secret 변경 시 영향을 받는 Container를 재생성한다.

단, 일반 환경변수와 Secret이 모두 최종적으로 Container 환경변수로 전달될 수 있으므로 운영 서버의 Docker 관리 권한은 제한한다. Docker 접근 권한이 있는 사용자는 Container 환경정보를 조회할 수 있기 때문이다.

### **6.8 Container Restart 정책**

예기치 않은 프로세스 종료나 EC2 재부팅 이후 자동으로 서비스를 복구하도록 Restart 정책을 설정한다.

```
restart: unless-stopped

```

- Backend와 AI Server에 **`unless-stopped`**를 적용한다.
- 운영자가 명시적으로 중지한 Container는 자동으로 다시 실행하지 않는다.
- 잘못된 설정으로 무한 재시작하는 상황은 로그와 알림을 통해 감지한다.
- Restart 정책은 애플리케이션 오류 자체를 해결하지 않으므로 Health Check 및 모니터링과 함께 사용한다.

의존 서비스의 기동 순서는 **`depends_on`**만으로 보장하지 않는다. 각 애플리케이션이 연결 실패 시 제한된 횟수로 재시도하도록 구성하고 Health Check로 실제 준비 상태를 확인한다.

### **6.9 Image Registry**

머문음 V1은 빠른 출시와 배포 환경 구축을 우선한다.

현재 규모에서는 ECR, GHCR, Docker Hub 중 어떤 Registry를 선택하더라도 서비스 운영에 미치는 차이가 크지 않으며, Image 저장 비용과 성능 또한 주요 의사결정 요소가 아니다. 
따라서 Registry별 기능과 비용을 별도로 비교하지 않는다.

운영 환경으로 AWS를 사용하므로 별도의 서비스와 인증 체계를 추가하지 않고 Amazon ECR을 사용한다. 
Backend와 AI Server Image는 GitHub Actions에서 Build하고 ECR에 저장한 뒤, App EC2에서 Pull하여 실행한다.

```
GitHub Actions
→ Backend/AI Server Image Build
→ 테스트
→ ECR Push
→ EC2에서 Image Pull
→ 신규 Container 실행

```

- 운영 EC2에는 Image Build 도구나 Source Code를 저장하지 않는다.
- EC2 IAM Role에는 대상 ECR Repository의 Image Pull 권한만 부여한다.
- CI/CD Role에는 필요한 Repository의 Image Push 권한을 부여한다.
- Backend와 AI Server는 별도의 ECR Repository로 관리한다.
- 오래된 Image는 ECR Lifecycle Policy로 정리하되, 운영 중인 버전과 롤백 후보는 보존한다.

### **6.10 Image Tag 정책**

**`latest`** Tag만으로 운영 버전을 관리하지 않는다.

배포한 Commit을 식별할 수 있도록 Git Commit SHA 기반의 불변 Tag를 사용한다.

```
backend:<git-commit-sha>
ai-server:<git-commit-sha>

```

필요하면 사람이 현재 상태를 쉽게 확인할 수 있도록 보조 Tag를 함께 사용할 수 있다.

```
backend:a1b2c3d
backend:production

```

실제 배포와 롤백에는 변경될 수 있는 **`production`** Tag가 아니라 Commit SHA Tag를 사용한다.

```
현재 운영: backend:a1b2c3d
신규 배포: backend:e4f5g6h
문제 발생: backend:a1b2c3d로 롤백

```

Image Tag와 배포 일시, Commit, 배포 결과를 기록하여 현재 운영 중인 버전을 추적할 수 있게 한다.


### **6.11 Repository 관리**

Frontend, Backend와 AI Server는 각각 별도의 Git Repository로 관리한다.

각 Repository의 변경 사항은 해당 애플리케이션의 CI/CD만 실행하며, 변경되지 않은 다른 애플리케이션은 다시 Build하거나 배포하지 않는다.



### **6.12 Compose 파일 관리 원칙**

- Compose 파일은 Git에서 버전 관리한다.
- 운영 Image 버전은 배포 시 명시적으로 전달한다.
- 개발용 Compose 설정과 운영용 설정을 분리한다.
- Container별 CPU 및 메모리 제한을 설정한다.
- Backend와 AI Server에 개별 Health Check를 설정한다.
- 배포 전 **`docker compose config`**로 설정 유효성을 검사한다.
- 배포 후 실제 실행 Image와 Health 상태를 확인한다.
- 롤백에 필요한 직전 Image Tag를 보관한다.

```
설정 검증
→ Image Pull
→ 신규 Container 실행
→ Readiness Check
→ Nginx 전환
→ 안정성 확인
→ 이전 Container 종료

```

### **6.13 최종 docker-compose.yaml**

- **Compose 대상:** Spring Backend와 AI Server만 Docker Compose로 관리
    - Frontend는 정적 파일, DB는 RDS로 분리되어 있어 Container로 관리할 필요가 없음.
- **Docker Network:** Backend와 AI Server를 전용 Bridge Network로 연결
    - AI Server는 외부에 Port를 공개하지 않고 Backend에서만 접근하도록 구성.
- **Backend Port:** `127.0.0.1:8081/8082` 사용
    - 신/구 Backend를 동시에 실행한 뒤 Readiness 확인 후 Nginx 대상 전환을 위해 사용.
- **Health Check:** Backend와 AI Server에 개별 Health Check 적용
    - Container가 단순히 실행 중인지가 아니라 실제 요청 처리 가능 상태인지 확인.
- **Restart 정책:** `restart: unless-stopped`
    - 예기치 않은 종료나 EC2 재부팅 후 자동 복구를 위해 적용.
- **Volume:** Backend와 AI Server에는 Persistent Volume 미사용
    - 사용자 데이터는 RDS에 저장하므로 Container를 Stateless하게 유지.
- **Log Rotation:** `max-size`, `max-file` 설정
    - Docker 로그 누적으로 EC2 Disk가 가득 차는 문제를 방지.
- **Image Registry:** Amazon ECR 사용
    - AWS 운영 환경과 IAM 권한 체계를 통합해 Image Pull/Push를 관리.
- **Image Tag:** Commit SHA 기반 Tag 사용
    - 배포 버전을 Git Commit과 연결하고 문제 발생 시 이전 Image로 롤백 가능하게 구성.
- **Secret:** Parameter Store `SecureString` 사용
    - DB 비밀번호, API Key 등을 Compose 파일이나 Git에 직접 저장하지 않도록 구성.

```yaml
name: meomuneum-v1

# 배포 구조
# - AI Server는 Docker 내부 네트워크에서만 접근한다.
# - Backend는 Blue(8081)와 Green(8082) 중 하나를 실행한다.
# - 배포 검증이 끝나면 Nginx Upstream을 신규 Backend로 전환한다.

# 로그 파일이 디스크를 모두 사용하지 않도록 크기와 개수를 제한한다.
x-logging: &default-logging
  driver: json-file
  options:
    max-size: "10m"
    max-file: "5"

# Blue와 Green Backend에 동일하게 적용되는 설정이다.
x-backend-common: &backend-common
  restart: unless-stopped

  # 배포 스크립트가 SSM Parameter Store에서 설정값을 조회해
  # 컨테이너 실행 전에 해당 경로에 환경변수 파일을 생성한다.
  env_file:
    - /run/meomuneum/backend.env

  environment:
    SPRING_PROFILES_ACTIVE: prod

    # Docker DNS를 통해 AI Server에 접근한다.
    AI_BASE_URL: http://ai-server:8000

  networks:
    - app-network

  logging: *default-logging

  # 단일 EC2에서 Backend와 AI Server가 자원을 공유하므로
  # 측정 결과에 따라 각 컨테이너의 최대 사용량을 제한한다.
  mem_limit: ${BACKEND_MEM_LIMIT:?BACKEND_MEM_LIMIT is required}
  cpus: "${BACKEND_CPU_LIMIT:?BACKEND_CPU_LIMIT is required}"

  # 애플리케이션이 요청을 처리할 준비가 됐는지 확인한다.
  # 이 검사가 성공한 Backend만 Nginx Upstream 전환 대상으로 사용한다.
  # Backend 이미지에는 curl이 설치되어 있어야 한다.
  healthcheck:
    test:
      - "CMD-SHELL"
      - "curl -fsS http://localhost:8080/actuator/health/readiness || exit 1"
    interval: 10s
    timeout: 3s
    retries: 10
    start_period: 30s

  # 컨테이너 종료 전 처리 중인 요청을 마무리할 시간을 제공한다.
  stop_grace_period: 30s

services:
  ai-server:
    # ECR에 저장된 AI Server 이미지를 실행한다.
    image: ${ECR_REGISTRY:?ECR_REGISTRY is required}/meomuneum-ai:${AI_IMAGE_TAG:?AI_IMAGE_TAG is required}
    container_name: meomuneum-ai

    restart: unless-stopped

    # AI Server 전용 환경변수 파일이다.
    env_file:
      - /run/meomuneum/ai.env

    networks:
      - app-network

    # 8000번 포트는 Host에 연결하지 않고 app-network 내부에만 공개한다.
    expose:
      - "8000"

    mem_limit: ${AI_MEM_LIMIT:?AI_MEM_LIMIT is required}
    cpus: "${AI_CPU_LIMIT:?AI_CPU_LIMIT is required}"

    # AI Server 프로세스와 요청 처리 가능 여부를 확인한다.
    # AI Server 이미지에는 curl이 설치되어 있어야 한다.
    healthcheck:
      test:
        - "CMD-SHELL"
        - "curl -fsS http://localhost:8000/health || exit 1"
      interval: 10s
      timeout: 3s
      retries: 5
      start_period: 20s

    logging: *default-logging

  backend-blue:
    # Backend 공통 설정을 상속한다.
    <<: *backend-common

    image: ${ECR_REGISTRY:?ECR_REGISTRY is required}/meomuneum-backend:${BACKEND_BLUE_TAG:?BACKEND_BLUE_TAG is required}
    container_name: meomuneum-backend-blue

    # Host의 Loopback 주소에만 연결하여 외부 직접 접근을 차단한다.
    # Host에서 실행되는 Nginx는 127.0.0.1:8081로 접근한다.
    ports:
      - "127.0.0.1:8081:8080"

    # --profile blue을 지정했을 때만 실행한다.
    profiles:
      - blue

  backend-green:
    # Backend 공통 설정을 상속한다.
    <<: *backend-common

    image: ${ECR_REGISTRY:?ECR_REGISTRY is required}/meomuneum-backend:${BACKEND_GREEN_TAG:?BACKEND_GREEN_TAG is required}
    container_name: meomuneum-backend-green

    # Blue와 동시에 실행할 수 있도록 별도의 Host Port를 사용한다.
    # Host에서 실행되는 Nginx는 127.0.0.1:8082로 접근한다.
    ports:
      - "127.0.0.1:8082:8080"

    # --profile green을 지정했을 때만 실행한다.
    profiles:
      - green

networks:
  # Backend와 AI Server가 서비스 이름으로 통신하는 내부 네트워크다.
  app-network:
    driver: bridge
```

---

## **7. V1 네트워크 및 접근 제어**

### **7.1 IAM 및 권한 관리**

- **최소 권한 원칙:** AWS 접근 권한은 역할별로 필요한 범위만 부여한다.
- **Cloud 담당자:** 인프라 구축과 운영에 필요한 권한을 부여한다.
- **Fullstack/AI 담당자:** 운영 환경에 대한 직접 접근은 기본적으로 제한한다.
- **EC2:** Session Manager 등 필요한 AWS 서비스에 접근할 때 장기 Access Key 대신 IAM Role을 사용한다.
- **CI/CD:** 운영자 권한과 분리하고, 이미지 조회와 배포 등 파이프라인에 필요한 최소 권한만 부여한다.
- **계정 보안:** 운영 계정에 MFA를 적용하고 Root 계정 및 공동 계정 사용을 지양한다.

장기 Access Key 사용은 최소화하고, 사람과 EC2 및 CI/CD 같은 애플리케이션의 AWS 접근 권한을 분리하여 관리한다. 가능하면 CI/CD는 단기 자격 증명을 사용하고, 불가피하게 Secret을 사용하는 경우 정기적으로 교체한다.

---

## **8. 배포 및 운영 전략**

머문음 V1은 사용자 피드백을 빠르게 반영하기 위해 기능 추가와 오류 수정이 자주 발생할 것으로 예상한다.

모든 구성요소에 동일한 배포 방식을 적용하지 않고, 서비스 영향도와 운영 복잡도를 기준으로 배포 방식을 구분한다.

### **8.1 구성요소별 배포 방식**

| 대상 배포 방식 장애 시 영향    |                                                          |                           |
| ------------------- | -------------------------------------------------------- | ------------------------- |
| Frontend            | 새 정적 파일을 버전별 Directory에 배포한 후 Nginx의 연결 대상을 전환           | 화면 진입 및 정적 파일 제공 실패       |
| Backend             | 신·구 Container를 동시에 실행하고 Readiness 확인 후 Nginx Upstream 전환 | 인증, 기록 저장 및 조회 등 핵심 기능 중단 |
| AI Server           | 신규 Container의 Health Check 후 기존 Container 교체             | 음악 추천 기능 일시 제한            |
| Database            | 기존·신규 Backend가 모두 동작할 수 있는 호환성 Migration 적용              | 서비스 전체 및 데이터에 영향          |

V1에서는 서비스 핵심 기능을 담당하고 배포 빈도가 높은 Backend에 우선적으로 최소 중단 배포를 적용한다. Frontend와 AI Server는 구조를 단순하게 유지하되, 실패 시 직전 버전으로 되돌릴 수 있도록 배포 결과물과 Image Tag를 보관한다.

### **8.2 Backend 최소 중단 배포**

기존 Backend Container를 유지한 상태에서 신규 Container를 실행하고, 정상 상태를 확인한 뒤 Nginx의 요청 대상을 전환한다.

기존 Backend Container 운영

→ 신규 Backend Container 실행

→ Readiness Check

→ Nginx 요청 대상을 신규 Container로 변경

→ 기존 요청 처리 완료

→ 신규 버전 안정성 확인

→ 기존 Container 종료

검증에 실패하면 기존 Container를 유지한다. 전환 후 문제가 발생하면 Nginx의 요청 대상을 기존 Container로 되돌린다.

### **8.3 DB 변경 원칙**

Backend 배포를 되돌릴 수 있도록 스키마 변경은 기존 버전과 신규 버전이 동시에 사용할 수 있는 방식으로 진행한다.

- 기존 Column이나 Table을 즉시 삭제하거나 이름을 변경하지 않는다.
- 신규 Column은 기존 Backend 동작에 영향을 주지 않도록 추가한다.
- 신규 버전 적용과 데이터 이관이 확인된 이후 불필요한 Schema를 별도 배포에서 제거한다.
- 운영 DB 변경 전에는 수동 Snapshot을 생성한다.
- Migration 실패 시 애플리케이션 배포를 중단하고 기존 Backend를 유지한다.

---

## **9. DB 구성 및 데이터 복구 원칙**

머문음은 사용자가 특정 장소에서 들은 음악을 기록하고 누적하는 서비스다. 기록이 유실되면 동일한 내용을 다시 생성하기 어렵고, 서비스의 핵심 가치가 훼손될 수 있다.

### **9.1 DB 구성**

V1에서는 사용자 기록의 보존과 운영 부담을 고려하여 **RDS for MySQL Single-AZ**를 사용한다.

EC2에서 MySQL을 직접 운영하면 애플리케이션과 데이터베이스가 동일한 인스턴스 장애의 영향을 받는다. 또한 백업, 로그 보관, 패치와 복구 절차를 팀이 직접 관리해야 한다.

RDS는 자동 백업과 특정 시점 복구 기능을 제공하므로, 두 명의 운영 인력으로 데이터베이스를 직접 관리하는 것보다 V1에 적합하다고 판단한다.

### **9.2 백업 및 복구 원칙**

- RDS 자동 백업을 활성화한다.
- 배포나 스키마 변경처럼 데이터에 큰 영향을 줄 수 있는 작업 전에는 수동 Snapshot을 생성한다.
- 백업 보존 기간은 출시 전 개인정보 삭제 정책과 비용을 함께 검토하여 결정한다.
- 장애 발생 시 백업에서 새 RDS를 복원하고, 데이터와 주요 기능을 검증한 뒤 애플리케이션 연결 대상을 전환한다.
- 출시 전 최소 1회 복구 훈련을 수행하여 실제 복구 가능 여부와 소요 시간을 확인한다.

---

## **10. 현재 구조의 한계 및 확장 기준**

머문음 V1은 초기 사용자 규모와 팀의 운영 역량을 고려하여 하나의 App EC2에 애플리케이션 실행 자원을 통합하고, 데이터베이스만 RDS로 분리한다.

이 구조는 빠른 출시와 낮은 운영 복잡성에는 적합하지만, 단일 서버 장애와 자원 부족에 취약하고 서비스 성장에 따라 일부 기능이 병목이 될 수 있다. V1에서는 이를 모두 사전에 해결하지 않고, 발생 가능한 한계와 확장 판단 기준을 명확히 관리한다.

### **10.1 단일 App EC2의 장애 범위**

Nginx, Frontend 정적 파일, Backend와 AI Server가 하나의 App EC2에서 실행되므로 EC2 장애가 발생하면 화면 제공, API 및 AI 추천 기능이 함께 중단된다.

Backend의 Blue/Green 배포는 애플리케이션 배포 중 발생하는 중단을 줄일 수 있지만, EC2 자체 장애에는 대응하지 못한다.

V1에서는 단일 EC2 구성을 허용하되, 다음 상황이 발생하면 Application Load Balancer와 App EC2 이중화를 검토한다.

- EC2 장애로 인한 중단이 반복되는 경우
- 서비스 중단이 사용자 이탈이나 핵심 지표에 영향을 주는 경우
- 단일 EC2에서 배포와 트래픽을 함께 처리하기 어려운 경우
- 장애 발생 시 수동 복구에 필요한 시간이 운영 가능한 범위를 초과하는 경우

### **10.2 위치 기반 조회의 확장 한계**

머문음은 사용자가 지도를 이동하거나 확대·축소할 때 현재 영역의 음악 기록을 조회한다. 기록이 누적되면 사용자 수가 크게 증가하지 않더라도 조회 대상과 응답 데이터가 계속 증가할 수 있다.

넓은 지도 영역에서 모든 기록을 한 번에 조회하거나 지도 이동마다 요청을 보내면 DB 부하와 응답시간이 증가하고, 다수의 앨범 커버를 렌더링하는 Frontend에도 부담이 발생한다.

초기에는 다음 기준을 적용한다.

- 지도 영역과 확대 수준을 기준으로 기록을 조회한다.
- 한 번에 반환하는 기록 수를 제한한다.
- 지도 이동 중 반복 요청을 줄이기 위해 Debounce를 적용한다.
- 지도 화면에 필요한 필드만 응답한다.
- 위치 조회 쿼리의 실행계획과 응답시간을 확인한다.

기록 증가에 따라 조회 성능이 저하되면 Spatial Index, 위치별 Clustering 및 조회 결과 Cache를 검토한다.

### **10.3 외부 음악 API 및 AI API 의존성**

음악 검색과 AI 추천은 외부 API의 응답시간, 장애, 호출 제한과 비용에 영향을 받는다. 외부 API가 느리거나 실패하더라도 음악 기록과 지도 조회 등 핵심 기능 전체가 함께 실패해서는 안 된다.

따라서 외부 API 호출에는 연결 및 응답 Timeout을 설정하고, 재시도 횟수를 제한한다. 동일한 요청이 중복 실행되지 않도록 요청을 식별하고, 실패 시 사용자가 다시 시도할 수 있는 상태를 제공한다.

AI 추천 응답이 길어져 Backend의 요청 처리 자원을 지속적으로 점유하거나, 요청량 증가로 Timeout과 실패가 반복되면 비동기 처리를 검토한다.

```
추천 요청 접수
→ 작업 ID 반환
→ AI API 호출
→ 결과 저장
→ 클라이언트에서 결과 확인

```

V1에서는 별도의 Queue를 먼저 도입하지 않고, AI API의 실제 응답시간, 실패율과 호출량을 측정한 뒤 도입 여부를 결정한다.

### **10.4 배포 중 자원 부족 가능성**

Backend 최소 중단 배포에서는 기존 Backend Container와 신규 Backend Container가 일시적으로 함께 실행된다. 이때 AI Server, Nginx 및 운영체제를 포함한 전체 CPU와 메모리 사용량이 증가한다.

자원이 부족하면 신규 Backend의 기동이 지연되거나 OOM으로 인해 기존 Backend까지 종료될 수 있다. 따라서 출시 전 실제 운영 Image로 신·구 Backend Container를 동시에 실행하고 최대 메모리 사용량을 확인한다.

배포 중 자원 여유가 부족하면 다음 순서로 대응한다.

1. JVM Heap과 Container별 메모리 제한을 조정한다.
2. 배포 전 사용 가능한 메모리를 확인하고 기준 미달 시 배포를 중단한다.
3. 최소 중단 배포가 불가능한 경우 짧은 중단 배포를 허용한다.
4. 반복적으로 자원이 부족하면 App EC2 사양 상향 또는 실행 자원 분리를 검토한다.

### **10.5 WebSocket 연결과 메시지 처리**

채팅의 WebSocket 연결은 기존 Backend Container가 종료되면 끊길 수 있다. Nginx의 요청 대상을 신규 Backend로 변경하더라도 기존에 생성된 WebSocket 연결이 신규 Backend로 자동 이전되지는 않는다.

클라이언트는 연결 종료 시 자동으로 재연결하고, 연결이 끊긴 동안 전송하지 못한 메시지를 재전송할 수 있어야 한다. 메시지마다 고유한 식별자를 부여하여 재전송 과정에서 동일한 메시지가 중복 저장되지 않도록 한다.

향후 Backend를 여러 대로 확장하면 연결된 서버가 서로 달라질 수 있으므로 서버 메모리에만 채팅 상태를 저장할 수 없다. 다중 Backend 운영이 필요해지는 시점에는 Redis Pub/Sub 또는 별도의 메시지 브로커를 검토한다.

### **10.6 RDS Single-AZ의 장애 한계**

RDS를 애플리케이션과 분리하더라도 Single-AZ DB 인스턴스 자체의 장애는 서비스 전체의 데이터 조회와 저장에 영향을 준다.

자동 백업과 특정 시점 복구는 데이터를 복구하기 위한 수단이며, 장애 중 서비스 중단을 방지하는 수단은 아니다. 장애 발생 시 새 RDS 복원과 애플리케이션 연결 전환이 완료될 때까지 핵심 기능이 제한될 수 있다.

V1에서는 비용과 초기 규모를 고려하여 Single-AZ를 사용한다. 다만 다음 상황이 발생하면 Multi-AZ 전환을 검토한다.

- 사용자 기록이 본격적으로 누적되는 경우
- DB 중단이 사용자 이탈이나 핵심 지표에 영향을 주는 경우
- 수동 복구 시간이 팀에서 감당할 수 있는 범위를 초과하는 경우
- 운영 시간 외에도 빠른 장애 복구가 요구되는 경우

### **10.7 Frontend와 DB 변경의 버전 호환성**

Frontend 정적 파일과 Backend를 동시에 변경하면 브라우저 Cache로 인해 구버전 Frontend가 신규 Backend API를 호출하거나, 신규 Frontend가 구버전 Backend API를 호출할 수 있다.

Frontend 정적 파일은 Hash가 포함된 파일명과 버전별 Directory를 사용하고, 모든 파일 배포가 완료된 뒤 Nginx의 연결 대상을 전환한다. Backend API는 배포 전환 기간에 구버전과 신규 Frontend가 모두 사용할 수 있도록 호환성을 유지한다.

DB Schema 역시 기존 Backend와 신규 Backend가 동시에 사용할 수 있는 방식으로 변경한다. 기존 Column이나 Table은 즉시 제거하지 않고, 신규 구조 추가와 데이터 이관이 완료된 뒤 별도 배포에서 제거한다.

### **10.8 운영 지표와 확장 판단**

평균 RPS만으로 현재 구조의 한계를 판단하지 않는다. 외부 API 지연, 위치 조회량, 배포 중 자원 사용량과 데이터 누적이 실제 병목에 더 큰 영향을 줄 수 있다.

출시 후 다음 항목을 지속적으로 확인한다.

- 주요 API의 응답시간과 오류율
- 지도 조회 쿼리의 실행시간과 반환 데이터 수
- 외부 음악 API와 AI API의 응답시간, 실패율 및 호출 비용
- EC2 CPU, 메모리와 디스크 사용량
- Container 재시작 횟수와 OOM 발생 여부
- RDS CPU, Connection과 저장 공간
- WebSocket 재연결 및 메시지 전송 실패 횟수
- 배포 중 최대 자원 사용량과 배포 실패율

V1에서는 예상만으로 복잡한 확장 구조를 먼저 도입하지 않는다. 실제 운영 지표에서 한계가 확인되면 해당 병목을 기준으로 App EC2 이중화, RDS Multi-AZ, Cache, Queue 또는 메시지 브로커 등을 단계적으로 도입한다.
