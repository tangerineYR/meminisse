# Initial Project Proposal

[Meminisse 초기 제안서](meminisse-proposal.pdf)는 프로젝트 목표와 당시의 설계안을 담고 있습니다. 제안서에는 Upstage Document Parse를 이용한 사진 텍스트 분석과 PWA·Web Speech API 계획이 포함되어 있습니다.

공개 구현의 사진 분석은 Azure AI Vision의 물체 탐지·장면 태그·텍스트 인식을 사용합니다. 사진에서 얻은 단서는 별도의 사진 인터뷰에 연결됩니다. 현재 웹 인터뷰는 텍스트 입력으로 진행합니다. [사진 인터뷰](../../backend/docs/QUESTION_BANK_GUIDE.md) · [현재 시스템 구성](../../README.md#architecture)