## 설계 결론

**MVP는 관리형 OpenAI LLM과 iTunes Search API를 Provider Adapter로 연결하고, Spring Backend와 AI Server 사이는 기존 REST 계약을 유지한다.** GPU를 직접 운영하는 자체 모델은 현재 트래픽과 품질 기준을 측정한 뒤 비교하며, MCP는 고정된 소수 도구를 한 AI Server가 호출하는 현재 범위에는 도입하지 않는다.

이 판단은 1주차 2번의 모델 비교와 단계 6 설계 과제 3번을 연결한다. `gpt-5.6-luna`를 MVP 기준선으로 사용하고, Gemini와 Claude는 동일 평가셋으로 품질·지연·비용을 비교하는 후보로 유지한다. 비교 후보는 검증된 장애 대체 수단이 아니므로 자동 fallback으로 연결하지 않는다.

Spring의 일반 음악 검색과 AI 추천의 곡 검증은 목적이 다르므로 각 서비스의 Music Provider가 iTunes를 직접 호출한다. 두 구현은 공통 카탈로그 계약을 따르며, 별도 음악 카탈로그 서비스와 공유 캐시는 중복 호출량이 운영 한도에 영향을 줄 때 도입한다.

---

## 외부 서비스 통합 구조

```mermaid
flowchart LR
    F[모바일 클라이언트] --> S[Spring Backend]
    S --> SM[Spring Music Provider<br/>일반 음악 검색]
    S --> A[FastAPI AI Server]

    A --> W[LangGraph 추천 워크플로]
    A --> TP[Transcription Provider]
    W --> MP[Model Provider Adapter]
    W --> AM[AI Music Provider<br/>추천 후보 검증]
    W --> WP[Weather Provider]
    W --> PP[Places Provider]

    MP --> L[LLM API]
    MP --> V[VLM API 또는 모델]
    TP --> T[STT API]

    SM --> I[iTunes API]
    AM --> I
    SM -. 공통 카탈로그 계약 .-> P[조회·정규화 정책]
    AM -. 공통 카탈로그 계약 .-> P
    SM -. 실측 후 .-> C[(Shared Cache)]
    AM -. 실측 후 .-> C

    WP --> O[Open-Meteo API]
    PP --> G[Google Places API]

    S --> DB[(Spring 서비스 DB)]
    A --> RDB[(AI RAG Store)]
```

두 Music Provider는 `country=KR`, 곡 단위 검색, `track_id` 문자열 변환, `preview_url` nullable 규칙을 공통 계약으로 관리한다. Java와 Python 구현을 억지로 공유하지 않고 같은 계약 예제로 결과를 검증한다. 중복 정책 변경이 잦아지거나 별도 배포가 필요해질 때만 음악 카탈로그 게이트웨이를 검토한다.

| 데이터 | 소유·저장 위치 | 판단 근거 |
|---|---|---|
| 사용자·((즐겨찾기))·((추천 이력))·`track_id` | Spring 서비스 DB | 서비스 트랜잭션과 사용자 권한의 기준 데이터 |
| RAG 문서·분위기 태그·임베딩·출처 | AI RAG Store | 검색 인덱스의 생성·갱신·평가를 AI가 담당 |
| iTunes 검색·lookup 메타데이터 | 기본은 저장하지 않음, 필요 시 Shared Cache | 양쪽의 중복 호출률과 외부 호출 한도를 측정한 뒤 결정 |
| iTunes 전체 카탈로그·미리듣기 음원 | 저장하지 않음 | 원본 소유자가 아니며, 필요한 곡 정보와 `preview_url`만 요청 시 조회 |

AI RAG Store는 별도의 DB 서버를 뜻하지 않는다. 초기에는 선택한 벡터 저장 방식 안에서 관리하고, 서비스 DB와 검색 데이터의 소유권만 분리한다.

---

## 외부 서비스 목록

| 서비스 | 적용 범위 | 호출 목적 | 선택 상태·주요 제약 |
|---|---|---|---|
| OpenAI LLM Provider | V1~V3 | 추천 조건·순위·이유 생성 | MVP 기준선 `gpt-5.6-luna`, 품질 미달 시 `gpt-5.6-terra` 비교 |
| Google Gemini Provider | 비교·V2 | 동일 추천 작업과 멀티모달 비교 | Flash-Lite·Flash 비교군. 운영 미채택 |
| Anthropic Claude Provider | 비교 | 동일 추천 작업의 정성·품질 비교 | Haiku·Sonnet 비교군. 운영 미채택, 자동 fallback 아님 |
| STT Provider | V1 | 음성을 텍스트 초안으로 변환 | 미확정. 오디오 형식·30초 제한 검증 |
| VLM Provider | V2 | 사진 적합성 판단과 풍경 분석 | 미확정. 이미지 크기, 품질, 추론 비용 비교 |
| iTunes Search API | V1~V3 | 실제 곡·미리듣기·스토어 정보 조회 | MVP 기본. 한국 스토어 검색 성공률 측정 |
| Open-Meteo·Google Places | V3 | 날씨와 주변 장소 조회 | V3 설계. 호출 제한, 부분 장애, 위치 정보 최소화 |

모델 ID·단가·통과 기준은 1주차 2번 문서를 단일 기준으로 사용한다. 1주차가 **어떤 모델을 선택할지** 평가한다면, 이 문서는 **선택한 API를 어떻게 격리하고 운영할지** 정의한다. 외부 응답은 Adapter에서 내부 형식으로 변환하고 필수 필드를 검증한 뒤 사용한다.

---

## Provider Adapter 설계

```python
from typing import Protocol


class RecommendationModel(Protocol):
    async def create_conditions(self, message: str) -> dict:
        ...

    async def rank_tracks(
        self,
        *,
        message: str,
        conditions: dict,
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

    async def resolve_tracks(
        self,
        candidates: list[dict],
    ) -> list[dict]:
        """iTunes에서 실제 곡과 preview_url을 확인한다."""
        ...


class TranscriptionProvider(Protocol):
    async def transcribe(
        self,
        audio: bytes,
        mime_type: str,
    ) -> str:
        ...


class WeatherProvider(Protocol):
    async def get_weather(
        self,
        latitude: float,
        longitude: float,
    ) -> dict:
        ...


class PlacesProvider(Protocol):
    async def get_places(
        self,
        latitude: float,
        longitude: float,
    ) -> dict:
        ...
```

워크플로는 구체적인 OpenAI·Gemini·Claude·iTunes 클라이언트 대신 내부 인터페이스에 의존한다. 공급자를 바꿀 때 Adapter 구현과 환경 설정을 교체하며, 1주차의 REST 응답 계약은 유지한다. Weather와 Places는 일부 소스만 실패해도 위치 추천을 계속할 수 있도록 별도 Provider로 둔다.

---

## 외부 호출 정책

| 항목 | 정책 |
|---|---|
| Timeout | 전체 요청 시간 예산 안에서 Provider별 제한 시간을 두고, 필수 결과가 실패하면 후속 호출을 중단 |
| Retry | 타임아웃·`429`·일시적 `5xx`만 최대 1회 재시도하고 `Retry-After`가 있으면 준수 |
| Rate Limit | Provider별 동시 호출 상한과 요청당 외부 호출 상한을 두고 실제 계정 한도에 맞춰 설정 |
| Cache | 곡 메타데이터·날씨·장소만 후보. 키에는 정규화 질의·국가·entity 또는 `track_id`를 포함 |
| Fallback | 동일 계약과 평가 기준을 통과한 공급자만 사용. 없으면 1주차 오류 계약 또는 부분 결과 정책 적용 |

입력 오류, 지원하지 않는 파일과 검색 결과 없음에는 재시도하지 않는다. 전송 실패 재시도와 모델 출력 형식 오류의 1회 재생성은 구분해 기록하고, 모든 외부 호출은 같은 `request_id`로 추적한다. Shared Cache는 양쪽의 동일 조회 비율이나 호출 한도 소진 위험이 확인된 경우에만 추가하며 `preview_url`이 가리키는 음원 파일은 캐시하지 않는다.

---

## 오류 변환

외부 서비스마다 다른 오류를 내부 공통 오류로 변환한다.

```json
{
  "code": "SERVICE_UNAVAILABLE",
  "message": "일시적으로 AI 기능을 사용할 수 없습니다.",
  "details": {
    "reason": "MUSIC_CATALOG_UNAVAILABLE"
  }
}
```

| 외부 오류 | HTTP | `code` | `details.reason` |
|---|---:|---|---|
| LLM·VLM 호출 실패 | 503 | `SERVICE_UNAVAILABLE` | `MODEL_UNAVAILABLE` |
| STT 호출 실패 | 503 | `SERVICE_UNAVAILABLE` | `TRANSCRIPTION_SERVICE_UNAVAILABLE` |
| iTunes 호출 실패 | 503 | `SERVICE_UNAVAILABLE` | `MUSIC_CATALOG_UNAVAILABLE` |
| 날씨·장소가 모두 실패 | 503 | `SERVICE_UNAVAILABLE` | `LOCATION_CONTEXT_UNAVAILABLE` |

사용자 응답에는 내부 스택, API 키, 공급자 원문 오류와 프롬프트를 포함하지 않는다.

---

## 인증과 데이터 보호

- 외부 API 키는 환경변수 또는 배포 환경의 Secret으로 관리한다.
- `.env`, 문서, 로그와 Git 저장소에 실제 키를 기록하지 않는다.
- 원본 음성·이미지·정확한 좌표는 기능 처리에 필요한 범위에서만 사용한다.
- 로그에는 원본 입력 대신 `request_id`, 처리 시간과 오류 유형을 기록한다.
- Spring과 AI Server 사이의 인증 방식은 배포 구조가 확정된 후 명세한다.

---

## 관리형 API와 자체 모델 비교

| 기준 | 관리형 모델 API | 자체 모델 서빙 | MVP 판단 |
|---|---|---|---|
| 초기 비용 | 사용량 기반 과금, GPU 구축 불필요 | GPU 확보·배포 환경 구축 필요 | 관리형 API |
| 운영 비용 | 호출량 증가에 비례 | 유휴 시간을 포함한 GPU 고정비와 운영 인력 필요 | 실제 요청량 확보 후 비교 |
| 성능·지연 | 외부 네트워크와 공급자 상태 영향 | 모델 크기·GPU·대기열을 직접 최적화 | ((1주차 평가의 p95 기준으로 API 측정)) |
| 호출 제한·확장 | 공급자 rate limit과 정책에 의존 | 확보한 GPU 처리량에 의존 | ((계정 한도와 예상 동시 요청을 배포 전 확인)) |
| 데이터 보호 | 입력 최소화와 공급자별 보존 정책 확인 | 저장·접근·삭제와 침해 대응을 팀이 책임 | ((운영용 유료 API 정책 기준 적용)) |
| 모델 제어 | 모델·버전·기능 범위가 공급자에 종속 | 가중치·양자화·배포 버전 제어 가능 | ((품질·비용 개선이 입증된다면 재검토 필요?)) |

| 비용 항목 | 기록 값 |
|---|---|
| LLM·VLM | 모델명, 입력·출력 토큰, 호출 횟수 |
| STT | 오디오 길이, 요청 횟수 |
| Google Places | 호출 횟수, 반경 확장 호출 횟수 |
| 음악 검색 | 요청 횟수, 캐시 적중률 |
| 전체 요청 | 기능별 평균·p95 비용 |

사진과 위치 추천은 텍스트보다 외부 호출 수가 많으므로 입력 검증에서 실패하면 후속 호출을 종료한다. 모델별 단가와 후보 목록은 1주차 2번 문서를 중복 작성하지 않고 참조한다. 자체 서빙은 동일 평가셋의 품질과 p95 지연을 통과한 뒤, API 호출 총비용과 GPU 유휴 비용·운영 시간을 포함한 월 총비용으로 비교한다.

---

## MCP 도입 판단

### 현재 도입하지 않는 이유

현재는 한 AI Server가 미리 정한 모델·음악·컨텍스트 Provider를 호출하며, Spring과의 외부 경계도 REST 하나다. 이 범위에서는 Provider Adapter가 요청 스키마, 오류 변환과 공급자 교체 요구를 충족한다. MCP 서버·클라이언트와 별도 권한 정책을 추가해도 공유하거나 탐색할 도구가 없어 운영 지점만 늘어난다.

### 재검토 조건

MCP는 여러 실행 환경이나 팀이 같은 도구를 검색·호출해야 하거나, 모델이 권한 범위 안에서 다양한 도구를 선택하는 요구가 생길 때 검토한다.

도입할 경우 도구별 권한, 요청 스키마, 허용 사용자, 호출 비용과 감사 로그를 먼저 설계한다.

---

## 기대 효과와 트레이드오프

REST와 Adapter 구조는 V1의 외부 호출 경계와 책임을 적은 구성 요소로 고정한다. 모델 변경은 Model Provider, iTunes 변경은 Music Provider에 제한되고 Spring·AI의 응답 계약은 유지된다.

새 도구는 내부 Provider 계약과 공통 오류·호출 정책을 통과한 뒤 추가한다. 여러 서비스에서 같은 도구 구현을 반복하게 되면 MCP 또는 전용 게이트웨이의 운영 비용과 중복 감소 효과를 다시 비교한다.
