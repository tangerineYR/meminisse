# Private Media and Browser Authentication

## Private Storage

사진과 원고는 비공개 S3 버킷에 저장합니다. 배포 시 Block Public Access와 Bucket owner enforced를 사용하고, 서비스에 필요한 객체 작업 권한만 부여합니다. 버킷 정책의 공개 접근 허용 여부도 확인합니다. [S3 공개 접근 설정](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)

미디어 조회와 PDF 다운로드 API는 소유자를 확인한 뒤 5분 동안 유효한 서명 URL을 발급합니다. `s3_url`과 `pdf_url`은 그대로 사용하는 응답 필드명입니다. 유효 시간 동안 링크만으로 파일에 접근할 수 있으므로 로그와 공유 문서에는 URL 값을 기록하지 않습니다. PDF 다운로드 버튼은 클릭 시 새 주소를 요청합니다. 새 PDF는 별도의 버전 키를 사용하고, 조판 중에는 수록 이미지의 접근 주소도 발급합니다.

## Migration 017

[017 마이그레이션](../../backend/alembic/versions/017_private_object_keys.py)은 미디어의 `s3_url`을 제거하고, PDF 주소를 객체 키로 대체합니다. 기존 PDF에 주소가 저장돼 있으면 `users/{user_id}/manuscripts/{id}.pdf` 형식으로 키를 채웁니다. 기존 DB를 백업하고 해당 경로에 실제 객체가 있는지 확인한 뒤 마이그레이션합니다. 이전 PDF 버전의 보관 기간이 필요하면 버킷의 수명 주기 정책으로 관리합니다.

## Image Upload

업로드는 JPEG·PNG·WebP, 최대 10 MiB·2,500만 픽셀까지 허용합니다. 서버는 MIME과 실제 형식을 비교하고 파일을 검증·디코딩하며, 저장 이름에 UUID를 사용합니다. Next.js 중계는 멀티파트를 포함해 본문을 11 MiB로 제한합니다. FastAPI를 직접 노출하는 환경에서는 수신단에서도 본문 제한을 설정합니다. 사진 원본에 포함된 EXIF는 비공개 객체에 남을 수 있습니다.

## Browser Session

브라우저는 같은 출처의 [Next.js API 중계](../../frontend/src/app/api/backend/%5B...path%5D/route.ts)를 호출합니다. 액세스·갱신 토큰은 HttpOnly, SameSite=Strict 쿠키로 관리하고 운영 환경에서 Secure를 사용합니다. 쓰기 요청의 Origin은 `APP_ORIGIN`과 정확히 일치해야 합니다. 프록시 뒤에서는 이 값을 공개 출처로 설정하고, `API_BASE_URL`에는 FastAPI 주소를 지정합니다.

한 브라우저 탭의 동시 갱신 요청은 하나로 합칩니다. 실패한 API 요청은 갱신 성공 후 최대 한 번 다시 보냅니다. 로그아웃은 브라우저의 쿠키를 지웁니다. 로그인과 토큰 갱신 시 브라우저에는 로그인 상태만 전달됩니다.

## Provider Errors

FastAPI가 Upstage의 상태 오류를 받거나 Next.js가 상위 API에 연결하지 못하면 일반적인 `502` 응답을 반환합니다. Upstage 오류 로그에는 상태와 요청 식별자를 기록합니다. [FastAPI 오류 처리](../../backend/app/main.py)