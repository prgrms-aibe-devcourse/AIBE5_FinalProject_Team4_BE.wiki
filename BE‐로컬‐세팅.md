# Backend 로컬 개발 환경 세팅

## 사전 요구사항

- Java 17 이상
- Docker Desktop 설치
- Git

## 1단계: 레포 클론

```bash
git clone https://github.com/wardrobedb/wardrobedb-backend.git
cd wardrobedb-backend
```

## 2단계: 로컬 DB/Redis 실행

```bash
docker-compose up -d
```

MySQL: localhost:3306
Redis: localhost:6379

## 3단계: 환경변수 설정

루트에 .env 파일 생성 (팀원에게 직접 전달받을 것, Git에 올리지 않음)

```
DB_URL=jdbc:mysql://localhost:3306/wardrobedb
DB_USERNAME=root
DB_PASSWORD=local1234
JWT_SECRET=로컬용_임시값
GEMINI_API_KEY=발급받은_키
```

> ⚠️ .env 파일을 커밋하면 안 됩니다. .gitignore에 등록되어 있습니다.

## 4단계: 애플리케이션 실행

```bash
./gradlew bootRun
```

서버 확인: http://localhost:8080/health

## 자주 발생하는 문제

| 증상 | 원인 | 해결 |
|------|------|------|
| DB 연결 실패 | Docker 미실행 | docker-compose up -d |
| 포트 충돌 | 8080 사용 중 | 기존 프로세스 종료 후 재시작 |
| 빌드 실패 | Java 버전 불일치 | Java 17 설치 확인 |