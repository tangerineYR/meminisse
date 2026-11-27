<div align="center">

# Meminisse

### Conversational AI Autobiography Platform

**짧은 기억에서부터 대화를 시작합니다. 답변에 맞는 꼬리질문으로 사건의 맥락을 듣고, 사용자가 들려준 이야기와 사진을 자서전 원고로 엮습니다.**

[![CI](https://github.com/tangerineYR/meminisse/actions/workflows/ci.yml/badge.svg)](https://github.com/tangerineYR/meminisse/actions/workflows/ci.yml)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-Async_Jobs-37814A?logo=celery&logoColor=white)

![Upstage Solar](https://img.shields.io/badge/Upstage_Solar-Interview_and_Writing-DB5517)
![Azure Vision](https://img.shields.io/badge/Azure_Vision-Photo_Analysis-0078D4)
![pgvector](https://img.shields.io/badge/pgvector-Event_Retrieval-336791)
![WeasyPrint](https://img.shields.io/badge/WeasyPrint-PDF_Typesetting-663399)

</div>

## Contents

[Overview](#overview) · [Key Results](#key-results) · [Tech Stack](#tech-stack) · [Engineering Decisions & Validation](#engineering-decisions--validation) · [Architecture](#architecture) · [Quick Start](#quick-start) · [Tests & CI](#tests--ci) · [Documentation](#documentation) · [Scope & Limitations](#scope--limitations)

## Overview

“대학교 때 친구들과 부산에 갔어요”라는 답변에 이어 언제였는지, 함께한 친구는 누구였는지, 기억에 남은 일은 무엇인지 물을 수 있습니다. Meminisse는 생애주기별 질문, 사진 인터뷰와 자유 에피소드로 기억을 수집합니다. 대화에서 추출한 사건을 사용해 목차와 장별 초안을 만들고, 사용자가 검토한 원고를 사진이 포함된 PDF로 내보냅니다.

### Project Info

| 항목 | 내용 |
| --- | --- |
| 유형 | Upstage 연계 학술 프로젝트 · 2인 팀 |
| 팀 개발 기간 | 2026.04.05–2026.07.20 |
| 공동 개발 | 인터뷰부터 자서전 원고와 PDF 생성까지의 제품 흐름 |
| 담당 | FastAPI 백엔드, 비동기 작업, 사건 검색·데이터 처리, 백엔드·프런트엔드 연동, Next.js 기능 구현 |
| 팀원의 주된 기여 | 프롬프트 설계와 생성 품질 개선 |
| 개인 포트폴리오 | 데이터 접근 제어, 모듈 구조 정리, 평가 재현 절차, 테스트와 CI |
| 팀 저장소 | [Meminisse-team/meminisse-repository](https://github.com/Meminisse-team/meminisse-repository) |

## Key Results

| 평가 | 관찰 결과 | 평가 범위 |
| --- | --- | --- |
| 꼬리질문 경로 | 100개 답변 중 99개에서 추가 질문 선택(필수 정보 86, 맥락 13) | 합성 페르소나 답변의 분기 점검 |
| 생성 문장의 근거 재검토 | Solar-mini 19/20, Solar-pro3 17/20. 근거 없는 10건의 오통과는 각각 0건, 2건 | 수작업으로 구성한 근거·문장 20쌍의 단일 비교 |
| 장문 원고 | 5부·18장, 35,035자 | 대표 원고 한 건의 구조와 분량 |

[평가 결과와 실행 절차](backend/evals/README.md)에서 합성·파일럿 결과, 장문 평가의 변동 범위와 재계산 조건을 확인할 수 있습니다.

## Tech Stack

| 영역 | 기술 | 활용 |
| --- | --- | --- |
| 웹 | Next.js 16, React 19, TypeScript, Tailwind CSS 4 | 인터뷰·원고 편집, Next.js API 중계, 작업 상태 조회 |
| API·작업 큐 | Python 3.12, FastAPI, Celery, Redis | 사용자 API, 장시간 작업 분리와 미처리 세션 점검 |
| 데이터 | Supabase PostgreSQL, pgvector, SQLAlchemy, Alembic, AWS S3 | 사건 원문 연결, 유사도 검색, 원고·사진 저장, 스키마 관리 |
| AI | Upstage Solar·Embeddings, Azure AI Vision, NLI | 꼬리질문, 사건 추출·검색, 사진 단서, 원문 근거 검토 |
| PDF·검증 | Jinja2, WeasyPrint, pypdf, pytest, Vitest, GitHub Actions | A5 조판, 출력 검사와 코드 회귀 검사 |

## Engineering Decisions & Validation

| 문제 | 설계 결정 | 검증 근거 |
| --- | --- | --- |
| 첫 답변에는 사건의 맥락이 일부만 담김 | 필수 정보·답변 분량·맥락을 살펴 질문하며, 한 세션의 꼬리질문은 최대 두 번 | [인터뷰 분기 테스트](backend/tests/test_interview_safeguards.py) · [꼬리질문 평가](backend/evals/README.md#follow-up-routing) |
| 재구성 문장에 사용자의 원문과 다른 정보가 들어갈 수 있음 | 산문을 원래 대화와 대조하고 지적된 부분을 수정. 검증이 끝나지 않은 산문은 사건 추출을 보류 | [왜곡 검토](backend/tests/test_distortion_check.py) · [장 근거 검토](backend/tests/test_chapter_groundedness_check.py) |
| 생성 때마다 모든 대화를 모델에 보내기 어려움 | 검증된 사건을 의미·구조화 정보로 검색해 장별 집필 문맥을 구성 | [사건 검색](backend/app/autobiography/retrieval.py) · [게이트웨이와 벡터 검색](docs/architecture/gateways.md) |
| 모델 호출과 PDF 생성에 시간이 걸림 | API는 큐로 장시간 작업을 넘기고, 웹은 상태만 조회. Beat는 후처리가 누락된 세션을 점검 | [큐 재시도 테스트](backend/tests/test_enqueue.py) · [웹 원고 작업 테스트](frontend/tests/autobiography.test.tsx) |
| 사용자 사진과 원고는 소유자 확인이 필요함 | 비공개 객체 키를 저장하고 파일 조회 시 단기 서명 URL을 발급 | [비공개 저장소 테스트](backend/tests/test_private_storage.py) · [배포 설정](docs/architecture/security.md) |

## Architecture

~~~mermaid
flowchart TB
    A["생애 질문·사진·자유 에피소드"] --> B["꼬리질문과 대화 기록"]
    B --> C["산문 재구성과 사건 추출"]
    C --> D["사건 검색·목차·장 집필"]
    D --> E["원고 검토·사진 배치"]
    E --> F["A5 PDF와 비공개 저장"]
~~~

Next.js는 같은 출처의 API를 통해 FastAPI 요청을 중계합니다. FastAPI와 Celery는 서비스 계층과 게이트웨이를 공유하며, 사진 분석과 세션 후처리·장 집필·PDF 조판을 워커가 담당합니다. [모듈 구성](docs/architecture/modules.md) · [워커 운영](backend/docs/CELERY_WORKER_GUIDE.md)

## Quick Start

CI는 Python 3.12와 Node.js 24를 사용합니다. [의존성 설치](docs/validation.md#install-dependencies)에서 운영체제별 가상환경과 시스템 라이브러리를 확인할 수 있습니다.

~~~sh
git clone https://github.com/tangerineYR/meminisse.git
cd meminisse
~~~

- **로컬 확인**은 [Development Validation](docs/validation.md#mock-mode)에서 FastAPI 상태와 OpenAPI를 열고, 외부 자격증명 없이 자동화 테스트를 실행하는 순서로 진행합니다.
- **전체 앱 실행**은 [서비스 연동 절차](docs/validation.md#connected-development)에서 Supabase·S3·Upstage 설정, DB 마이그레이션, Docker Compose의 Redis·워커·Beat, Next.js를 순서대로 시작합니다. 사진 분석을 사용하려면 [Azure Vision 설정](backend/docs/AZURE_VISION_SETUP.md)을 추가합니다.

## Tests & CI

| 영역 | 검증 범위 |
| --- | --- |
| Backend | pytest로 인터뷰 분기, 사건·원고 처리, 비공개 저장소, 큐와 PDF 로직 확인 |
| Frontend | ESLint, 타입 검사, Vitest, Next.js 빌드 |
| API 계약 | FastAPI의 OpenAPI를 다시 생성하고 프런트엔드 타입과 비교 |

[검증 명령과 OpenAPI 갱신](docs/validation.md) · [CI 실행 내역](https://github.com/tangerineYR/meminisse/actions/workflows/ci.yml)

## Project Structure

| 경로 | 역할 |
| --- | --- |
| [`backend/app/`](backend/app/) | API, 인터뷰, 사건 처리, 원고 집필·검증·출판 |
| [`backend/alembic/`](backend/alembic/) | PostgreSQL 스키마와 데이터 마이그레이션 |
| [`backend/evals/`](backend/evals/) | 평가 실행기, 합성 입력, 이전 실험 결과 |
| [`frontend/src/features/`](frontend/src/features/) | 인터뷰·자서전 등 기능별 화면과 API 호출 |
| [`docs/`](docs/) | 데이터·저장소·보안 구조, 초기 제안서, 실행과 검증 |

## Documentation

| 문서 | 내용 |
| --- | --- |
| [API Reference](backend/docs/API_ENDPOINTS.md) | 인증, 인터뷰, 미디어, 원고 API와 비동기 처리 |
| [Interview Question Bank](backend/docs/QUESTION_BANK_GUIDE.md) | 질문 배정과 사진 세션의 순서 |
| [Azure Vision](backend/docs/AZURE_VISION_SETUP.md) · [Celery Workers](backend/docs/CELERY_WORKER_GUIDE.md) | 사진 분석과 비동기 작업 구성 |
| [Prompt Sandbox](backend/docs/SANDBOX_GUIDE.md) | 관리자용 프롬프트 실험 |
| [Gateway Architecture](docs/architecture/gateways.md) · [Security](docs/architecture/security.md) | 데이터 계층, 브라우저 세션, 비공개 파일 접근 |
| [Evaluation](backend/evals/README.md) · [Metrics](docs/evaluation/metrics.md) | 평가 결과와 계산 기준 |
| [Initial Project Proposal](docs/project/proposal.md) | 초기 기획과 현재 구현의 차이 |

## Scope & Limitations

- 원문 검토는 생성된 문장이 인터뷰·사진의 근거와 일치하는지 봅니다. 실제 사건의 외부 사실 확인은 사용자가 원고를 검토하는 과정에 속합니다.
- 합성 페르소나의 꼬리질문 비율과 소수 원고의 모델 평가는 각각 해당 사례의 결과입니다. 실제 사용자 만족도는 사용자 연구로 확인해야 합니다.
- 출판 기능은 원고 편집·조판·PDF 확보까지 지원합니다. 실제 인쇄 주문, 결제와 배송은 서비스 범위 밖입니다.
- CI는 외부 서비스를 대체해 코드와 API 계약을 검사합니다. 실제 Supabase·S3·모델 API 연결과 운영 DB 마이그레이션은 배포 환경에서 별도로 검증합니다.

## License & Usage

Meminisse는 팀 공동 프로젝트에서 시작한 개인 포트폴리오 포크입니다. 저장소 이용 조건은 [NOTICE](NOTICE.md), 포함된 폰트의 라이선스와 출처는 [Font Licenses](docs/licenses/)와 [폰트별 출처](docs/licenses/font-provenance.json)를 참고하세요.