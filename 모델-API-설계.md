# 모델 API 설계 — 기능별 시퀀스 다이어그램

> [모델 API 설계 시트](https://docs.google.com/spreadsheets/d/1NRPGWvaZ_pHjUXt748-iBMnRgkhdlUHfoJDnX1DPWz0/edit?gid=1878554884#gid=1878554884)

## 적용 범위

| 기능 | 제품 범위 | 엔드포인트 | 역할 |
|---|---|---|---|
| 텍스트 음악 추천 | V1 | `POST /v1/chat/messages` | 확정된 사용자 메시지를 기반으로 음악 추천 |
| 음성 전사 | V1 | `POST /v1/transcriptions` | 음성을 수정 가능한 텍스트 초안으로 변환 |
| 사진 음악 추천 | V2 | `POST /v1/image-recommendations` | 풍경 사진을 분석하여 음악 추천 |
| 서버 상태 확인 | V1 | `GET /health` | AI 서버의 기본 실행 상태 확인 |

`/v1`은 제품 버전이 아니라 API 계약의 버전을 의미한다. 따라서 제품 V2에서 사진 추천 기능이 추가되더라도 첫 번째 API 명세는 `/v1/image-recommendations`로 시작할 수 있다.

음성 입력은 음성 자체로 음악을 추천하는 기능이 아니다. STT 결과를 채팅 입력창에 표시한 뒤 사용자가 수정·확정하면 텍스트 음악 추천 API를 호출한다.

---

## 1. 텍스트 기반 음악 추천

사용자가 전송을 확정한 텍스트를 기반으로 음악 추천을 실행한다. AI 서버는 추천 조건과 음악 후보를 생성하고, iTunes에서 실제 제공되는 곡인지 확인한 뒤 정제된 추천 결과를 반환한다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant F as 모바일 클라이언트
    participant S as Spring Backend
    participant A as AI Server
    participant W as 추천 워크플로우
    participant R as RAG Module
    participant L as LLM API 또는 모델
    participant M as iTunes API

    U->>F: 추천 메시지 입력
    U->>F: 전송 버튼 선택
    F->>S: 확정 메시지 전송
    S->>S: 사용자 인증 및 요청 확인
    S->>A: POST /v1/chat/messages
    A->>A: 입력값 검증

    alt 입력값이 유효하지 않음
        A-->>S: 400 INVALID_REQUEST
        S-->>F: 입력 오류 반환
        F-->>U: 메시지 수정 안내
    else 입력값이 유효함
        A->>W: 추천 워크플로우 시작

        opt 내부 음악 데이터가 구축된 경우
            W->>R: 사용자 메시지 기반 검색
            R-->>W: 관련 음악 컨텍스트
        end

        W->>L: 사용자 메시지와 검색 컨텍스트 전달
        L-->>W: 추천 조건·음악 후보·추천 이유
        W->>M: 제목·아티스트 또는 트랙 ID 조회

        alt iTunes 조회 실패
            M-->>W: 조회 오류
            W-->>A: 음악 제공자 오류
            A-->>S: 503 MUSIC_CATALOG_UNAVAILABLE
            S-->>F: 추천 일시 중단 안내
            F-->>U: 잠시 후 다시 시도 안내
        else 조회 가능한 곡이 없음
            M-->>W: 검색 결과 없음
            W-->>A: 빈 추천 결과
            A-->>S: 200 tracks=[] 및 안내 메시지
            S-->>F: 추천 결과 없음 반환
            F-->>U: 다른 분위기 입력 안내
        else iTunes 조회 성공
            M-->>W: 실제 곡 정보와 미리듣기 URL
            W->>W: 중복 제거 및 필수 필드 검증
            W->>W: 추천 결과 최대 5개 적용
            W-->>A: 최종 추천 결과
            A-->>S: 200 tracks 반환
            S-->>F: 추천 결과 반환
            F-->>U: 추천곡 카드 표시
        end
    end
```

### 설계 이유

- 사용자가 전송을 확정한 메시지만 추천에 사용한다.
- 모델이 생성한 곡을 그대로 반환하지 않고 iTunes에서 실제 곡 정보를 확인한다.
- 음악 제목, 아티스트, 앨범 이미지와 미리듣기 URL을 정규화하여 반환한다.
- 검색 결과가 없는 경우는 장애가 아니므로 `200`과 빈 목록, 안내 메시지로 처리한다.
- RAG는 내부 음악 데이터가 구축되고 도입 효과가 확인된 경우에만 실행한다.

---

## 2. 음성 입력 기반 음악 추천

음성을 텍스트 초안으로 변환하여 채팅 입력창에 표시한다. 사용자가 전사문을 확인·수정한 뒤 전송하면 기존 텍스트 음악 추천 API를 실행한다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant F as 모바일 클라이언트
    participant S as Spring Backend
    participant A as AI Server
    participant T as STT API 또는 모델
    participant W as 추천 워크플로우
    participant L as LLM API 또는 모델
    participant M as iTunes API

    U->>F: 음성 녹음
    F->>S: 음성 전사 요청
    S->>S: 사용자 인증 및 요청 확인
    S->>A: POST /v1/transcriptions
    A->>A: Base64·형식·크기·길이 검증

    alt 지원하지 않거나 손상된 오디오
        A-->>S: 415 UNSUPPORTED_AUDIO_FORMAT
        S-->>F: 녹음 형식 확인 안내
        F-->>U: 재녹음 안내
    else 크기 또는 재생 길이 초과
        A-->>S: 413 AUDIO_TOO_LARGE 또는 AUDIO_TOO_LONG
        S-->>F: 허용 범위 초과 안내
        F-->>U: 짧게 다시 녹음하도록 안내
    else 처리 가능한 오디오
        A->>T: 음성 전사 요청

        alt STT 처리 실패
            T-->>A: 전사 오류
            A-->>S: STT 처리 실패 응답
            S-->>F: 전사 실패 안내
            F-->>U: 다시 녹음하거나 직접 입력하도록 안내
        else STT 처리 성공
            T-->>A: 전사 결과
            A-->>S: transcript 반환
            S-->>F: 전사문 반환
            F-->>U: 채팅 입력창에 전사문 표시

            U->>F: 전사문 확인·수정
            U->>F: 전송 버튼 선택
            F->>S: 확정 메시지 전송
            S->>A: POST /v1/chat/messages
            A->>W: 텍스트 음악 추천 요청
            W->>L: 음악 추천 조건 또는 후보 생성
            L-->>W: 추천 결과
            W->>M: 제목·아티스트 또는 트랙 ID 조회
            M-->>W: 실제 곡 정보와 미리듣기 URL
            W->>W: 중복 제거 및 필수 필드 검증
            W-->>A: 최종 추천 결과
            A-->>S: 음악 추천 결과
            S-->>F: 추천 결과 반환
            F-->>U: 추천곡 카드 표시
        end
    end
```

### 설계 이유

- 음성 인식 결과를 바로 추천에 사용하지 않고 채팅 입력창에 초안으로 표시한다.
- 사용자가 잘못 인식된 내용을 수정한 뒤 전송할 수 있게 한다.
- 확정된 전사문은 별도 음성 추천 API가 아니라 `/v1/chat/messages`로 전달한다.
- 텍스트와 음성 입력이 동일한 추천 워크플로우와 응답 형식을 사용한다.
- 오디오 검증, 음성 전사, 음악 추천의 실패 지점을 구분한다.

---

## 3. 사진 입력 기반 음악 추천

사용자가 촬영한 풍경 사진을 검증하고, VLM으로 추천 적합성과 풍경 특징을 분석한다. 추천 가능한 사진이면 분석 결과를 실제 음악 검색과 추천 생성 과정에 연결한다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant F as 모바일 클라이언트
    participant S as Spring Backend
    participant A as AI Server
    participant V as VLM Provider
    participant M as iTunes API
    participant G as 추천 생성 모델

    U->>F: 풍경 사진 촬영
    F-->>U: 촬영한 사진 미리보기
    U->>F: 이 사진으로 추천받기
    F->>S: 사진 추천 요청
    S->>S: 사용자 인증 및 요청 확인
    S->>A: POST /v1/image-recommendations
    A->>A: 이미지 형식·크기·손상 검증

    alt 기술적으로 처리할 수 없는 이미지
        A-->>S: 이미지 검증 오류
        S-->>F: 재선택 또는 재촬영 안내
        F-->>U: 오류 메시지 표시
    else 검증된 이미지
        A->>V: 추천 적합성 및 풍경 분석
        V-->>A: 적합성·풍경 특징·검색 조건

        alt 추천에 적합하지 않은 사진
            A-->>S: 재촬영 필요 응답
            S-->>F: 재촬영 안내
            F-->>U: 사진을 다시 찍어 주세요
        else 추천 가능한 사진
            A->>M: 검색 조건 또는 트랙 후보 조회

            alt iTunes 조회 실패
                M-->>A: 조회 오류
                A-->>S: 503 MUSIC_CATALOG_UNAVAILABLE
                S-->>F: 추천 일시 중단 안내
                F-->>U: 잠시 후 다시 시도 안내
            else 조회 가능한 곡이 없음
                M-->>A: 검색 결과 없음
                A-->>S: 200 tracks=[] 및 안내 메시지
                S-->>F: 추천 결과 없음 반환
                F-->>U: 다른 사진으로 재시도 안내
            else iTunes 조회 성공
                M-->>A: 실제 음악 후보

                alt 모델로 곡별 추천 이유 생성
                    A->>G: 풍경 특징과 실제 음악 후보 전달
                    G-->>A: 최종 순위와 추천 이유
                else 문장 템플릿 사용
                    A->>A: 풍경 특징 기반 추천 이유 생성
                end

                A->>A: 중복 제거 및 필수 필드 검증
                A->>A: 추천 결과 최대 5개 적용
                A-->>S: 음악 추천 결과
                S-->>F: 추천 결과 반환
                F-->>U: 챗봇에 추천곡 카드 표시
            end
        end
    end
```

### 내부 처리 순서

```text
이미지 검증
→ VLM 추천 적합성 판정 및 풍경 특징 추출
→ 음악 검색 조건 생성
→ iTunes 음악 검색
→ 최종 순위 및 추천 이유 생성
→ 응답 검증 및 정제
```

### 설계 이유

- 파일 형식, 크기와 손상 여부는 VLM 호출 전에 검사하여 불필요한 모델 비용을 줄인다.
- 사진 적합성 판정과 풍경 특징 추출은 한 번의 VLM 호출에서 처리한다.
- 추천에 적합하지 않은 사진은 음악 검색과 추가 모델 호출을 실행하지 않는다.
- 모델이 생성한 곡을 그대로 반환하지 않고 iTunes에서 실제 음악 정보를 확인한다.
- 추천 이유 생성 방식은 품질과 비용을 측정한 뒤 모델 생성 또는 문장 템플릿으로 결정한다.

### 모델 호출 횟수

VLM 하나가 이미지 분석과 한국어 생성을 모두 담당할 수는 있다. 그러나 음악 검색 전에는 실제 곡 정보가 없으므로, 모델 종류를 하나로 통합하더라도 추론이 반드시 한 번으로 줄어들지는 않는다.

기본 흐름은 다음 두 가지 방식 중 성능과 비용을 비교하여 결정한다.

1. **단일 모델 호출:** VLM이 풍경 특징과 검색 조건을 생성하고, 추천 이유는 문장 템플릿으로 만든다.
2. **두 번의 모델 호출:** VLM으로 풍경을 분석한 뒤 실제 음악 후보를 검색하고, 모델을 다시 호출하여 곡별 추천 이유와 순위를 생성한다.

MVP에서는 단일 호출과 문장 템플릿을 우선 검토하고, 추천 이유의 품질이 부족할 때 두 번째 모델 호출을 적용한다.

---

## 4. 위치 기반 음악 추천

> 제품 V3에서 적용할 기능이다. `/v1`은 제품 버전이 아니라 API 계약 버전을 의미하므로 첫 번째 위치 추천 API는 `/v1/location/recommendations`로 정의한다.

사용자의 현재 위치를 격자 단위로 변환하고, 날씨와 주변 장소 정보를 조합하여 해당 공간에 어울리는 음악을 추천한다. 이미 추천 결과가 등록된 격자는 기존 결과를 재사용한다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant F as 모바일 클라이언트
    participant S as Spring Backend
    participant A as AI Server
    participant W as Open-Meteo API
    participant P as Google Places API
    participant M as iTunes API
    participant G as 추천 생성 모델

    U->>F: 위치 탐색 실행 및 권한 허용
    F->>F: 현재 격자의 앨범 커버 보유 여부 확인

    alt 클라이언트에 기존 앨범 커버가 있음
        F-->>U: 기존 앨범 커버 및 추천 결과 표시
    else 새로운 격자
        F->>S: 현재 좌표로 위치 추천 요청
        S->>S: 사용자 인증 및 격자 추천 상태 확인

        alt 서버에 기존 추천 결과가 있음
            S-->>F: 기존 추천 결과 반환
            F-->>U: 앨범 커버 및 추천곡 표시
        else 새로운 추천 필요
            S->>A: POST /v1/location/recommendations
            A->>A: 좌표 범위 검증 및 격자 단위 정규화

            alt 좌표 형식 또는 범위 오류
                A-->>S: 400 INVALID_REQUEST
                S-->>F: 위치 오류 반환
                F-->>U: 위치를 확인해 주세요
            else 유효한 좌표
                A->>A: 격자·시간대 기반 컨텍스트 캐시 조회

                alt 캐시 적중
                    A->>A: 저장된 위치 컨텍스트 사용
                else 캐시 미적중
                    par 날씨 조회
                        A->>W: 현재 날씨·일출·일몰 조회
                        W-->>A: 날씨 정보 또는 조회 실패
                    and 주변 장소 조회
                        A->>P: 반경 500m 주변 장소 조회
                        P-->>A: 장소 목록 또는 조회 실패
                    end

                    opt 주변 장소가 부족한 경우
                        A->>P: 반경 2km로 확장 조회
                        P-->>A: 확장 장소 목록
                    end

                    A->>A: 사용할 수 있는 컨텍스트 정규화
                    A->>A: 위치 컨텍스트 캐시 저장
                end

                alt 날씨와 장소 정보를 모두 확보하지 못함
                    A-->>S: 503 LOCATION_CONTEXT_UNAVAILABLE
                    S-->>F: 위치 추천 일시 중단 안내
                    F-->>U: 잠시 후 다시 시도해 주세요
                else 하나 이상의 컨텍스트 확보
                    A->>A: 지역 밀도·장소 유형·시간·날씨 분석
                    A->>A: 음악 검색 조건 생성
                    A->>M: 검색 조건 기반 음악 조회

                    alt iTunes 조회 실패
                        M-->>A: 조회 오류
                        A-->>S: 503 MUSIC_CATALOG_UNAVAILABLE
                        S-->>F: 추천 일시 중단 안내
                        F-->>U: 잠시 후 다시 시도해 주세요
                    else 조회 가능한 곡이 없음
                        M-->>A: 검색 결과 없음
                        A-->>S: 200 tracks=[] 및 안내 메시지
                        S-->>F: 추천 결과 없음 반환
                        F-->>U: 다른 위치에서 다시 시도하도록 안내
                    else iTunes 조회 성공
                        M-->>A: 실제 음악 후보

                        alt 모델로 곡별 추천 이유 생성
                            A->>G: 위치 특징과 실제 음악 후보 전달
                            G-->>A: 최종 순위와 추천 이유
                        else 문장 템플릿 사용
                            A->>A: 위치 특징 기반 추천 이유 생성
                        end

                        A->>A: 중복 제거 및 필수 필드 검증
                        A->>A: 추천 결과 최대 5개 적용
                        A-->>S: 음악 추천 결과
                        S->>S: 사용자 격자에 추천 결과 저장
                        S-->>F: 추천 결과 반환
                        F->>F: 격자에 앨범 커버 등록
                        F-->>U: 앨범 커버 및 추천곡 표시
                    end
                end
            end
        end
    end
```

### 내부 처리 순서

```text
좌표 검증
→ 격자 단위 정규화
→ 컨텍스트 캐시 조회
→ 날씨·주변 장소 조회
→ 위치 특징 및 음악 검색 조건 생성
→ iTunes 음악 검색
→ 추천 이유 생성
→ 응답 검증 및 정제
```

### 설계 이유

- 클라이언트와 Spring에서 기존 격자 결과를 확인하여 같은 위치의 중복 추천 요청을 줄인다.
- 정확한 좌표 대신 정규화된 격자를 캐시 키로 사용하여 재사용성을 높이고 위치 노출 범위를 줄인다.
- 날씨와 장소 정보는 병렬로 조회하여 외부 API 호출 지연을 줄인다.
- 한쪽 컨텍스트만 확보해도 추천을 계속하고, 모든 컨텍스트를 확보하지 못한 경우에만 실패로 처리한다.
- 모델이 생성한 곡을 그대로 반환하지 않고 iTunes에서 실제 제공되는 곡인지 확인한다.

### 위치 정보 처리 원칙

- 정확한 좌표는 위치 컨텍스트 조회에만 사용하고 추천 생성 모델에는 직접 전달하지 않는다.
- 추천 생성 모델에는 날씨, 시간대, 지역 밀도와 대표 장소 유형처럼 정규화된 특징만 전달한다.
- 위치 컨텍스트 캐시는 격자와 시간대를 기준으로 만료 시간을 적용한다.
- Spring은 사용자별 격자 추천 결과를 관리하고 AI 서버는 위치 추천 계산만 담당한다.
- 정확한 좌표의 저장 여부와 보관 기간은 백엔드 정책 확정 후 별도로 명세한다.

---

## 5. AI 서버 상태 확인

Spring 서버, 컨테이너 플랫폼 또는 모니터링 시스템이 AI 서버의 기본 실행 상태를 확인한다. 헬스체크에서는 비용과 지연이 발생하는 LLM, STT, VLM 및 iTunes API를 호출하지 않는다.

```mermaid
sequenceDiagram
    participant C as Spring 또는 모니터링 시스템
    participant A as AI Server
    participant P as FastAPI Application

    C->>A: GET /health
    A->>P: 애플리케이션 실행 상태 확인
    P->>P: 프로세스 및 필수 초기화 상태 확인

    alt 요청 처리 가능
        P-->>A: 정상 상태
        A-->>C: 200 OK
    else 요청 처리 불가
        P-->>A: 비정상 상태
        A-->>C: 503 SERVICE_UNAVAILABLE
    end
```

### 설계 이유

- AI 서버가 HTTP 요청을 받을 수 있는지 빠르게 확인한다.
- 반복되는 헬스체크에서 외부 유료 API를 호출하지 않는다.
- 외부 AI 모델이나 iTunes의 일시적인 장애를 AI 서버 프로세스 장애와 구분한다.
- 컨테이너 재시작과 배포 상태 판단에 사용할 수 있도록 응답을 단순하게 유지한다.
- 외부 의존성 점검이 필요해지면 `/health`에 포함하지 않고 별도의 readiness 엔드포인트를 검토한다.

---

## 공통 설계 원칙

- 모바일 클라이언트는 AI 서버를 직접 호출하지 않고 Spring Backend를 통해 요청한다.
- Spring Backend는 사용자 인증과 서비스 요청 관리를 담당한다.
- AI Server는 입력 검증, 모델 호출, 음악 검색과 응답 정제를 담당한다.
- 외부 모델과 iTunes의 응답은 신뢰하지 않고 필수 필드와 형식을 검증한다.
- 텍스트, 음성 및 사진 추천은 동일한 음악 응답 형식을 사용한다.