# Domain Boundaries

| 영역 | 담당 코드 |
| --- | --- |
| 백엔드 API | [`backend/app/api/v1/`](../../backend/app/api/v1/)의 라우터와 [`schemas/`](../../backend/app/schemas/)의 요청·응답 계약 |
| 인터뷰·사건·미디어 | [`services/`](../../backend/app/services/)의 세션 관리, 산문 재구성·사건 추출, 사진 분석 |
| 프롬프트 | [`agents/prompts/`](../../backend/app/agents/prompts/)의 인터뷰, 추출, 안전 응답, 집필, 검증과 맞춤화 |
| 원고 | [`autobiography/`](../../backend/app/autobiography/)의 사건 정리, 검색, 목차, 집필, 원문 검토와 PDF |
| 프런트엔드 | [`features/interview/`](../../frontend/src/features/interview/)와 [`features/autobiography/`](../../frontend/src/features/autobiography/)의 API 호출, 상태 관리, 화면 구성 |

`autobiography_service.py`와 `prompts`의 공용 진입점은 내부 구현을 가져다 씁니다. 테스트에서 특정 기능을 바꿀 때는 구현 모듈을 대상으로 지정합니다.

## Source Verification

대화 종료 후 산문을 재구성한 뒤 `solar-mini`가 원문과 어긋나는 문장을 표시합니다. `solar-pro3`가 해당 문장에 원문 근거가 있는지 다시 확인합니다. 문제가 남은 부분을 최대 두 번 수정하고, 여전히 통과하지 못하면 산문과 검토 표시를 저장한 채 사건 추출을 보류합니다. 사용자가 [이야기 API](../../backend/docs/API_ENDPOINTS.md#media-and-stories)에서 산문을 고칠 수 있습니다. [대화 후처리](../../backend/app/services/event_extraction_service.py)

장 집필에서는 원고의 인물·장소·시점을 다시 추출해 검색된 사건 기록과 비교합니다. 장소 별칭을 정규화하고, 출생년도가 있으면 나이 표현을 연도로 환산해 비교합니다. 사건의 요약 필드에서 찾지 못한 내용은 사건 원문에서도 확인합니다. 대조 필드가 없는 수량은 미검증 항목에 집계합니다. 장의 문장별 근거 검토는 별도 단계이며, 이 단계의 2차 판정은 기본값 `solar-mini`를 사용합니다. [집필 검토 코드](../../backend/app/autobiography/verification.py) · [평가 방법](../../backend/evals/README.md#groundedness-gate)

## Workspace State

[`policy.py`](../../backend/app/autobiography/policy.py)의 준비 기준을 자서전 API에 포함하고 프런트엔드가 응답을 사용합니다. 원고 화면은 일정 간격으로 작업 상태를 조회하고, 완료 또는 버전 변경을 확인하면 필요한 데이터를 다시 불러옵니다. PDF 재생성 여부는 객체의 버전으로 판단합니다.

인터뷰 기능은 대화 상태와 입력창을 관리합니다. 대화창은 열릴 때마다 초기화되며 포커스와 키보드 이동을 관리합니다. 모션 감소 설정에서는 이동 애니메이션을 줄입니다.

## API Contract

도메인 타입은 [생성된 OpenAPI 타입](../../frontend/src/generated/api-types.ts)을 사용합니다. 백엔드가 자유 형식 JSON으로 반환하는 목차와 검증 보고서 등은 화면에서 사용하는 필드를 프런트엔드 타입으로 구체화합니다. [타입 갱신 절차](../validation.md#openapi-and-types)