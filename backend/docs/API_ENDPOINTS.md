# Meminisse API Reference

FastAPI의 개발 주소는 `http://127.0.0.1:8000`입니다. 아래 표의 경로는 `/api/v1` 뒤에 붙이며 `/health`는 별도입니다. 요청 본문·응답의 필수 필드와 열거값은 [OpenAPI 스키마](../../frontend/src/generated/openapi.json)와 실행 중인 서버의 `/docs`에서 확인할 수 있습니다.

## Authentication

웹 클라이언트는 Next.js API 중계를 사용하며, 중계가 세션 쿠키를 읽어 FastAPI에 전달합니다. FastAPI의 보호된 경로를 직접 호출할 때는 `Authorization: Bearer <access_token>`을 사용합니다. 사용자 단위 경로는 본인 여부를 확인하며, 하위 리소스에 소유권 조회를 적용하는 경로는 접근할 수 없는 리소스에 `404`를 반환합니다. 관리자 경로는 `admin` 역할을 확인합니다. [브라우저 세션과 파일 접근](../../docs/architecture/security.md)

가입은 `/users`, 액세스·갱신 토큰 발급은 `/auth/login`, 갱신은 `/auth/refresh`를 사용합니다. 직접 API의 토큰 응답은 `TokenResponse`입니다. 브라우저에서 로그인과 갱신을 할 때 토큰은 BFF의 HttpOnly 쿠키로 전달됩니다.

## Interview Sessions

`fixed_question` 세션에서 `question_id`와 `linked_media_asset_id`를 생략하면 서버가 다음 고정 질문이나 본인 사진을 배정합니다. `episode`는 자유 에피소드입니다. `next-preview`는 첫 질문을 미리 보여 주며, 프로필과 맞지 않는 질문의 제외 기록은 저장될 수 있습니다.

`messages`는 저장된 사용자·인터뷰어 발화와 갱신한 세션을 반환합니다. 슬롯은 필수 6개와 선택 6개이며, 한 세션의 꼬리질문은 최대 두 번입니다. 마무리 뒤에는 다음 항목을 새 세션 또는 미리보기로 배정합니다. `complete`는 세션 상태를 저장하고 후처리를 비동기로 등록합니다. `skip`과 `skip-next`는 해당 항목을 건너뜁니다. [질문 배정과 사진 세션](QUESTION_BANK_GUIDE.md)

후처리는 산문을 원래 대화와 대조하고 지적된 부분을 수정합니다. 검사를 통과하지 못하면 산문을 저장하고 왜곡 표시를 남긴 채 사건 추출을 보류합니다. 사용자는 이야기 산문을 확인하거나 수정할 수 있습니다. [세션 후처리](../app/services/event_extraction_service.py)

## Media and Stories

- 미디어 업로드는 `multipart/form-data`의 `file`과 선택적 `session_id`, `asset_type`, `age_at_time`, `location_at_time`, `people_at_time`, `user_comment`를 받습니다. 사진은 기본값인 `asset_type=image`를 사용합니다. JPEG·PNG·WebP, 최대 10 MiB·2,500만 픽셀을 허용합니다. 파일 형식 제한은 `asset_type`의 열거값과 별도로 적용합니다.
- 업로드의 `201`은 파일과 메타데이터 저장 응답입니다. 사진 분석 결과는 이후 조회합니다. 미디어 조회는 본인의 업로드에 서명 주소를 발급합니다. [Vision 설정](AZURE_VISION_SETUP.md)
- 이야기 목록은 `GET /stories?limit=7&offset=0`을 사용합니다. `limit` 범위는 1–50이며 결과는 `items`와 `total`을 포함합니다. `PATCH /stories/{session_id}`에는 `prose`를 전송합니다. 준비되지 않은 산문은 `409`, 수정 대기시간에 걸리면 `429`와 `Retry-After`를 반환합니다.

## Autobiographies

1. `/autobiographies/{user_id}`에서 사용자 자서전을 조회하거나 생성합니다. 해당 경로와 `/consolidate`, `/finished`는 사용자 ID를 사용하고 다른 작업 경로는 자서전 ID를 사용합니다.
2. `/consolidate`는 완료 세션 최소 50개부터 사용할 수 있습니다. 원고 스타일 옵션·추천을 확인하고 미리보기를 거쳐 선택을 확정할 수 있습니다.
3. 목차를 생성·선택한 뒤 장별 집필을 요청합니다. 장은 직접 수정할 수 있고, 모든 장의 본문이 준비되면 최종 윤문을 요청합니다.
4. 수록 사진의 배치를 지정합니다. 최종 원고가 준비되면 PDF를 요청하고, `pdf-url`에서 새 서명 주소를 받습니다. PDF는 각 장에 저장된 본문과 사진 배치를 사용합니다. 실명 유지 요청에는 해당 인물에 관한 동의 기록이 필요합니다.

`202` 응답은 작업 요청 수락을 나타냅니다. `polling-status`는 본문 대신 원고 상태, 장별 진행 상태와 PDF 버전을 제공합니다. 잘못된 작업 순서는 `409`로 반환됩니다. 큐 운영은 [Celery Worker Guide](CELERY_WORKER_GUIDE.md)를 참고합니다.

## Administrative Tools

`/admin/*`와 `/sandbox/*`는 관리자 인증을 사용합니다. 프롬프트 실험은 [Prompt Sandbox](SANDBOX_GUIDE.md)의 입력 예시를 참고합니다. Upstage 상태 오류는 FastAPI가 일반화한 `502` 응답으로 전달합니다.

## Endpoints

아래 성공 코드와 본문 스키마는 저장소의 OpenAPI를 기준으로 합니다. 모든 경로에서 `/api/v1`을 생략해 표시합니다.

### Account and Legal

| 메서드 | 경로 | 요청 본문 | 성공 응답 |
| --- | --- | --- | --- |
| `POST` | `/auth/login` | `LoginRequest` | `200` `TokenResponse` |
| `GET` | `/auth/me` | — | `200` `UserRead` |
| `POST` | `/auth/refresh` | `RefreshRequest` | `200` `TokenResponse` |
| `GET` | `/legal/disclosures` | — | `200` `DisclosuresRead` |
| `POST` | `/users` | `UserCreate` | `201` `UserRead` |
| `GET` | `/users/{user_id}` | — | `200` `UserRead` |
| `PATCH` | `/users/{user_id}` | `UserProfileUpdate` | `200` `UserRead` |
| `GET` | `/users/{user_id}/consents` | — | `200` `ConsentRead[]` |
| `POST` | `/users/{user_id}/consents` | `ConsentCreate` | `201` `ConsentRead` |

### Interview, Media and Stories

| 메서드 | 경로 | 요청 본문 | 성공 응답 |
| --- | --- | --- | --- |
| `GET` | `/interview-sessions` | — | `200` `SessionRead[]` |
| `POST` | `/interview-sessions` | `SessionCreate` | `201` `SessionRead` |
| `GET` | `/interview-sessions/next-preview` | — | `200` `NextItemPreviewRead` |
| `POST` | `/interview-sessions/skip-next` | — | `200` `NextItemPreviewRead` |
| `GET` | `/interview-sessions/{session_id}` | — | `200` `SessionDetailRead` |
| `POST` | `/interview-sessions/{session_id}/complete` | — | `200` `SessionRead` |
| `POST` | `/interview-sessions/{session_id}/messages` | `ChatMessageCreate` | `200` `TurnResponse` |
| `PATCH` | `/interview-sessions/{session_id}/must-include` | `MustIncludeUpdate` | `200` `SessionRead` |
| `POST` | `/interview-sessions/{session_id}/skip` | — | `200` `SessionRead` |
| `GET` | `/media-assets` | — | `200` `MediaAssetRead[]` |
| `POST` | `/media-assets` | `multipart form` | `201` `MediaAssetRead` |
| `GET` | `/media-assets/{media_asset_id}` | — | `200` `MediaAssetRead` |
| `GET` | `/stories` | — | `200` `StoryCardPageRead` |
| `PATCH` | `/stories/{session_id}` | `StoryProseUpdate` | `200` `StoryCardRead` |

### Autobiography Operations

| 메서드 | 경로 | 요청 본문 | 성공 응답 |
| --- | --- | --- | --- |
| `GET` | `/autobiographies/{autobiography_id}/chapters` | — | `200` `ChapterDraftRead[]` |
| `PATCH` | `/autobiographies/{autobiography_id}/chapters/{chapter_draft_id}/content` | `ChapterContentUpdate` | `200` `AutobiographyRead` |
| `POST` | `/autobiographies/{autobiography_id}/chapters/{chapter_draft_id}/write` | — | `202` `객체` |
| `GET` | `/autobiographies/{autobiography_id}/characters` | — | `200` `CharacterRead[]` |
| `POST` | `/autobiographies/{autobiography_id}/characters/{character_id}/retain-real-name` | `RetainRealNameRequest` | `200` `CharacterRead` |
| `POST` | `/autobiographies/{autobiography_id}/customization/confirm` | `CustomizationConfirmRequest` | `200` `AutobiographyRead` |
| `GET` | `/autobiographies/{autobiography_id}/customization/options` | — | `200` `CustomizationOptionsResponse` |
| `GET` | `/autobiographies/{autobiography_id}/customization/previews` | — | `200` `SamplePreviewsResponse` |
| `POST` | `/autobiographies/{autobiography_id}/customization/previews` | — | `202` `객체` |
| `GET` | `/autobiographies/{autobiography_id}/customization/recommendations` | — | `200` `CustomizationRecommendationResponse` |
| `POST` | `/autobiographies/{autobiography_id}/customization/select` | `CustomizationSelectionRequest` | `200` `AutobiographyRead` |
| `POST` | `/autobiographies/{autobiography_id}/finalize` | — | `202` `객체` |
| `GET` | `/autobiographies/{autobiography_id}/pdf-url` | — | `200` `객체` |
| `POST` | `/autobiographies/{autobiography_id}/pdf/generate` | — | `202` `객체` |
| `PUT` | `/autobiographies/{autobiography_id}/photo-placements` | `PhotoPlacementsUpdate` | `200` `AutobiographyRead` |
| `GET` | `/autobiographies/{autobiography_id}/polling-status` | — | `200` `AutobiographyPollingStatus` |
| `POST` | `/autobiographies/{autobiography_id}/toc/generate` | — | `200` `AutobiographyRead` |
| `POST` | `/autobiographies/{autobiography_id}/toc/select` | `TocCandidateSelect` | `200` `AutobiographyRead` |
| `GET` | `/autobiographies/{user_id}` | — | `200` `AutobiographyRead` |
| `POST` | `/autobiographies/{user_id}/consolidate` | — | `202` `객체` |
| `GET` | `/autobiographies/{user_id}/finished` | — | `200` `AutobiographyRead[]` |

### Admin Operations

| 메서드 | 경로 | 요청 본문 | 성공 응답 |
| --- | --- | --- | --- |
| `GET` | `/admin/audit-logs` | — | `200` `AdminAuditLogRead[]` |
| `GET` | `/admin/crisis-sessions` | — | `200` `SessionRead[]` |
| `GET` | `/admin/db/{table}` | — | `200` `객체[]` |
| `GET` | `/admin/logs` | — | `200` `AdminLogLinesRead` |
| `GET` | `/admin/stale-sessions` | — | `200` `SessionRead[]` |
| `GET` | `/admin/users/lookup` | — | `200` `AdminUserDetail` |
| `GET` | `/admin/users/{user_id}/autobiographies` | — | `200` `AutobiographyRead[]` |
| `POST` | `/admin/users/{user_id}/autobiographies/{autobiography_id}/pdf/generate` | — | `202` `객체` |
| `PATCH` | `/admin/users/{user_id}/email` | `AdminEmailUpdate` | `200` `AdminUserDetail` |
| `POST` | `/admin/users/{user_id}/reset-password` | `AdminPasswordReset` | `204` 본문 없음 |
| `PATCH` | `/admin/users/{user_id}/sessions/{session_id}/prose` | `AdminProseUpdate` | `200` `AdminSessionDetailRead` |

`GET /health`는 `/api/v1` 없이 호출하며 정상 응답은 `200`과 `{"status":"ok"}`입니다. 샌드박스 경로와 요청 본문은 [Prompt Sandbox](SANDBOX_GUIDE.md)에 있습니다.