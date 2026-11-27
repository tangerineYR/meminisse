# Gateway Architecture

서비스 계층은 게이트웨이 인터페이스를 통해 PostgreSQL과 객체 저장소에 접근합니다. `GATEWAY_BACKEND`에 따라 [게이트웨이 팩터리](../../backend/app/gateways/factory.py)가 구현을 구성합니다.

| 경로 | 책임 |
| --- | --- |
| [`interfaces.py`](../../backend/app/gateways/interfaces.py) | 서비스가 사용하는 저장·조회 계약 |
| [`dto.py`](../../backend/app/gateways/dto.py) | 게이트웨이와 서비스가 교환하는 데이터 |
| [`sqlalchemy_gateways.py`](../../backend/app/gateways/sqlalchemy_gateways.py) | PostgreSQL·pgvector 조회와 저장 |
| [`s3_gateway.py`](../../backend/app/gateways/s3_gateway.py) | 비공개 파일 저장과 서명 URL 발급 |
| [`mock/`](../../backend/app/gateways/mock/) | 테스트용 인메모리 데이터와 객체 저장소 |
| [`factory.py`](../../backend/app/gateways/factory.py) | 세션 수명, 커밋, 런타임 구현 선택 |

`postgres`는 SQLAlchemy와 S3를 연결합니다. `mock`은 해당 저장소를 프로세스 메모리로 대체합니다. 보존이 필요한 데이터에는 `postgres`를 사용하며, 회원가입·로그인과 생성 API는 별도 서비스 설정이 필요합니다. [로컬 실행 방법](../validation.md)

사진과 원고는 객체 키로 저장하고 조회 시 단기 서명 주소를 만듭니다. [비공개 저장소](security.md)

## Event Retrieval

사건의 4096차원 벡터는 Upstage 임베딩을 사용합니다. 입력 문맥과 사건 벡터를 비교할 때 사용자 범위, 검증 여부, 병합 여부를 제한한 뒤 코사인 거리로 정렬합니다. 현재 사건 벡터에는 근사 최근접 이웃 인덱스를 두지 않습니다. [벡터 설정](../../backend/app/models/base.py) · [사건 조회](../../backend/app/gateways/sqlalchemy_gateways.py) · [마이그레이션](../../backend/alembic/versions/002_event_first_class_object.py)