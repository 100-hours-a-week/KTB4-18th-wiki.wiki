## 설계 결론

머문음은 입력 유형마다 필요한 처리 과정이 다르므로 멀티스텝 파이프라인이 필요하다.

- 텍스트는 추천 조건 생성과 실제 음악 조회가 필요하다.
- 음성은 STT 결과를 사용자가 확인한 후 텍스트 추천으로 연결한다.
- 사진은 VLM으로 풍경을 분석한 후 음악을 검색한다.
- 위치는 날씨와 주변 장소를 조회한 후 음악을 검색한다.
- 모든 흐름은 실제 음악 정보 검증과 응답 정제 단계를 공유한다.

워크플로는 LangGraph로 관리하되, 단순한 입력 검증이나 외부 API 호출까지 모두 노드로 분리하지 않는다. 분기, 상태 공유, 부분 실패 복구처럼 흐름 관리가 필요한 단계만 노드로 구성한다. 현재 저장소의 FastAPI 프로토타입에는 LangGraph가 아직 연결되지 않았으며, 이 페이지는 통합 구현 기준을 정의한다.

---

## 전체 파이프라인

```mermaid
flowchart LR
    T[텍스트 입력] --> TV[텍스트 검증]
    S[음성 입력] --> STT[STT 처리]
    STT --> UC[사용자 확인·수정]
    UC --> TV

    I[사진 입력] --> IV[이미지 검증]
    IV --> VLM[VLM 풍경 분석]

    L[위치 입력] --> LV[좌표 검증]
    LV --> LC[날씨·주변 장소 조회]

    TV --> C[추천 조건 생성]
    VLM --> C
    LC --> C

    C --> M[iTunes 음악 검색·검증]
    M --> R[추천 순위·이유 생성]
    R --> O[중복 제거·필드 검증]
    O --> API[추천 결과 반환]
```

입력 전처리는 서로 다르지만, 추천 조건이 만들어진 이후에는 동일한 음악 검색과 응답 정제 흐름을 사용한다.

---

## 입력 유형별 처리 흐름

| 입력 | 제품 범위 | 처리 흐름 | 사용자 확인 |
|---|---|---|---|
| 텍스트 | V1 | 메시지 검증 → 추천 조건 생성 → 음악 검색 | 전송 버튼 |
| 음성 | V1 | 오디오 검증 → STT → 전사문 표시 → 텍스트 추천 | 전사문 수정·전송 |
| 사진 | V2 | 이미지 검증 → 풍경 분석 → 음악 검색 | 촬영 결과 확인 |
| 위치 | V3 | 좌표 검증 → 날씨·장소 조회 → 음악 검색 | 위치 권한 허용 |

음성 전사 결과는 잘못 인식될 수 있으므로 바로 추천에 사용하지 않는다. 사용자가 전사문을 확인하고 전송한 이후에만 추천 파이프라인을 실행한다.

---

## 주요 모듈

| 모듈 | 역할 | 선택 이유 |
|---|---|---|
| FastAPI Router | 요청 수신과 입력 스키마 검증 | 외부 API와 내부 워크플로의 경계 유지 |
| STT Module | 음성을 텍스트 초안으로 변환 | 음성 입력을 기존 텍스트 추천과 연결 |
| VLM Module | 사진 적합성 판단과 풍경 특징 추출 | 사진을 검색 가능한 텍스트 특징으로 변환 |
| LangGraph Workflow | 추천 단계와 분기 상태 관리 | 입력 유형별 흐름과 실패 경로를 명시적으로 관리 |
| Music Provider Adapter | iTunes 검색 및 응답 변환 | 외부 음악 API 형식을 내부 모델과 분리 |
| Model Provider Adapter | LLM·STT·VLM 호출 | 모델 공급자를 바꿔도 내부 상태와 REST 계약 유지 |
| Context Provider Adapter | V3 날씨·주변 장소 조회 | 부분 장애와 외부 응답 형식을 위치 추천 로직과 분리 |

외부 모델과 API는 Adapter를 통해 호출한다. 공급자가 변경되어도 추천 워크플로와 API 응답 형식은 유지한다.

---

## 모듈 간 데이터

입력 유형별 전처리 결과는 공통 컨텍스트 구조로 변환한다.

```json
{
  "request_id": "7af45f58-b076-4c4c-91c8-aca7c7088232",
  "input_type": "text",
  "input_context": {
    "message": "노을에 어울리는 음악을 추천해 줘."
  },
  "search_conditions": {
    "mood": ["warm", "calm"],
    "genres": ["ballad", "indie"]
  },
  "track_candidates": [],
  "errors": []
}
```

`input_context`는 텍스트·사진·위치 중 현재 입력에 필요한 내부 스키마만 담는다. 정확한 좌표나 원본 이미지를 추천 생성 모델에 그대로 전달하지 않고, 1주차에 정의한 V2 `scene`과 V3 `place_context`로 변환한 뒤 사용한다. 입력 유형별로 사용하지 않는 필드를 공통 상태에 중복해 넣지 않는다.

---

## 구현 구조

```python
async def recommend(state: RecommendationState) -> RecommendationResponse:
    validated = validate_input(state)
    context = await build_context(validated)
    conditions = await create_search_conditions(context)
    candidates = await search_music_catalog(conditions)
    ranked_tracks = await rank_and_explain(context, candidates)
    return normalize_response(ranked_tracks)
```

음성 입력은 별도 전사 API에서 처리한다.

```python
async def transcribe(audio: AudioInput) -> TranscriptionResponse:
    validated_audio = validate_audio(audio)
    transcript = await stt_provider.transcribe(validated_audio)
    return TranscriptionResponse(transcript=transcript)
```

전사 API는 음악 추천을 실행하지 않는다. 사용자가 전사문을 전송하면 일반 텍스트 추천 API가 실행된다.

---

## 실패 처리

| 실패 지점 | 처리 |
|---|---|
| 입력 형식 오류 | 모델을 호출하지 않고 `400`, `413`, `415` 반환 |
| STT·VLM 실패 | `TRANSCRIPTION_SERVICE_UNAVAILABLE` 또는 `MODEL_UNAVAILABLE`로 변환 |
| 음악 검색 결과 없음 | `200`, 빈 `tracks`와 재입력 안내 반환 |
| iTunes 장애 | `503 MUSIC_CATALOG_UNAVAILABLE` 반환 |
| 위치 컨텍스트 부분 실패 | 확보한 소스로 계속하고 `degraded_sources`에 기록. 모두 실패할 때만 `LOCATION_CONTEXT_UNAVAILABLE` 반환 |
| 추천 결과 형식 오류 | 내부 검증 후 1회로 제한한 재생성 또는 안전한 빈 결과 반환 |

무조건적인 재시도는 응답 시간과 외부 API 비용을 증가시킨다. 일시적인 네트워크 오류에만 제한적으로 적용하고, 입력 오류나 검색 결과 없음에는 재시도하지 않는다.

---

## 기대 효과와 트레이드오프

멀티스텝 구조를 적용하면 모델이 생성한 곡을 그대로 반환하지 않고 iTunes에서 실제 제공 여부를 확인할 수 있다. 입력 검증, 모델 처리, 음악 검색의 실패 지점도 구분할 수 있다.

반면 단계가 증가하면 전체 응답 시간이 길어지고 장애 지점이 늘어난다. 이를 관리하기 위해 단계별 지연 시간과 오류율을 기록하고, 품질 개선 효과가 없는 단계는 제거한다.

| 주요 병목 | 확인 지표 | 우선 대응 |
|---|---|---|
| LLM·VLM 응답 대기 | 단계별 p50·p95, 출력 토큰 | 출력 축소 후 모델 티어 비교 |
| 곡별 음악 조회 | 카탈로그 호출 수·지연 | 중복 질의 캐시와 호출 상한 |
| 위치 외부 API | 소스별 지연·부분 실패율 | 날씨·장소 병렬 조회와 격자 캐시 |
| 스키마 재생성 | 초기 검증 실패율·재시도율 | Structured Outputs 우선, 재시도 1회 상한 |

---

## 검증 계획

| 검증 항목 | 측정 방법 | 목표 |
|---|---|---|
| 전체 응답 시간 | 엔드포인트별 p50·p95 측정 | 미측정·MVP 통합 후 확정 |
| 실제 곡 조회 성공률 | 모델 후보 중 iTunes 조회 성공 비율 | 미측정 |
| 응답 스키마 준수율 | 필수 필드 검증 통과 비율 | 100% |
| 빈 결과 비율 | `tracks=[]` 응답 비율 | 미측정 |
| 단계별 실패율 | STT·VLM·모델·iTunes 오류 분리 집계 | 미측정 |
