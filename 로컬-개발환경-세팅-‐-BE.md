<html><head></head><body><h1>⚙️ Getting Started</h1>
<blockquote>
<p>로컬 개발 환경에서 서버를 실행하는 방법을 안내합니다.<br>
<strong>모든 팀원은 작업 시작 전 반드시 이 가이드를 따라 세팅해 주세요.</strong></p>
</blockquote>
<h3>세팅 흐름 한눈에 보기</h3>
<pre><code>저장소 Clone
    ↓
.env 파일 작성  ← .env.example 파일을 복사하여, 새로 .env파일을 작성하시면 됩니다.
    ↓
docker-compose up -d  ← MySQL &amp; Redis 자동 구성
    ↓
서버 실행
</code></pre>
<blockquote>
<p><code>docker-compose.yml</code>은 이미 레포에 포함되어 있어 별도 설정 없이 바로 사용할 수 있습니다.<br>
직접 건드려야 하는 건 <strong><code>.env</code> 파일 하나뿐</strong>입니다.</p>
</blockquote>
<hr>
<h2>1. 사전 준비</h2>
<p>아래 도구들이 설치되어 있는지 확인해 주세요.</p>

도구 | 버전 | 확인 명령어
-- | -- | --
Java (JDK) | 21 | java -version
Docker Desktop | 최신 권장 | docker -v
IntelliJ IDEA | 최신 권장 | -


<hr>
<h2>8. Docker 종료 (작업 종료 시)</h2>
<pre><code class="language-bash">docker-compose down
</code></pre>
<p>데이터까지 초기화하고 싶을 때는 (주의: DB 데이터 삭제됨)</p>
<pre><code class="language-bash">docker-compose down -v
</code></pre>
<hr>
<h2>❓ 문제 해결</h2>
<p><strong>Q. <code>docker-compose up</code> 실행 시 포트 충돌 오류가 난다면?</strong><br>
로컬에 MySQL이 이미 실행 중일 수 있습니다. 로컬 MySQL을 중지하거나 <code>docker-compose.yml</code>의 포트를 변경하세요.</p>
<p><strong>Q. JWT나 OAuth 관련 오류가 난다면?</strong><br>
<code>.env</code> 파일이 정상적으로 로드되지 않은 것입니다. 5번 단계의 IntelliJ 환경변수 설정을 다시 확인하세요.</p>
<p><strong>Q. <code>java.sql.SQLException</code> 이 발생한다면?</strong><br>
Docker 컨테이너가 실행 중인지 <code>docker ps</code> 로 확인하고, MySQL이 <code>healthy</code> 상태인지 확인하세요.</p></body></html># ⚙️ Getting Started

> 로컬 개발 환경에서 서버를 실행하는 방법을 안내합니다.  
> **모든 팀원은 작업 시작 전 반드시 이 가이드를 따라 세팅해 주세요.**

### 세팅 흐름 한눈에 보기

```
저장소 Clone
    ↓
.env 파일 작성  ← 직접 설정이 필요한 유일한 단계
    ↓
docker-compose up -d  ← MySQL & Redis 자동 구성
    ↓
서버 실행
```

> `docker-compose.yml`은 이미 레포에 포함되어 있어 별도 설정 없이 바로 사용할 수 있습니다.  
> 직접 건드려야 하는 건 **`.env` 파일 하나뿐**입니다.

---

## 1. 사전 준비

아래 도구들이 설치되어 있는지 확인해 주세요.

| 도구 | 버전 | 확인 명령어 |
|------|------|------------|
| Java (JDK) | **21** | `java -version` |
| Docker Desktop | 최신 권장 | `docker -v` |
| IntelliJ IDEA | 최신 권장 | - |

> ☕ Java 21이 없다면 [[Eclipse Temurin 21](https://adoptium.net/)](https://adoptium.net/) 에서 다운로드하세요.  
> 🐳 Docker Desktop이 없다면 [[Docker 공식 사이트](https://www.docker.com/products/docker-desktop/)](https://www.docker.com/products/docker-desktop/) 에서 설치하세요.

---

## 2. 저장소 Clone

```bash
git clone https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_Team4_BE.git
cd AIBE5_FinalProject_Team4_BE
```

---

## 3. 환경변수 파일 설정

프로젝트 루트에 있는 `.env.example` 파일을 복사해서 `.env` 파일을 만들고, 값을 채워주세요.

```bash
cp .env.example .env
```

`.env` 파일을 열어 아래 항목을 채워주세요.

```dotenv
# OAuth2 - 카카오 개발자 센터 (https://developers.kakao.com)
KAKAO_CLIENT_ID=발급받은_키_입력
KAKAO_CLIENT_SECRET=발급받은_키_입력

# OAuth2 - 구글 클라우드 콘솔 (https://console.cloud.google.com)
GOOGLE_CLIENT_ID=발급받은_키_입력
GOOGLE_CLIENT_SECRET=발급받은_키_입력

# OAuth2 - 네이버 개발자 센터 (https://developers.naver.com)
NAVER_CLIENT_ID=발급받은_키_입력
NAVER_CLIENT_SECRET=발급받은_키_입력

# JWT - 32자 이상 임의 문자열 (예: my-secret-key-for-local-dev-1234)
JWT_SECRET=임의의_32자_이상_문자열

# DB - docker-compose 기본값 (변경 불필요)
DB_USERNAME=root
DB_PASSWORD=local1234
```

> ⚠️ `.env` 파일은 절대 Git에 커밋하지 마세요. (`.gitignore`에 이미 등록되어 있습니다)  
> 🔑 OAuth 키는 팀 노션 또는 팀장에게 문의해 주세요.

---

## 4. DB & Redis 실행 (docker-compose)

`docker-compose.yml`이 레포에 포함되어 있으므로 명령어 한 줄로 MySQL과 Redis가 동일한 환경으로 실행됩니다.

```bash
docker-compose up -d
```

실행 후 컨테이너 상태를 확인하세요.

```bash
docker ps
```

아래처럼 두 컨테이너가 모두 `Up` 상태여야 합니다.

```
CONTAINER ID   IMAGE          ...   STATUS        PORTS
xxxxxxxxxxxx   mysql:8.4      ...   Up (healthy)  0.0.0.0:3307->3306/tcp
xxxxxxxxxxxx   redis:7-alpine ...   Up            0.0.0.0:6379->6379/tcp
```

> 💡 MySQL은 **3307** 포트를 사용합니다. (로컬 MySQL과 충돌 방지)

---

## 5. IntelliJ에서 환경변수 로드 설정

`.env` 파일의 값을 IntelliJ 실행 환경에서 읽어오도록 설정합니다.

1. 상단 메뉴 `Run` → `Edit Configurations...` 클릭
2. `ClosetnangamBeApplication` 선택
3. `Environment variables` 항목 옆 📂 아이콘 클릭
4. `.env` 파일 경로 선택 또는 직접 변수 입력

> 💡 [[EnvFile 플러그인](https://plugins.jetbrains.com/plugin/7861-envfile)](https://plugins.jetbrains.com/plugin/7861-envfile) 을 설치하면 `.env` 파일을 자동으로 로드할 수 있어 편리합니다.

---

## 6. 서버 실행

IntelliJ에서 `ClosetnangamBeApplication.java`를 열고 ▶️ 실행 버튼을 누르거나, 터미널에서 실행합니다.

```bash
./gradlew bootRun
```

> Windows 환경이라면 `gradlew.bat bootRun` 을 사용하세요.

---

## 7. 실행 확인

서버가 정상 실행되면 아래 주소에서 API 문서를 확인할 수 있습니다.

| 항목 | URL |
|------|-----|
| 서버 기본 주소 | http://localhost:8080 |
| Swagger UI | http://localhost:8080/swagger-ui/index.html |

---

## 8. Docker 종료 (작업 종료 시)

```bash
docker-compose down
```

데이터까지 초기화하고 싶을 때는 (주의: DB 데이터 삭제됨)

```bash
docker-compose down -v
```

---

## ❓ 문제 해결

**Q. `docker-compose up` 실행 시 포트 충돌 오류가 난다면?**  
로컬에 MySQL이 이미 실행 중일 수 있습니다. 로컬 MySQL을 중지하거나 `docker-compose.yml`의 포트를 변경하세요.

**Q. JWT나 OAuth 관련 오류가 난다면?**  
`.env` 파일이 정상적으로 로드되지 않은 것입니다. 5번 단계의 IntelliJ 환경변수 설정을 다시 확인하세요.

**Q. `java.sql.SQLException` 이 발생한다면?**  
Docker 컨테이너가 실행 중인지 `docker ps` 로 확인하고, MySQL이 `healthy` 상태인지 확인하세요.