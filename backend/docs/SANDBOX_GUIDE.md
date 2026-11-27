# Prompt Sandbox

샌드박스는 인터뷰·원고 프롬프트를 기능 단위로 실행하는 관리자용 도구입니다. [`/api/v1/sandbox`](../app/api/v1/sandbox.py)에서 관리자 역할을 검사합니다. 가입과 관리자 인증을 사용할 수 있는 개발 환경에서 실행합니다. 모델을 사용하는 시나리오에는 `UPSTAGE_API_KEY`가 필요합니다.

## Run a Scenario

1. [백엔드 개발 환경](../../docs/validation.md#connected-development)을 시작합니다.
2. 로컬 FastAPI의 `/docs`에서 개발용 관리자 액세스 토큰으로 인증합니다. `GET /api/v1/sandbox`에서 시나리오 목록을 확인합니다.
3. 합성 입력을 선택해 요청합니다. 프롬프트 자체를 비교할 때는 같은 입력과 모델 설정을 사용합니다.

예를 들어 `POST /api/v1/sandbox/followup`은 다음 입력으로 장소·시기을 묻는 꼬리질문을 생성합니다.

~~~json
{
  "event_summary": "스무 살 때 친구와 처음 여행을 갔어요.",
  "missing_required_slots": ["place", "time"],
  "followup_count": 0
}
~~~

`followup_count`가 두 번의 질문 예산에 도달하면 API가 `400`을 반환합니다. 응답의 `messages_sent`가 제공되는 시나리오에서는 실제 모델 입력을 확인할 수 있습니다.

## Compare Prompt Variants

요청 스키마에 있는 `system_prompt_override`로 해당 요청의 프롬프트를 임시 지정할 수 있습니다. `generation`의 `model`, `reasoning_effort`, `temperature`는 경로가 사용하는 값에만 적용됩니다. 실제 필드와 제약은 [OpenAPI](../../frontend/src/generated/openapi.json)를 확인합니다.

샌드박스는 프롬프트와 응답 계약을 개별적으로 확인합니다. 실제 인터뷰의 세션 상태, 사용자 데이터, 안전 분기, 작업 큐는 [서비스 흐름](API_ENDPOINTS.md)에 따릅니다. `ocr-confirmation-question`은 확인 질문의 문구를 보여 주고, `life-milestone-classification`은 분류 함수를 바로 실행합니다. 두 경로는 모델을 호출하지 않습니다.

## Scenario Inputs

표의 경로는 `POST /api/v1/sandbox` 아래에 붙입니다.

| 경로 | 필수 입력 | 응답 스키마 |
| --- | --- | --- |
| `book-synopsis` | `style_bible`, `toc` | `BookSynopsisResponse` |
| `book-title` | `style_bible`, `toc` | `BookTitleResponse` |
| `chapter-synopsis` | `book_synopsis`, `chapter_title`, `event_summaries` | `ChapterSynopsisResponse` |
| `chapter-writing` | `style_bible`, `book_synopsis`, `chapter_synopsis`, `retrieved_event_paragraphs` | `ChapterWritingResponse` |
| `customized-chapter-writing` | `style_bible`, `book_synopsis`, `chapter_synopsis`, `retrieved_event_paragraphs`, `tone_key`, `concept_key` | `CustomizedChapterWritingResponse` |
| `event-extraction` | `session_prose` | `EventExtractionResponse` |
| `event-merge-judge` | `event_a_summary`, `event_b_summary` | `EventMergeJudgeResponse` |
| `fact-reextraction` | `chapter_content` | `FactReextractionResponse` |
| `followup` | `event_summary`, `missing_required_slots` | `FollowupResponse` |
| `interview-turn` | `latest_user_message` | `InterviewTurnResponse` |
| `life-milestone-classification` | `text` | `LifeMilestoneClassificationResponse` |
| `ner-extraction` | `chapter_content` | `NerExtractionResponse` |
| `ocr-confirmation-question` | `suspected_text`, `guessed_value` | `OcrConfirmationQuestionResponse` |
| `ocr-date-extraction` | `ocr_text` | `OcrDateExtractionResponse` |
| `ocr-validity-check` | `ocr_text` | `OcrValidityCheckResponse` |
| `prose-reassembly` | `chat_turns` | `ProseReassemblyResponse` |
| `safeguard-check` | `latest_answer` | `SafeguardCheckResponse` |
| `sample-preview` | `tone_key`, `structure_key`, `concept_key`, `style_bible`, `event_summaries` | `SamplePreviewSandboxResponse` |
| `slot-gating` | `latest_answer` | `SlotGatingResponse` |
| `style-bible` | `all_session_prose` | `StyleBibleResponse` |
| `third-party-risk` | `person_name`, `chapter_excerpts` | `ThirdPartyRiskResponse` |
| `toc-generation` | `event_summaries_with_scores` | `TocGenerationResponse` |
| `unity-revision` | `style_bible`, `full_manuscript` | `UnityRevisionResponse` |