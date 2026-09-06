## 설계 결론

머문음의 서비스 API는 Spring Backend와 AI Server 사이의 REST 방식으로 유지한다. AI Server가 호출하는 모델과 외부 API는 Provider Adapter로 분리한다.

현재 워크플로가 사용하는 도구는 코드에서 미리 정해져 있다. 모델이 실행 중에 새로운 도구를 발견하거나 선택해야 하는 구조가 아니므로 MVP에서 MCP를 도입하지 않는다.

MCP는 향후 외부 도구가 증가하고 모델이 사용자 요청에 따라 도구를 동적으로 선택해야 할 때 다시 검토한다.

---

## 외부 서비스 통합 구조

```mermaid
flowchart LR
    F[모바일 클라이언트] --> S[Spring Backend]
    S --> A[FastAPI AI Server]

    A --> W[추천 워크플로]
    W --> MP[Model Provider Adapter]
    W --> MU[Music Provider Adapter]
    W --> CP[Context Provider Adapter]

    MP --> L[LLM API]
    MP --> T[STT API]
    MP --> V[VLM API 또는 모델]

    MU --> I[iTunes API]

    CP --> O[Open-Meteo API]
    CP --> G[Google Places API]
```

Spring은 사용자 인증과 서비스 상태를 담당한다. AI Server는 모델 호출, 외부 데이터 조회와 추천 결과 정제를 담당한다.

---

## 외부 서비스 목록

| 서비스 | 적용 범위 | 호출 목적 | 주요 제약 |
|---|---|---|---|
| LLM Provider | V1~V3 | 추천 조건·순위·이유 생성 | 비용, 지연, 출력 형식 |
| STT Provider | V1 | 음성을 텍스트 초안으로 변환 | 오디오 형식, 최대 길이 |
| VLM Provider | V2 | 사진 적합성 판단과 풍경 분석 | 이미지 크기, 추론 비용 |
| iTunes API | V1~V3 | 실제 곡·미리듣기·스토어 정보 조회 | 검색 정확도, 외부 장애 |
| Open-Meteo·Google Places | V3 | 날씨와 주변 장소 조회 | 호출 제한, 위치 정보 |

외부 서비스의 응답을 그대로 클라이언트에 반환하지 않는다. Adapter에서 내부 데이터 형식으로 변환한 뒤 필수 필드를 검증한다.

---

## Provider Adapter 설계

```python
from typing import Protocol


class RecommendationModel(Protocol):
    async def create_conditions(self, context: dict) -> dict:
        ...

    async def rank_tracks(
        self,
        context: dict,
        tracks: list[dict],
    ) -> list[dict]:
        ...


class MusicProvider(Protocol):
    async def search_tracks(
        self,
        conditions: dict,
        limit: int,
    ) -> list[dict]:
        ...


class TranscriptionProvider(Protocol):
    async def transcribe(
        self,
        audio: bytes,
        mime_type: str,
    ) -> str:
        ...
```

워크플로는 구체적인 OpenAI, Gemini 또는 iTunes 클라이언트에 직접 의존하지 않고 내부 인터페이스에 의존한다.

공급자를 변경할 때 Adapter 구현과 환경 설정만 교체하고, 외부 REST API의 요청·응답 계약은 유지한다.

---

## 외부 호출 정책

| 항목 | 정책 |
|---|---|
| Timeout | 서비스별 연결·응답 제한 시간을 설정 |
| Retry | 타임아웃·일시적 서버 오류에만 제한적으로 적용 |
| Rate Limit | 공급자 제한과 내부 최대 동시 요청 수를 함께 적용 |
| Cache | 날씨·장소·반복 음악 조회처럼 재사용 가능한 결과에 적용 |
| Fallback | 대체 공급자 또는 사용자 안내 응답을 기능별로 정의 |

입력 오류, 지원하지 않는 파일과 검색 결과 없음에는 재시도하지 않는다. 모델 호출 재시도는 중복 비용이 발생하므로 횟수를 제한하고 동일한 `request_id`로 추적한다.

---

## 오류 변환

외부 서비스마다 다른 오류를 내부 공통 오류로 변환한다.

```json
{
  "code": "SERVICE_UNAVAILABLE",
  "message": "추천 서비스를 일시적으로 사용할 수 없습니다.",
  "details": {
    "reason": "MUSIC_CATALOG_UNAVAILABLE"
  }
}
```

| 외부 오류 | 내부 오류 |
|---|---|
| LLM 호출 실패 | `RECOMMENDATION_MODEL_UNAVAILABLE` |
| STT 호출 실패 | `TRANSCRIPTION_SERVICE_UNAVAILABLE` |
| VLM 호출 실패 | `VLM_UNAVAILABLE` |
| iTunes 호출 실패 | `MUSIC_CATALOG_UNAVAILABLE` |
| 위치 컨텍스트 조회 실패 | `LOCATION_CONTEXT_UNAVAILABLE` |

사용자 응답에는 내부 스택, API 키, 공급자 원문 오류와 프롬프트를 포함하지 않는다.

---

## 인증과 데이터 보호

- 외부 API 키는 환경변수 또는 배포 환경의 Secret으로 관리한다.
- `.env`, 문서, 로그와 Git 저장소에 실제 키를 기록하지 않는다.
- 원본 음성·이미지·정확한 좌표는 기능 처리에 필요한 범위에서만 사용한다.
- 로그에는 원본 입력 대신 `request_id`, 처리 시간과 오류 유형을 기록한다.
- Spring과 AI Server 사이의 인증 방식은 배포 구조가 확정된 후 명세한다.

---

## 비용 관리

| 비용 항목 | 기록 값 |
|---|---|
| LLM·VLM | 모델명, 입력·출력 토큰, 호출 횟수 |
| STT | 오디오 길이, 요청 횟수 |
| Google Places | 호출 횟수, 반경 확장 호출 횟수 |
| 음악 검색 | 요청 횟수, 캐시 적중률 |
| 전체 요청 | 기능별 평균·p95 비용 |

사진과 위치 추천은 텍스트 추천보다 외부 호출 수가 많다. 입력 검증을 먼저 수행하고, 추천 불가능한 요청은 후속 호출 전에 종료한다.

---

## MCP 도입 판단

### 현재 도입하지 않는 이유

- 호출할 도구가 코드에 고정되어 있다.
- Spring과 AI Server의 계약은 REST로 충분하다.
- 내부 함수 호출보다 MCP를 사용하면 구성 요소와 장애 지점이 증가한다.
- 서비스 사용자가 임의의 도구를 연결하는 기능이 없다.
- Provider Adapter만으로 공급자 교체가 가능하다.

### 재검토 조건

MCP는 모델이 여러 검색·예약·재생 도구 중 필요한 기능을 동적으로 선택하거나, 여러 팀이 공통 도구 서버를 공유해야 할 때 검토한다.

도입할 경우 도구별 권한, 요청 스키마, 허용 사용자, 호출 비용과 감사 로그를 먼저 설계한다.

---

## 기대 효과와 트레이드오프

REST와 Adapter 구조는 현재 팀 규모에서 구현과 장애 추적이 단순하다. 외부 API 변경도 Adapter 내부로 제한할 수 있다.

반면 새로운 도구를 추가할 때 Adapter 코드를 직접 구현해야 한다. 도구 수가 크게 증가하면 MCP가 중복 구현을 줄일 수 있으므로 확장 시점에 다시 비교한다.