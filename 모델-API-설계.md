# 모델 API 설계 — 기능별 시퀀스 다이어그램

> [모델 API 설계 시트](https://docs.google.com/spreadsheets/d/1NRPGWvaZ_pHjUXt748-iBMnRgkhdlUHfoJDnX1DPWz0/edit?gid=1878554884#gid=1878554884)

## 적용 범위

| 기능 | 제품 범위 | 엔드포인트 | 역할 |
|---|---|---|---|
| 텍스트 음악 추천 | V1 | `POST /v1/chat/messages` | 확정된 사용자 메시지를 기반으로 음악 추천 |
| 음성 전사 | V1 | `POST /v1/transcriptions` | 음성을 수정 가능한 텍스트 초안으로 변환 |
| 사진 음악 추천 | V2 | `POST /v1/image-recommendations` | 풍경 사진을 분석하여 음악 추천 |
| 위치 음악 추천 | V3 | `POST /v1/location/recommendations` | 위치·날씨·주변 장소를 기반으로 음악 추천 |
| 서버 상태 확인 | V1~V3 | `GET /health` | AI 서버의 기본 실행 상태 확인 |

`V1~V3`은 서비스 기능의 출시 범위를 의미하고, 엔드포인트의 `/v1`은 API 계약 버전을 의미한다. 따라서 제품 V2와 V3에서 기능이 추가되더라도 각 기능의 첫 번째 API 명세는 `/v1`으로 시작한다.

- V1은 텍스트와 음성 입력을 지원한다.
- V2는 풍경 사진을 분석하여 음악을 추천한다.
- V3는 사용자의 위치를 격자로 구분하고, 날씨와 주변 장소를 반영하여 음악을 추천한다.
- `/health`는 특정 추천 기능과 관계없이 모든 제품 범위에서 공통으로 사용한다.

음성 입력은 음성 자체로 음악을 추천하는 기능이 아니다. STT 결과를 채팅 입력창에 표시한 뒤 사용자가 수정·확정하면 텍스트 음악 추천 API를 호출한다.

사진과 위치 입력은 사용자 확인 이후 각각의 추천 API를 호출하지만, 실제 음악 정보 조회와 최종 응답 정제는 텍스트 추천과 동일한 공통 추천 모듈을 사용한다.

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

        alt 모델 호출 실패
            L-->>W: 모델 오류
            W-->>A: 모델 제공자 오류
            A-->>S: 503 MODEL_UNAVAILABLE
            S-->>F: 추천 일시 중단 안내
            F-->>U: 잠시 후 다시 시도 안내
        else 모델 호출 성공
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
    participant W as 추천 워크플로우
    participant T as STT API 또는 모델
    participant L as LLM API 또는 모델
    participant M as iTunes API

    U->>F: 음성 녹음
    F->>S: 음성 전사 요청
    S->>S: 사용자 인증 및 요청 확인
    S->>A: POST /v1/transcriptions
    A->>A: Base64·형식·크기·길이 검증

    alt Base64 디코딩 실패
        A-->>S: 400 INVALID_AUDIO_BASE64
        S-->>F: 요청 형식 오류 안내
        F-->>U: 다시 시도하도록 안내
    else 지원하지 않거나 손상된 오디오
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
    participant W as 추천 워크플로우
    participant V as VLM Provider
    participant L as LLM API 또는 모델
    participant M as iTunes API

    U->>F: 풍경 사진 촬영
    F-->>U: 촬영한 사진 미리보기
    U->>F: 이 사진으로 추천받기
    F->>S: 사진 추천 요청
    S->>S: 사용자 인증 및 요청 확인
    S->>A: POST /v1/chat/images
    A->>A: 이미지 형식·크기·손상 검증

    alt Base64 디코딩 실패
        A-->>S: 400 INVALID_IMAGE_BASE64
        S-->>F: 요청 형식 오류 안내
        F-->>U: 재촬영 안내
    else 지원하지 않는 형식 또는 MIME 불일치
        A-->>S: 415 MIME_TYPE_MISMATCH
        S-->>F: 이미지 형식 확인 안내
        F-->>U: 재촬영 안내
    else 디코딩된 이미지 크기 초과
        A-->>S: 413 IMAGE_TOO_LARGE
        S-->>F: 허용 범위 초과 안내
        F-->>U: 재촬영 안내
    else 검증된 이미지
        A->>W: 추천 워크플로우 시작
        W->>V: 추천 적합성 및 풍경 분석

        alt VLM 호출 실패
            V-->>W: 분석 오류
            W-->>A: 모델 제공자 오류
            A-->>S: 503 VLM_UNAVAILABLE
            S-->>F: 추천 일시 중단 안내
            F-->>U: 잠시 후 다시 시도 안내
        else 추천에 적합하지 않은 사진
            V-->>W: 풍경 특징 추출 실패
            W-->>A: 빈 추천 결과
            A-->>S: 200 tracks=[] · SCENE_NOT_RECOGNIZED
            S-->>F: 재촬영 안내
            F-->>U: 사진을 다시 찍어 주세요
        else 추천 가능한 사진
            V-->>W: 적합성·풍경 특징·검색 조건
            W->>L: 풍경 특징과 검색 조건 전달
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
                F-->>U: 다른 사진으로 재시도 안내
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

### 위치 추천 흐름

```mermaid
sequenceDiagram
    participant U as 사용자
    participant F as 모바일 클라이언트
    participant S as Spring Backend
    participant A as AI Server
    participant W as 추천 워크플로우
    participant WE as Open-Meteo API
    participant P as Google Places API
    participant L as LLM API 또는 모델
    participant M as iTunes API

    U->>F: 위치 탐색 실행 및 권한 허용
    F->>F: 현재 격자의 앨범 커버 보유 여부 확인

    alt 이미 앨범 커버가 있는 격자
        F-->>U: 추천 요청 없이 기존 커버 표시
    else 앨범 커버가 없는 새로운 격자
        F->>S: 현재 좌표로 위치 추천 요청
        S->>S: 사용자 인증 및 요청 확인
        S->>A: POST /v1/location/recommendations
        A->>A: 좌표 범위 검증 및 격자 단위 정규화

        alt 좌표 형식·범위 오류
            A-->>S: 400 INVALID_REQUEST
            S-->>F: 입력 오류 반환
            F-->>U: 위치를 확인해 주세요
        else 유효한 좌표
            A->>W: 추천 워크플로우 시작
            W->>W: 컨텍스트 캐시 조회 (선택)

            opt 캐시 미적중
                par 병렬 조회
                    W->>WE: 현재 날씨·일출일몰 조회
                    WE-->>W: 날씨 정보
                and
                    W->>P: 반경 500m 주변 장소 조회
                    P-->>W: 장소 목록
                end

                opt 1차 결과가 희소한 경우
                    W->>P: 반경 2km 재조회
                    P-->>W: 확장 장소 목록
                end
            end

            W->>W: 지역 밀도·대표 카테고리·특징 장소 분석

            alt 모든 컨텍스트 소스 실패
                W-->>A: 위치 컨텍스트 확보 실패
                A-->>S: 503 LOCATION_CONTEXT_UNAVAILABLE
                S-->>F: 추천 일시 중단 안내
                F-->>U: 잠시 후 다시 시도 안내
            else 컨텍스트 확보
                W->>W: 위치 컨텍스트 및 검색 조건 생성
                W->>L: 위치 특징과 검색 조건 전달
                L-->>W: 추천 조건·음악 후보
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
                    F-->>U: 추천 결과 없음 안내
                else iTunes 조회 성공
                    M-->>W: 실제 곡 정보와 미리듣기 URL
                    W->>W: 중복 제거 및 필수 필드 검증
                    W->>W: 추천 결과 최대 5개 적용
                    W-->>A: 최종 추천 결과
                    A-->>S: 200 tracks 반환
                    S-->>F: 추천 결과 반환
                    F-->>U: 격자에 앨범 커버 등록
                    F-->>U: 추천곡 카드 표시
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

- 격자 판정과 10분 주기 위치 확인은 클라이언트에서 수행하고, AI 서버는 추천이 필요하다고 판단된 좌표만 처리한다.
- 주변 장소는 좁은 반경을 먼저 조회하고 결과가 희소한 경우에만 반경을 확장하여 외부 API 호출 횟수를 제한한다.
- 날씨와 장소 정보는 서로 의존하지 않으므로 병렬로 조회하여 응답 지연을 줄인다.
- 한쪽 컨텍스트만 확보해도 추천을 계속하고, 모든 컨텍스트를 확보하지 못한 경우에만 실패로 처리한다.
- 모델이 생성한 곡을 그대로 반환하지 않고 iTunes에서 실제 곡 정보를 확인한다.

### 위치 정보 처리 원칙

- 사용자가 위치 탐색을 시작하고 권한을 허용한 경우에만 현재 좌표를 수집하며 백그라운드 수집은 하지 않는다.
- 정확한 좌표는 날씨와 장소 조회에만 사용하고 추천 생성 모델에는 전달하지 않는다.
- 추천 생성 모델에는 날씨, 시간대, 지역 밀도와 대표 장소 유형처럼 정규화된 특징만 전달한다.
- AI 서버는 좌표를 저장하지 않고 요청을 처리하는 동안에만 사용하며, 로그에는 격자 단위로 낮춘 값만 남긴다.
- 사용자별 격자 추천 결과는 Spring이 격자 단위로 저장하며, 정확한 좌표는 기록에 포함하지 않는다.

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