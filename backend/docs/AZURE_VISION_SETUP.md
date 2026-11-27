# Azure Vision Setup

사진 분석은 Azure AI Vision Image Analysis 4.0의 `objects`, `tags`, `read`를 한 요청에서 사용합니다. 물체·장면 라벨은 Solar를 거쳐 짧은 한국어 장면 설명이 되고, `read` 결과는 사진 속 텍스트와 시기 단서를 처리하는 데 쓰입니다. [Azure 클라이언트](../app/clients/azure_vision.py) · [미디어 서비스](../app/services/media_service.py)

## Configuration

[Azure 포털](https://portal.azure.com)에서 Image Analysis 4.0을 사용할 수 있는 리소스를 열고 **키 및 엔드포인트** 값을 `backend/.env`에 넣습니다. 리소스 가용성과 호출 한도는 구독 및 리소스 지역을 기준으로 확인합니다. [Microsoft의 연결 안내](https://learn.microsoft.com/azure/ai-services/computer-vision/quickstarts-sdk/image-analysis-client-library-40)

~~~dotenv
AZURE_CV_ENDPOINT=https://<resource-name>.cognitiveservices.azure.com
AZURE_CV_API_KEY=<resource-key>
~~~

장면 설명과 문서 텍스트 검증에 사용할 `UPSTAGE_API_KEY`도 설정합니다. Compose로 띄운 워커는 환경 파일을 바꾼 뒤 컨테이너를 다시 만들어 값을 반영합니다.

~~~sh
cd backend
docker compose up -d --force-recreate worker
~~~

Microsoft는 Image Analysis API 4.0의 종료일을 2028년 9월 25일로 안내합니다. [Microsoft 마이그레이션 안내](https://learn.microsoft.com/azure/ai-services/computer-vision/migration-options)

## Verify the Connection

`backend/`에서 가상환경의 Python으로 합성 이미지를 분석할 수 있습니다. API 호출이 발생합니다.

~~~python
import asyncio
from io import BytesIO
from PIL import Image
from app.clients import azure_vision

async def main():
    image = BytesIO()
    Image.new("RGB", (300, 200), color="skyblue").save(image, format="PNG")
    result = await azure_vision.analyze_image(image.getvalue())
    print("objects:", azure_vision.extract_objects(result))
    print("tags:", azure_vision.extract_tags(result))
    print("read:", azure_vision.extract_read_text(result))

asyncio.run(main())
~~~

합성 이미지에서는 물체나 텍스트가 빈 결과로 올 수 있습니다. 전체 흐름은 테스트 계정에서 사용 권한이 있는 사진을 올리고, [워커](CELERY_WORKER_GUIDE.md)의 `analyze_media_asset` 처리와 사진 세션의 첫 질문을 확인합니다. Azure 주소 또는 키가 비어 있으면 분석을 건너뛰며 사진 세션은 저장된 정보에 맞는 일반 질문을 사용할 수 있습니다.

## Analysis and Limits

- OCR 문자열이 20자 이상이면 `text_document`, 그보다 짧거나 비어 있으면 `pure_memory`로 분류합니다. 문서에 해당하면 OCR 내용의 타당성을 검토해 사건의 검증 상태를 기록합니다.
- 장면 설명은 물체·장면 라벨에 근거합니다. 사진의 사람 수, 인물의 연령, 장난감과 실제 물체 등의 구분은 탐지 결과에 따라 틀릴 수 있습니다. 사진 인터뷰의 첫 질문은 사용자가 기억을 자유롭게 설명할 수 있게 구성합니다.
- 사진의 시기 추정, 사용자가 입력한 정보의 우선순위, 사진 세션 배정은 [질문 큐](QUESTION_BANK_GUIDE.md)에서 확인할 수 있습니다.