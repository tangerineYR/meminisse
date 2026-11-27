# Development Validation

CI는 Python 3.12와 Node.js 24를 사용합니다. 설치·실행 명령은 저장소 루트를 기준으로 하며, API와 워커는 `backend/`의 `.env`를 읽습니다.

## Install Dependencies

**Windows PowerShell**

~~~powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r backend/requirements/dev.txt
~~~

**Bash**

~~~sh
python3.12 -m venv .venv
.venv/bin/python -m pip install -r backend/requirements/dev.txt
~~~

WeasyPrint에는 운영체제의 Pango 라이브러리가 필요합니다. Ubuntu CI는 `libpango-1.0-0`, `libpangoft2-1.0-0`를 설치합니다. Windows에서 조판 워커를 띄울 때는 시스템 라이브러리가 포함된 저장소 Docker 이미지를 사용합니다. 호스트에서 PDF 테스트를 실행할 경우 [WeasyPrint 설치 안내](https://doc.courtbouillon.org/weasyprint/stable/first_steps.html#installation)의 운영체제별 절차를 따릅니다.

## Mock Mode

인메모리 게이트웨이로 API를 실행하면 `/health`와 `/docs`를 DB 없이 확인할 수 있습니다.

~~~powershell
cd backend
$env:GATEWAY_BACKEND = "mock"
..\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000
~~~

~~~sh
cd backend
GATEWAY_BACKEND=mock ../.venv/bin/python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
~~~

로컬 확인 주소는 `http://127.0.0.1:8000`입니다. 인메모리 모드는 DB와 객체 저장소를 대체합니다. 앱의 회원가입·로그인, 인터뷰 생성과 사진 분석에는 해당 외부 서비스 설정이 필요합니다. 테스트는 외부 호출을 대체합니다.

## Connected Development

1. [`backend/.env.example`](../backend/.env.example)을 `backend/.env`로 복사하고 `GATEWAY_BACKEND=postgres`, DB 주소, Supabase Auth, S3와 Upstage 설정을 채웁니다. 사진 분석은 [Azure Vision 설정](../backend/docs/AZURE_VISION_SETUP.md)을 따릅니다. 신규 개발 DB를 기준으로 실행합니다. 기존 데이터가 있는 환경은 [보안·마이그레이션 문서](architecture/security.md)의 017 절차를 확인합니다.
2. `backend/`에서 아래와 같이 스키마를 올리고 Redis·워커·Beat를 실행합니다. Docker Compose에는 DB와 Next.js 서비스가 들어 있지 않습니다. [워커 안내](../backend/docs/CELERY_WORKER_GUIDE.md)
3. 같은 디렉터리에서 프로세스 환경의 `GATEWAY_BACKEND`와 `.env`를 확인한 뒤 FastAPI를 실행합니다. `mock`을 지정했던 셸에서는 환경변수를 제거하거나 `postgres`로 바꿉니다.
4. 별도 터미널에서 `frontend/`로 이동하고 [`.env.example`](../frontend/.env.example)을 `.env.local`로 복사합니다. `API_BASE_URL=http://127.0.0.1:8000`, `APP_ORIGIN=http://localhost:3000`을 사용하고 `npm ci`, `npm run dev`를 실행합니다. 브라우저는 `http://localhost:3000`에서 엽니다.

**Windows PowerShell — `backend/`**

~~~powershell
..\.venv\Scripts\python.exe -m alembic upgrade head
docker compose up -d --build
..\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000
~~~

**Bash — `backend/`**

~~~sh
../.venv/bin/python -m alembic upgrade head
docker compose up -d --build
../.venv/bin/python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
~~~

환경 설정과 의존성 설치를 마친 Windows에서는 루트의 [`start-dev.bat`](../start-dev.bat)이 Docker Compose, FastAPI, Next.js를 시작합니다. DB 마이그레이션을 먼저 적용합니다.

## Automated Checks

**Windows PowerShell — `backend/`**

~~~powershell
$env:GATEWAY_BACKEND = "mock"
$env:AUTOBIOGRAPHY_LLM_PROVIDER = "solar"
..\.venv\Scripts\python.exe -m pytest tests -q
~~~

**Bash — `backend/`**

~~~sh
GATEWAY_BACKEND=mock AUTOBIOGRAPHY_LLM_PROVIDER=solar ../.venv/bin/python -m pytest tests -q
~~~

**`frontend/`**

~~~sh
npm ci
npm run lint
npm run typecheck
npm test
npm run build
~~~

백엔드 테스트는 데이터 흐름과 주요 분기, 프런트엔드 테스트는 세션 중계와 원고 처리 상태를 확인합니다. 빌드에 쓰는 폰트는 저장소에 포함되어 있습니다. 실제 외부 서비스와 운영 스키마에 대한 검증은 별도의 환경에서 진행합니다. [CI 워크플로](../.github/workflows/ci.yml)

## OpenAPI and Types

백엔드 스키마를 변경했으면 `backend/`에서 `python -m scripts.export_openapi`를 가상환경의 Python으로 실행합니다. 다음으로 `frontend/`에서 `npm run generate:types`를 실행합니다. `frontend/src/generated/openapi.json`과 `frontend/src/generated/api-types.ts`를 함께 검토합니다. CI는 같은 절차로 생성한 파일을 비교합니다.