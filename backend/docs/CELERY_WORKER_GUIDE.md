# Celery Worker Guide

FastAPI는 사진 분석, 대화 종료 후 처리, 원고 작성과 PDF 조판을 Celery에 맡깁니다. Redis는 작업을 전달하고 워커가 처리합니다. Beat는 미처리 세션을 다시 확인하는 예약 요청을 보냅니다.

## Start the Services

[`backend/.env.example`](../.env.example)을 `backend/.env`로 복사해 [연동에 필요한 설정](../../docs/validation.md#connected-development)을 채웁니다. Windows에서도 프로젝트의 Linux 컨테이너로 실행할 수 있습니다.

~~~sh
cd backend
docker compose up -d --build
docker compose ps
docker compose exec redis redis-cli ping
docker compose exec worker celery -A app.workers.celery_app inspect registered
docker compose exec worker celery -A app.workers.celery_app inspect ping
~~~

Redis의 `PONG`과 워커의 `pong`을 확인합니다. 호스트의 FastAPI는 기본적으로 `localhost:6379`, Compose 안의 워커와 Beat는 `redis:6379`를 사용합니다. 컨테이너가 읽는 `.env` 값을 바꾼 경우 관련 서비스를 다시 생성합니다. PDF용 Pango 라이브러리는 [Dockerfile](../Dockerfile)에 포함되어 있으며, 호스트에서 검증할 때는 [개발 검증](../../docs/validation.md#install-dependencies)의 시스템 의존성을 설치합니다. Celery의 Windows 지원 범위는 [공식 FAQ](https://docs.celeryq.dev/en/latest/faq.html#does-celery-support-windows)를 참고합니다.

## Tasks

| 등록 작업 | 시작 조건 |
| --- | --- |
| `process_session_completion` | 인터뷰 완료 후 산문 재구성과 사건 추출 |
| `consolidate_autobiography` | 사용자의 이야기 정리 요청 |
| `generate_sample_previews` | 원고 스타일 미리보기 요청 |
| `write_chapter` | 장별 집필 요청 |
| `finalize_manuscript` | 완성된 장의 통일성 윤문 요청 |
| `generate_manuscript_pdf` | 완성 원고의 PDF 요청 |
| `analyze_media_asset` | 사진 업로드 후 장면·텍스트 분석 |
| `reconcile_stale_sessions` | Celery Beat가 5분마다 미처리 세션 점검 |

[`tasks.py`](../app/workers/tasks.py) · [`celery_app.py`](../app/workers/celery_app.py) · [API와 상태 조회](API_ENDPOINTS.md#autobiographies)

## Verify Processing

개발 계정에서 인터뷰를 마친 뒤 산문이 나타나는지 확인합니다. 자서전 정리 요청은 [준비 기준](../app/autobiography/policy.py)에 따라 현재 완료 세션 50개부터 사용할 수 있습니다. 스타일 선택, 목차 확정, 장별 집필·검토와 최종 윤문을 거쳐 PDF 다운로드까지 확인할 수 있습니다. 목차 생성·선택은 API 요청에서 처리합니다.

자서전 작업의 `202`는 요청 수락 응답입니다. 완료 여부는 원고나 작업 상태 API에서 확인합니다. 인터뷰 완료와 사진 업로드는 DB 저장을 먼저 마치고 후처리 등록을 백그라운드에서 수행합니다.

## Failures and Retries

~~~sh
docker compose logs --tail 80 worker beat
~~~

- 큐 등록 재시도와 중복 등록 방지는 작업 종류별로 적용됩니다. 장 집필은 실패 시 최대 두 번 자동 재시도합니다. 세션 점검은 누락된 대화 후처리를 대상으로 합니다. [큐 등록](../app/workers/enqueue.py)
- 워커가 작업별로 사용하는 비동기 DB 연결 풀은 이벤트 루프를 닫기 전에 정리됩니다.
- Compose의 상태 검사와 재시작 정책은 프로세스와 워커 응답을 점검합니다. 작업이 완료됐는지는 앱 상태와 제한된 운영 로그에서 확인합니다. Redis 포트를 노출하는 기본 Compose는 로컬 개발용입니다.