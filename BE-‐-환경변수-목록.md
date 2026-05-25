## 환경변수 목록

> `.env.example` 파일을 복사해서 `.env`로 이름 변경 후 실제 값을 채워주세요.
> `.env` 파일은 절대 Git에 커밋하지 마세요. (`.gitignore`에 등록되어 있습니다)

---

### OAuth2

| 변수명 | 설명 | 발급처 |
|--------|------|--------|
| `KAKAO_CLIENT_ID` | 카카오 REST API 키 | [카카오 개발자 센터](https://developers.kakao.com) |
| `KAKAO_CLIENT_SECRET` | 카카오 Client Secret | [카카오 개발자 센터](https://developers.kakao.com) |
| `GOOGLE_CLIENT_ID` | 구글 OAuth 클라이언트 ID | [구글 클라우드 콘솔](https://console.cloud.google.com) |
| `GOOGLE_CLIENT_SECRET` | 구글 OAuth 클라이언트 Secret | [구글 클라우드 콘솔](https://console.cloud.google.com) |
| `NAVER_CLIENT_ID` | 네이버 애플리케이션 Client ID | [네이버 개발자 센터](https://developers.naver.com) |
| `NAVER_CLIENT_SECRET` | 네이버 애플리케이션 Client Secret | [네이버 개발자 센터](https://developers.naver.com) |

### JWT

| 변수명 | 설명 | 비고 |
|--------|------|------|
| `JWT_SECRET` | JWT 서명 키 | 32자 이상 임의 문자열 |

### DB

| 변수명 | 설명 | 기본값 |
|--------|------|--------|
| `DB_USERNAME` | 로컬 DB 계정명 | `root` |
| `DB_PASSWORD` | 로컬 DB 비밀번호 | `local1234` |

> DB 기본값 변경 시 `docker-compose.yml`도 함께 수정해야 합니다.

---

### Redirect URI 등록 안내

각 플랫폼 개발자 센터에서 아래 URI를 등록해야 로컬에서 소셜 로그인이 동작합니다.

| 플랫폼 | Redirect URI |
|--------|--------------|
| 카카오 | `http://localhost:8080/login/oauth2/code/kakao` |
| 구글 | `http://localhost:8080/login/oauth2/code/google` |
| 네이버 | `http://localhost:8080/login/oauth2/code/naver` |