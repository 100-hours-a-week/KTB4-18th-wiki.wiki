### 1. 초기 서비스 규모 정의
#### 1.1 서비스 상황
1. 6명의 초기 멤버로 구성된 팀이 총 300만 원의 자금으로 위치 기반 음악 기록 서비스 <머문음> 제공
2. 사용자는 특정 장소에서 들은 음악을 기록하고, 앨범 커버로 지도를 채워 나감
3. V1의 목표는 빠르게 출시 및 피드백 반영하여 첫 기록 완료율과 재방문율을 높이는 것
4. 서비스 특성상 장소 이동과 위치 권한이 필요해 진입장벽과 초기 이탈 가능성이 있다
5. 반대로 진입장벽을 넘고 유입된 초기 사용자는 일반 대중보다 사용 빈도가 높은 헤비 사용자일 수 있다

#### 1.2 우선순위
1. 사용자 기록의 보존
2. 출시 및 개선 속도
3. 월 고정비
4. 운영 난이도
5. 응답 성능

#### 2. 사용자 규모 추정
 
#### **TAM** — 스포티파이 기준

단계 | 비율 | 남는 수
-- | -- | --
스포티파이 추정 사용자 | — | 389만
10~20대 | 50% | 195만
그중 SNS에 기록 활발히 남기는 비율 | 60% | 117만
그중 새 앱 월 1회 이상 받는 비율 | 60% | 70만

<img width="450" height="387" alt="스크린샷 2026-08-31 21 55 20" src="https://github.com/user-attachments/assets/8a5acaf0-90f5-4b48-8439-8fb2fbb222c3" />

<img width="434" height="274" alt="스크린샷 2026-08-31 21 58 12" src="https://github.com/user-attachments/assets/aefb2eb1-d880-4082-97eb-49145339277c" />

<br>
<br>
<br>

---

#### **MAU** - 도달 예상치 (유사 신규 앱(발자취) 기준)

<p>출시 29일차 신생 앱(발자취) 실적을 레퍼런스로 씀. 신생이라 이탈은 없다고 가정.</p>

<pre><code>추정 다운로드 = 리뷰 수(78) ÷ 리뷰 작성률
리뷰 작성률 1~3% → 다운로드 2,600 ~ 7,800
</code></pre>

<p>여기에 MAU 전환율 40~80%를 적용:</p>

다운로드 \ 전환율 | 40% | 60% | 80%
-- | -- | -- | --
2,600 (작성률 3%) | 1,040 | 1,560 | 2,080
7,800 (작성률 1%) | 3,120 | 4,680 | 6,240

=> MAU 6,000으로 산정

<br>
<br>
<br>

--- 
### 3. RPS

```text
평균 RPS = 일일 HTTP 요청 수 ÷ 86,400초
피크 RPS = 특정 시간에 발생한 HTTP 요청 수 ÷ 집중 시간(초)
```

전체 RPS는 EC2와 Nginx가 처리해야 하는 요청량을 판단하는 기준이다. 다만 같은 RPS라도 Read, Write, AI·외부 API 요청은 서버와 DB에 주는 부하가 다르므로 유형별로 구분한다.

#### 1인당 요청 수

사용자 행동 1회가 여러 HTTP 요청을 발생시킬 수 있으므로 화면설계서와 API 명세를 기준으로 산정한다.

일반 사용자는 하루 1회, 핵심 사용자는 하루 3회 서비스를 이용한다고 가정한다.

```text
일반 사용자 1회 이용
= Read 11건 + Write 2건 + AI·외부 API 2건
= 총 15건

핵심 사용자 1회 이용
= Read 19건 + Write 3건 + AI·외부 API 3건
= 총 25건
```

| 사용자 유형 | DAU 내 비율 | 인원 | 일 이용 횟수 | 1인당 일 요청 | 일 요청 수 |
|---|---:|---:|---:|---:|---:|
| 일반 사용자 | 90% | 810명 | 1회 | 15건 | 12,150건 |
| 핵심 사용자 | 10% | 90명 | 3회 | 75건 | 6,750건 |
| **전체** | **100%** | **900명** | - | - | **18,900건** |

앨범 커버를 CDN이나 음악 제공사가 직접 제공하는 경우에는 백엔드 서버를 거치지 않으므로 백엔드 RPS에서 제외한다.

#### 평균 RPS

```text
전체 평균 RPS
= 18,900건 ÷ 86,400초
≈ 0.219 RPS
```

따라서 하루 전체를 기준으로 한 평균 요청량은 약 **0.22 RPS**다.

#### 요청 유형별 평균 RPS

일반 사용자와 핵심 사용자의 요청 구성을 합산하면 다음과 같다.

##### Read

```text
일반 사용자
= 810명 × 11건
= 8,910건

핵심 사용자
= 90명 × 3회 × 19건
= 5,130건

Read 일 요청 수
= 8,910 + 5,130
= 14,040건
```

##### Write

```text
일반 사용자
= 810명 × 2건
= 1,620건

핵심 사용자
= 90명 × 3회 × 3건
= 810건

Write 일 요청 수
= 1,620 + 810
= 2,430건
```

##### AI·외부 API

```text
일반 사용자
= 810명 × 2건
= 1,620건

핵심 사용자
= 90명 × 3회 × 3건
= 810건

AI·외부 API 일 요청 수
= 1,620 + 810
= 2,430건
```

| 요청 유형 | 일 요청 수 | 비율 | 평균 RPS | 주요 고려사항 |
|---|---:|---:|---:|---|
| Read | 14,040건 | 74.3% | 0.163 | 조회 쿼리, 인덱스, 페이지네이션, 캐시 |
| Write | 2,430건 | 12.9% | 0.028 | 트랜잭션, 락, DB 커넥션, 데이터 정합성 |
| AI·외부 API | 2,430건 | 12.9% | 0.028 | 응답시간, 타임아웃, 비용, 호출 제한 |
| **전체** | **18,900건** | **100%** | **0.219** | EC2와 Nginx의 전체 요청 수용량 |

음악 검색과 AI 추천은 외부 서비스의 응답시간과 호출 제한에 영향을 받으므로 일반 Read/Write와 분리한다.

#### 피크 RPS

머문음은 평소 사용 빈도는 높지 않지만, 알림을 발송하면 짧은 시간에 사용자가 집중될 수 있다.

알림 대상 900명 중 20%가 발송 후 1분 안에 앱에 진입하고, 사용자당 백엔드 요청 20건을 발생시키는 상황을 피크 상한으로 산정한다.

```text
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

따라서 알림 발송 후 1분 구간의 평균 요청량은 **60 RPS**다.

이는 60초 동안 요청이 균일하게 발생한다고 가정한 구간 평균이며, 특정 1초의 최대 요청량을 의미하지는 않는다.

#### 요청 유형별 피크 RPS

사용자당 20건의 피크 요청을 다음과 같이 구분한다.

```text
사용자당 피크 요청 20건
= Read 15건
+ Write 3건
+ AI, 외부 API 2건
```

| 요청 유형 | 사용자당 요청 수 | 비율 | 피크 RPS |
|---|---:|---:|---:|
| Read | 15건 | 75% | 45 RPS |
| Write | 3건 | 15% | 9 RPS |
| AI·외부 API | 2건 | 10% | 6 RPS |
| **전체** | **20건** | **100%** | **60 RPS** |

알림의 목적에 따라 실제 요청 구성은 달라질 수 있다.

- 기록 회상 알림은 지도와 목록 조회로 인해 Read 비중이 증가한다.
- 기록 유도 알림은 음악 검색과 기록 저장으로 인해 Write와 외부 API 비중이 증가한다.

#### V1 설계 기준

- 전체 평균: **0.22 RPS**
- Read 평균: **0.163 RPS**
- Write 평균: **0.028 RPS**
- AI·외부 API 평균: **0.028 RPS**
- 1분 구간 전체 피크: **60 RPS**
- 피크 Read: **45 RPS**
- 피크 Write: **9 RPS**
- 피크 AI·외부 API: **6 RPS**

<br>
<br>
<br>

--- 


<h3><strong>4. 푸시 알림 전략</strong></h3>
<p>V1에서는 09시,18시,02시 일괄 알림을 사용하지 않는다.</p>
<p>위치 기반 기록이라는 서비스 맥락과 맞지 않고, 잦은 알림은 피로와 이탈을 유발할 수 있기 때문이다.</p>
<p>초기에는 다음 상황을 중심으로 알림을 발송한다.</p>
<ul>
<li>주말 오후 또는 저녁의 기록 유도 알림</li>
<li>여행·공연·축제 등 이동 맥락과 연결된 캠페인</li>
<li>첫 기록 후 일정 기간 추가 기록이 없는 사용자의 재방문 알림</li>
<li>여행·음악 콘텐츠 제작자와 협업하여 초기 기록 사례 확보</li>
<li>기본 빈도는 알림 피로와 이탈을 줄이기 위해 1~2주에 1회로 제한한다.</li>
</ul>
<p>대량 알림은 한 시각에 모두 발송하지 않고 배치 단위로 분산해 사용자 경험과 서버 부하를 함께 관리한다.</p>


<br>
<br>
<br>

---
### 5. CSP 선정
#### 5.1 V1 요구사항

V1에서는 Frontend, Backend, AI Server를 실행하기 위한 일반적인 Compute 자원을 주로 필요로 한다.

특정 CSP에서만 제공하는 기술을 필수적으로 사용하지 않기 때문에 AWS, Azure, GCP 모두 V1 요구사항을 기술적으로 충족할 수 있다고 판단하였다.

비용 비교는 한국 리전의 **2 vCPU / 4GiB급 Linux VM을 월 730시간(24시간 상시 운영)** 사용한다고 가정하였다.

Storage, Network, Database 비용은 제외하고 순수 Compute 비용만 비교하였다.

| CSP | 비교 서버 | 성능 | 시간당 비용 | 월 730시간 기준 비용 | 스타트업 크레딧 |
|---|---|---|---:|---:|---:|
| AWS | EC2 t3.medium | 2 vCPU / 4GiB | 약 $0.052 | 약 $37.96 | 약 $1,000 |
| Azure | VM Standard_B2s | 2 vCPU / 4GiB | 약 $0.052 | 약 $37.96 | 약 $1,000 |
| GCP | Compute Engine e2-medium | 2 vCPU / 4GiB | 약 $0.043 | 약 $31.39 | 약 $2,000 |

※ 스타트업 크레딧은 각 CSP 프로그램의 자격 충족 시 제공되며, 세부 자격요건 및 실제 지급 금액은 프로그램별로 상이하다.
#### 5.2 비용 비교

비용 비교는 한국 리전의 2 vCPU / 4GiB급 Linux VM을 월 730시간(24시간 상시 운영) 사용한다고 가정하였다. Storage, Network, Database 비용은 제외하고 순수 Compute 비용을 계산해 봤을때도 AWS $37.96/월, Azure $37.96/월, GCP $31.39로 큰 차이가 없다.
#### 5.3 스타트업 크레딧
초기 스타트업 크레딧은 CSP별로 $1,000~$2,000 수준의 차이가 있지만, 2 vCPU/4GiB Compute 비용이 월 $30~40 수준이므로 모두 초기 운영에 충분하다고 판단해 크레딧 차이를 주요 선정 기준으로 두지 않았다.
#### 5.4 AWS 선택 이유
 결론적으로 세 CSP모두 v1의 Compute요구 사항을 충족하며 월 Compute 비용도 결정적인 차이가 없었다. 따라서 초기 단계에서는 CSP자체 기능 보다는 구축속도와 학습비용을 우선하였다. 클라우드 팀원이 이미 경험이 있는 AWS 구축 시 별도의 학습 기간 없이 빠르게 v1환경을 구성할 수 있기에 AWS를 선택하였다. 
- 3개 CSP 간 V1 수준의 결정적인 기술 차이가 없음 → 비용 차이 크게 안 남 → 구축 속도를 우선 → AWS
<br>
<br>
<br>

---

<h3><strong>6. 아키텍쳐</strong></h3>
<h3><strong>6.1 실행 자원 배치</strong></h3>
<p>머문음 V1은 Nginx, Frontend 정적 빌드 파일, Spring Backend, AI Server, MySQL을 <strong>하나의 EC2에서 실행</strong>한다.</p>
<p>평균 요청량은 약 0.22 RPS이고, 피크 상한도 1분간 60 RPS 수준이다. 현재 예상 부하만으로 Frontend, Backend, AI Server, DB를 각각 별도 인스턴스로 분리하면 사용자 부하가 확인되기 전에 월 고정비와 운영 대상이 먼저 증가한다.</p>
<p>따라서 V1에서는 실행 자원을 한 대로 통합하여 구축 속도와 비용 효율을 우선한다.</p>
<img width="631" height="376" alt="스크린샷 2026-09-02 14 18 51" src="https://github.com/user-attachments/assets/6001bdc8-dc65-4d7b-bda8-f8da34e24dcc" />



<h3><strong>6.2 구성요소별 역할</strong></h3>

구성요소 | 역할 | 배치
-- | -- | --
Nginx | HTTPS 진입점, 정적 파일 제공, /api Reverse Proxy | EC2
Frontend | 정적 빌드 파일 | EC2 파일스시템
Spring Backend | 인증, 음악 기록, 지도 조회, 외부 API 및 AI 호출 | Docker Container
AI Server | 상황·감정 기반 음악 추천 처리 | Docker Container
MySQL | 사용자, 위치, 음악 기록, 추천 결과 저장 | Docker Container
MySQL 전용 EBS | MySQL 데이터 파일 영구 저장 | EC2에 연결
외부 음악 API | 음악 검색 및 음악 메타데이터 제공 | 외부 서비스


<h3><strong>6.3 단일 EC2를 선택한 이유</strong></h3>
<p><strong>현재 부하에서 서버 분리의 이점이 작다</strong></p>
<p>머문음의 검증 상한은 평균 0.22 RPS, 알림 직후 1분간 60 RPS다. 이 정도 요청량에서는 Frontend, Backend, AI Server, MySQL을 각각 별도 서버로 분리해도 사용자에게 체감될 정도의 성능 차이가 발생한다고 보기 어렵다.</p>
<p>반면 서버를 분리하면 다음 비용이 추가된다.</p>
<ul>
<li>EC2 인스턴스별 월 고정비</li>
<li>Root EBS 및 공인 IPv4 비용</li>
<li>서버 간 네트워크와 Security Group 구성</li>
<li>배포·모니터링·로그 수집 대상 증가</li>
<li>장애 발생 시 확인해야 할 범위 증가</li>
</ul>
<p>따라서 V1에서는 서버 분리로 얻는 확장성보다 <strong>한 대를 빠르게 구축하고 운영하는 편익이 더 크다</strong>고 판단했다.</p>
<h3><strong>6.4 외부 진입점과 통신 경로</strong></h3>
<p><strong>Nginx를 단일 진입점으로 사용</strong></p>
<p>외부 사용자는 Nginx에만 접근한다. Nginx는 요청 경로에 따라 Frontend 정적 파일을 제공하거나 Spring Backend로 요청을 전달한다.</p>
<pre><code>GET /
→ Nginx
→ Frontend 정적 파일

GET /assets/*
→ Nginx
→ JavaScript·CSS·이미지 파일

/api/*
→ Nginx
→ Spring Backend
</code></pre>
<p>MySQL과 AI Server는 인터넷에 직접 공개하지 않는다.</p>
<p><strong>내부 통신</strong></p>
<pre><code>Spring Backend
├─ MySQL: 기록 조회·저장
├─ AI Server: 추천 요청
└─ 외부 음악 API: 음악 검색
</code></pre>
<p>같은 EC2에 있더라도 MySQL과 AI Server의 포트를 공인 IP에 바인딩하지 않는다.</p>
<p>Docker Network를 이용해 Spring Backend만 접근하게 한다.</p>
<p><strong>네트워크 원칙</strong></p>
<ul>
<li>외부에는 HTTPS 443만 기본 공개한다.</li>
<li>HTTP 80은 HTTPS Redirect 및 인증서 발급 목적으로 제한한다.</li>
<li>MySQL 3306은 외부에 공개하지 않는다.</li>
<li>AI Server Port는 외부에 공개하지 않는다.</li>
<li>운영 접속은 Session Manager를 우선한다.</li>
<li>SSH가 필요하면 관리자 공인 IP **<code>/32</code>**만 일시적으로 허용한다.</li>
</ul>

<br>
<br>
<br>

--- 
<h3><strong>7. Docker 구성</strong></h3>
<h3><strong>7.1 Docker 를 사용하는 이유</strong></h3>
<p>머문음에서 Docker를 사용하는 목적은 단순히 모든 프로그램을 컨테이너로 실행하는 것이 아니다. 변경이 잦은 Spring Backend와 AI Server의 실행 환경을 이미지로 고정하고, 배포 실패 시 이전 버전으로 빠르게 되돌리기 위함이다.</p>
<p>Spring Backend와 AI Server(Python 사용)는 사용하는 언어와 의존성이 다르다.</p>
<ul>
<li>Spring Backend: Java, Spring Boot</li>
<li>AI Server: Python, AI 관련 라이브러리(정확히는 AI팀원들과 논의 필요)</li>
<li>MySQL: 데이터 영속성과 독립적인 복구 필요</li>
<li>Nginx: 외부 요청을 받는 고정 진입점</li>
</ul>
<p>이를 호스트에 직접 설치하면 Java와 Python 의존성 변경이 서버 환경에 누적된다. 컨테이너로 실행하면 각 애플리케이션의 실행 환경을 분리하고 같은 Docker Image를 개발, CI, 운영에서 활용할 수 있다.</p>
<h4><strong>2.2 실행 구조</strong></h4>
<pre><code>EC2
├─ Nginx
├─ Frontend 정적 빌드 파일
├─ Docker Compose
│   ├─ Spring Backend Container
│   └─ AI Server Container
│   └─ MySQL Container

└─ 
</code></pre>
<p>실행 구조는 다음 원칙을 따른다.</p>
<ul>
<li>애플리케이션 배포 때문에 MySQL 데이터가 삭제되지 않아야 한다.</li>
<li>MySQL 데이터 경로는 전용 EBS에 연결한다.</li>
<li>Backend와 AI Server에는 CPU·메모리 제한을 둔다.</li>
<li>AI Server 장애가 Backend 컨테이너 재시작으로 이어지지 않게 한다.</li>
<li>각 컨테이너는 개별적으로 배포하고 롤백할 수 있어야 한다.</li>
</ul>


<br>
<br>
<br>

--- 

<h3><strong>8 EC2 인스턴스 선정</strong></h3>

<p>머문음 V1은 Nginx, Frontend 정적 빌드 파일, Spring Backend, AI Server, MySQL을 하나의 EC2에서 운영한다.</p>

<p>현재 예상 트래픽만으로 인스턴스를 결정하기보다, 하나의 서버에서 여러 프로세스를 동시에 실행할 때 필요한 메모리와 배포 과정에서 신,구 Container가 일시적으로 함께 실행되는 상황까지 고려하여 인스턴스 크기를 선정하였다.</p>

<p>또한 머문음의 월 운영 예산은 최대 30만 원이며, 해당 예산에는 EC2뿐만 아니라 EBS, 네트워크, 백업, AI 및 외부 API 사용료 등이 함께 포함된다.</p>

<p>따라서 필요 이상으로 큰 인스턴스를 사용하지 않되, 초기 운영에 필요한 자원 여유를 확보하는 것을 기준으로 하였다.</p>

참고: https://aws.amazon.com/ko/ec2/instance-types/t3/

---

<h3><strong>8.1 인스턴스 후보</strong></h3>

| 인스턴스 | vCPU | Memory | 시간당 비용 | 월 730시간 기준 |
|---|---:|---:|---:|---:|
| t3.medium | 2 | 4GiB | 약 $0.052 | 약 $37.96 |
| **t3.large** | **2** | **8GiB** | **약 $0.104** | **약 $75.92** |
| t3.xlarge | 4 | 16GiB | 약 $0.208 | 약 $151.84 |

<p>※ 월 비용은 EC2를 24시간 상시 운영한다고 가정하고 <code>365일 × 24시간 ÷ 12개월 = 월평균 730시간</code>을 기준으로 계산하였다.</p>

---

<h3><strong>8.2 예상 트래픽과 자원 기준</strong></h3>

<p>현재 머문음의 예상 트래픽은 다음과 같다.</p>

<ul>
<li>전체 평균 약 <strong>0.22 RPS</strong></li>
<li>알림 발송 상황을 가정한 부하 테스트 상한: <strong>1분 구간 평균 60 RPS</strong></li>
</ul>

<p>현재 예상 트래픽 규모만 보면 높은 CPU 사양이 필요한 수준이라고 판단하기는 어렵다.</p>

<p>하지만 머문음은 하나의 EC2에서 Spring Backend, AI Server, MySQL을 동시에 실행하므로 요청 처리량뿐만 아니라 <strong>여러 프로세스가 동시에 사용하는 메모리와 배포 과정에서 일시적으로 증가하는 메모리 사용량</strong>을 주요 기준으로 고려하였다.</p>

---

<h3><strong>8.3 t3.large 선정 이유</strong></h3>

<p><code>t3.medium(2 vCPU / 4GiB)</code>은 비용이 저렴하지만 4GiB 안에서 Ubuntu, Docker, Nginx, Spring Backend, AI Server, MySQL을 모두 동시에 운영해야 한다.</p>

<p>또한 CD 과정에서 서비스 중단을 최소화하기 위해 신,구 Backend Container를 일정 시간 동시에 실행할 경우 평상시보다 추가 메모리가 필요하다.</p>

<p>현재 Spring Backend, AI Server, MySQL의 실제 메모리 사용량이 확정되지 않은 상황에서 t3.medium의 4GiB가 운영과 배포를 위한 충분한 여유를 제공한다고 판단하기 어렵다.</p>

<p>반면 <code>t3.large(2 vCPU / 8GiB)</code>의 월 Compute 비용은 약 $75.92로, 월 운영 예산 30만 원 전체를 EC2에 사용하는 수준은 아니다.</p>

<p>따라서 초기 운영 안정성을 위한 물리 메모리 여유를 확보하기 위해 <strong>V1 초기 운영 인스턴스로 t3.large(2 vCPU / 8GiB)를 선정하였다.</strong></p>

<p>다만 8GiB가 실제 서비스에 반드시 필요한 메모리라고 확정한 것은 아니며, 실제 운영 및 부하 테스트를 통해 적정성을 다시 검증한다.</p>

---

<h3><strong>8.4 자원 사용량 검증</strong></h3>

<p>t3.large를 최종 사양으로 고정하지 않고 실제 서비스 테스트를 통해 적정성을 검증한다.</p>

<ul>
<li>EC2 및 Container별 CPU, 메모리 사용량</li>
<li>Spring JVM Heap 및 GC 상태</li>
<li>AI Server와 MySQL의 메모리 사용량</li>
<li>Swap 및 OOM 발생 여부</li>
<li>신,구 Container 동시 실행 시 자원 여유</li>
</ul>

<p>특히 AI Server는 사용하는 모델과 구성에 따라 필요한 자원이 달라질 수 있으므로 외부 LLM API 사용 여부, Embedding Model 실행 여부, Vector Index의 메모리 적재 여부 등을 AI팀과 확인하고 실제 사용량을 기준으로 판단한다.</p>

---

<h3><strong>8.5 Container별 자원 제한</strong></h3>

<p>Spring Backend 1GiB, AI Server 2GiB처럼 Container별 메모리를 사전에 임의로 확정하지 않는다.</p>

<p>애플리케이션의 구성과 실제 부하에 따라 필요한 메모리가 달라질 수 있기 때문에, 전체 서비스를 실행한 뒤 측정된 사용량을 기준으로 Container별 CPU, 메모리 제한을 설정한다.</p>

| 구성요소 | 확인할 항목 |
|---|---|
| OS, Docker, Nginx | 기본 CPU, 메모리 사용량 |
| Spring Backend | JVM Heap, GC, Thread Pool |
| AI Server | Python, AI 관련 메모리 사용량 |
| MySQL | Buffer Pool, Connection, 전체 메모리 사용량 |
| 여유 자원 | 피크 부하, 신,구 Container 동시 실행을 위한 공간 |

---

<h3><strong>8.6 Scale-down / Scale-up 기준</strong></h3>

<p>실제 운영 결과 t3.large의 자원이 과도하게 남고, 신,구 Container 동시 실행 상황에서도 충분한 여유가 확인된다면 <strong>t3.medium으로 Scale-down</strong>하여 월 고정비를 줄인다.</p>

<p>반대로 다음 상황이 지속적으로 발생하면 Scale-up 또는 서버 분리를 검토한다.</p>

<ul>
<li>가용 메모리가 지속적으로 부족한 경우</li>
<li>Swap 사용이나 OOM이 발생하는 경우</li>
<li>JVM GC 증가와 함께 응답 성능이 저하되는 경우</li>
<li>AI Server와 MySQL을 동시에 안정적으로 운영하기 어려운 경우</li>
<li>신,구 Container를 동시에 실행할 자원 여유가 부족한 경우</li>
</ul>

<p>이 경우 단순히 <code>t3.xlarge(4 vCPU / 16GiB)</code>로 Scale-up할 것인지, Backend, AI, DB를 별도 서버로 분리할 것인지 실제 병목과 비용을 기준으로 다시 비교한다.</p>

---

<h3><strong>8.7 결론</strong></h3>

<p>머문음의 예상 트래픽만 보면 높은 CPU 사양이 필요한 수준은 아니지만, 하나의 EC2에서 Spring Backend, AI Server, MySQL을 동시에 운영하고 배포 과정에서 신,구 Container의 동시 실행도 고려해야 한다.</p>

<p>가장 저렴한 인스턴스를 선택하기보다 초기 운영에 필요한 물리 메모리 여유를 확보하는 것을 우선하였다.</p>

<p>따라서 V1 초기 운영 인스턴스로 <strong>t3.large(2 vCPU / 8GiB)</strong>를 선정하고, 실제 운영 및 부하 테스트 결과에 따라 인스턴스 크기를 다시 조정한다.</p>

<ul>
<li>자원이 과도하게 남으면 → <strong>t3.medium으로 Scale-down</strong></li>
<li>자원이 부족하면 → <strong>t3.xlarge Scale-up 또는 Backend, AI, DB 서버 분리 검토</strong></li>
</ul>

<p><strong>초기 운영 여유 확보 → 실제 자원 사용량 측정 → 측정 결과에 따라 Scale-down / Scale-up</strong></p>
