# 브랜치 & PR 규칙

## 브랜치 전략

```
main          ← 실제 배포 브랜치 (직접 push 금지)
develop       ← 통합 개발 브랜치
feature/기능명  ← 기능 개발 브랜치
fix/버그명      ← 버그 수정 브랜치
```

## 작업 흐름

```
1. develop에서 feature 브랜치 생성
   git checkout -b feature/clothes-register

2. 작업 후 feature → develop PR 생성

3. 팀원 1명 이상 코드 리뷰 후 머지

4. 배포 시 develop → main PR 생성
```

## PR 규칙

- 제목: [feat] 옷 등록 기능 구현
- 본문: PR 템플릿에 맞게 작성
- 리뷰어: 최소 1명 지정 필수
- CI 통과 후 머지