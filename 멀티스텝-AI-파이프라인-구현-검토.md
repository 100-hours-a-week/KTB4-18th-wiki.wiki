## 설계 결론

**V1의 목표는 한 사용자의 텍스트 또는 확인된 음성 전사문을 받아, 실제 곡과 미리듣기 정보를 포함한 추천 응답을 끝까지 반환하는 것이다.** 이를 위해 추천 조건 생성 → 후보 확보 → iTunes 검증 → 최종 응답 생성의 네 단계를 요청 단위의 작은 LangGraph로 실행한다.

V1은 선형 흐름이지만 V2의 사진 검증과 V3의 위치 컨텍스트가 같은 추천 단계 앞에 추가될 계획이므로 처음부터 실행 상태와 단계 경계를 고정한다. 이후 버전에서는 기존 추천 그래프를 다시 작성하지 않고 입력별 전처리와 조건 분기만 확장할 수 있다. LangGraph에는 흐름과 상태 전달만 두고, 모델·검색·외부 API 처리는 독립된 `async` 함수와 Provider Adapter가 담당한다.

LangGraph가 런타임 타입 검증이나 장애 복구를 자동으로 제공하는 것은 아니다. Pydantic 검증, 예외 변환과 재시도 정책은 각 경계에서 별도로 구현한다. ((영속 checkpointer는 요청 중단 후 재개 요구가 확인될 때 추가한다. LangChain은 모델 공급자를 반복 교체하는 과정에서 공통 호출 추상화가 실제 코드를 줄일 때만 도입한다.))

---

## 전체 파이프라인

```mermaid
flowchart LR
    T[텍스트 입력 · V1] --> TV[메시지 검증]
    S[음성 입력 · V1] --> STT[STT 처리]
    STT --> UC[사용자 확인·수정]
    UC --> TV

    I[사진 입력 · V2] --> IV[이미지 검증]
    IV --> VLM[VLM 풍경 분석]

    L[위치 입력 · V3] --> LV[좌표 검증]
    LV --> LC[날씨·주변 장소 조회]

    subgraph RG[공통 추천 그래프 · V1부터]
        C[1. 추천 조건 생성]
        Q[2. 후보 확보<br/>기본 검색 또는 선택적 RAG]
        M[3. iTunes 곡·preview_url 검증]
        O[4. 검증된 곡의 순위·이유 생성<br/>응답 스키마 검증]
        C --> Q --> M --> O
    end

    TV --> C
    VLM --> C
    LC --> C
    O --> API[추천 결과 반환]
```

Spring Backend가 V1 추천 API에 전달하는 핵심 입력은 `message: string`이다. 음성도 STT 결과를 사용자가 확인·수정해 전송하면 같은 문자열 입력으로 합류한다. 후보 확보 방식에 RAG를 추가하더라도 최종 곡 제목·아티스트·`track_id`·`preview_url`은 iTunes 조회 결과만 사용한다. ((`preview_url`이 없는 곡은 1주차 응답 계약에 따라 `null`을 허용한다.))

---

## 입력 유형별 처리 흐름

| 입력 | 제품 범위 | 처리 흐름 | 사용자 확인 |
|---|---|---|---|
| 텍스트 | V1 | 메시지 검증 → 공통 추천 그래프 | 전송 버튼 |
| 음성 | V1 | 오디오 검증 → STT → 전사문 표시 → 공통 추천 그래프 | 전사문 수정·전송 |
| 사진 | V2 | 이미지 검증 → 풍경 분석 → 공통 추천 그래프 | 카메라 권한 허용, 촬영 결과 확인 |
| 위치 | V3 | 좌표 검증 → 날씨·장소 조회 → 공통 추천 그래프 | 위치 권한 허용 |

음성 전사 결과는 잘못 인식될 수 있으므로 바로 추천에 사용하지 않는다. 사용자가 전사문을 확인하고 전송한 이후에만 추천 파이프라인을 실행한다.

---

## 주요 모듈

| 도구·모듈 | 적용 상태 | 역할과 선택 이유 |
|---|---|---|
| FastAPI Router·Pydantic | V1 사용 | 요청·응답 계약을 검증하고 HTTP 경계를 유지 |
| ((LangGraph)) | ((V1 사용)) | ((네 추천 단계의 상태와 실행 순서를 고정하고 V2·V3 입력 분기 확장)) |
| ((LangChain)) | ((조건부)) | ((다중 LLM 호출 추상화가 필요할 때 검토. LangGraph 실행에 필수는 아님)) |
| ((Candidate Provider)) | ((V1 사용)) | ((기본 후보 생성과 선택적 RAG를 같은 내부 계약으로 연결)) |
| Model Provider | V1 사용 | 추천 조건·순위·이유 생성과 공급자별 호출 형식 분리 |
| Music Provider | V1 사용 | iTunes 검색·lookup 결과를 내부 곡 형식으로 정규화 |
| STT·VLM·Context Provider | 버전별 사용 | 음성 전사, V2 사진 분석, V3 날씨·장소 조회를 추천 그래프와 분리 |

외부 모델과 API는 Adapter를 통해 호출한다. 공급자가 변경되어도 추천 워크플로와 API 응답 형식은 유지한다.

---

## 모듈 간 데이터

V1의 그래프 상태는 추천에 필요한 값만 전달한다.

```json
{
  "request_id": "7af45f58-b076-4c4c-91c8-aca7c7088232",
  "message": "노을에 어울리는 음악을 추천해 줘.",
  "conditions": {
    "mood": ["warm", "calm"],
    "genres": ["ballad", "indie"]
  },
  (("track_candidates": [],))
  (("verified_tracks": []))
}
```

V2·V3에서는 `message` 계약을 억지로 확장하지 않고, 전처리 결과인 `scene` 또는 `place_context`를 상태에 추가할 수 있도록 고려한다. 정확한 좌표나 원본 이미지는 추천 생성 모델에 그대로 전달하지 않는다.

`track_candidates`는 모델 또는 선택적 RAG가 확보한 후보이고, `verified_tracks`는 iTunes에서 실제 곡과 `preview_url`을 확인한 결과다. TypedDict와 같은 상태 타입 선언은 데이터 구조를 설명할 뿐 런타임 검증을 대신하지 않으므로, 외부 입력·모델 출력·최종 응답은 별도로 검증한다.

---

## ((구현 구조))

```python
from typing import NotRequired, TypedDict

from langgraph.graph import END, START, StateGraph


class RecommendationState(TypedDict):
    request_id: str
    message: str
    conditions: NotRequired[dict]
    track_candidates: NotRequired[list[dict]]
    verified_tracks: NotRequired[list[dict]]
    response: NotRequired[RecommendationResponse]


async def create_conditions(state: RecommendationState):
    conditions = await model_provider.create_conditions(state["message"])
    return {"conditions": validate_conditions(conditions)}


async def retrieve_candidates(state: RecommendationState):
    # Candidate Provider 구현은 기본 검색 또는 선택적 RAG가 될 수 있다.
    candidates = await candidate_provider.retrieve(state["conditions"])
    return {"track_candidates": candidates}


async def verify_tracks(state: RecommendationState):
    tracks = await music_provider.resolve_tracks(state["track_candidates"])
    return {"verified_tracks": tracks}


async def compose_response(state: RecommendationState):
    ranked_tracks = await model_provider.rank_tracks(
        message=state["message"],
        conditions=state["conditions"],
        tracks=state["verified_tracks"],
    )
    payload = {
        "message": build_result_message(ranked_tracks),
        "tracks": normalize_tracks(ranked_tracks),
    }
    return {"response": RecommendationResponse.model_validate(payload)}


builder = StateGraph(RecommendationState)

builder.add_node("create_conditions", create_conditions)
builder.add_node("retrieve_candidates", retrieve_candidates)
builder.add_node("verify_tracks", verify_tracks)
builder.add_node("compose_response", compose_response)

builder.add_edge(START, "create_conditions")
builder.add_edge("create_conditions", "retrieve_candidates")
builder.add_edge("retrieve_candidates", "verify_tracks")
builder.add_edge("verify_tracks", "compose_response")
builder.add_edge("compose_response", END)

recommend_graph = builder.compile()


async def recommend(request_id: str, message: str) -> RecommendationResponse:
    result = await recommend_graph.ainvoke({
        "request_id": request_id,
        "message": message,
    })
    return result["response"]
```

V1에서는 위 네 노드를 선형으로 실행한다. V2·V3에서는 이미지·좌표 검증과 컨텍스트 수집을 앞단에 추가하고, 후보 부족 처리처럼 제품 정책이 확정된 경우에만 조건부 경로를 추가한다. 그래프 실행 실패는 기본 예외를 API 경계까지 전달하므로 아래 오류 계약으로 직접 변환해야 한다.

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
| STT·VLM 실패 | `503`, `code=SERVICE_UNAVAILABLE`, `details.reason=TRANSCRIPTION_SERVICE_UNAVAILABLE` 또는 `MODEL_UNAVAILABLE`로 변환 |
| 음악 검색 결과 없음 | `200`, 빈 `tracks`와 재입력 안내 반환 |
| iTunes 장애 | `503`, `code=SERVICE_UNAVAILABLE`, `details.reason=MUSIC_CATALOG_UNAVAILABLE` 반환 |
| ((위치 컨텍스트 부분 실패)) | ((확보한 소스로 계속하고 `degraded_sources`에 기록. 모두 실패할 때만 `503`, `code=SERVICE_UNAVAILABLE`, `details.reason=LOCATION_CONTEXT_UNAVAILABLE` 반환)) |
| ((추천 결과 형식 오류)) | ((내부 검증 후 1회로 제한한 재생성. 계속 실패하면 `503`, `code=SERVICE_UNAVAILABLE`, `details.reason=MODEL_UNAVAILABLE` 반환. 정상적인 빈 결과로 숨기지 않음)) |

무조건적인 재시도는 응답 시간과 외부 API 비용을 증가시킨다. 일시적인 네트워크 오류에만 제한적으로 적용하고, 입력 오류나 검색 결과 없음에는 재시도하지 않는다.

---

## 기대 효과와 트레이드오프

멀티스텝 구조를 적용하면 모델이나 ((RAG가 만든 후보))를 그대로 반환하지 않고 iTunes에서 실제 곡과 미리듣기 제공 여부를 확인할 수 있다. ((V1에서 검증한 후보·곡·응답 경계는 V2·V3에서도 그대로 사용한다. LangGraph의 실행 상태를 기준으로 단계별 지연과 실패 위치도 같은 이름으로 기록할 수 있다.))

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
| iTunes 검색 성공률 | 정규화한 곡 ID를 찾은 추천 수 / 전체 추천 수 | 95% 이상 |
| 최초 JSON Schema 준수율 | 재시도 전 스키마 통과 응답 / 전체 응답 | 99% 이상 |
| 최종 응답 스키마 준수율 | 검증을 통과한 응답 / 정상 응답 | 100% |
| 빈 결과 비율 | `tracks=[]` 응답 비율 | 미측정 |
| 미리듣기 제공률 | 정상 응답 중 `preview_url`이 하나 이상 있는 응답 비율 | 미측정·MVP 통합 후 확정 |
| 단계별 실패율 | STT·VLM·모델·iTunes 오류 분리 집계 | 미측정 |
