# 브랜치 & PR 규칙

## 브랜치 전략

```
main            ← 실제 배포 브랜치 (직접 push 금지)
develop         ← 통합 개발 브랜치 (default 브랜치)
feat/#이슈번호     ← 기능 개발 브랜치
fix/#이슈번호      ← 버그 수정 브랜치
release/#이슈번호  ← 릴리즈 브랜치 (main 머지 전 QA용 브랜치)
hotfix/#이슈번호   ← 핫픽스 브랜치 (main 배포 후 버그픽스 브랜치)
```

## 작업 흐름

```
1. Issues에서 이슈를 작성하는 과정에서 development으로 브랜치 생성 & checkout

2. 작업 후 feat/#이슈번호 → develop PR 생성

3. 팀원 1명 이상 코드 리뷰 후 머지

4. 배포 시 develop → main PR 생성
```

## PR 규칙

- 제목: feat/#0-옷 등록 기능 구현
- 본문: PR 템플릿에 맞게 작성
- 리뷰어: 최소 1명 지정 필수
- CI 통과 후 머지

## 레퍼런스
[PR & 코드 리뷰 규칙](https://www.notion.so/35d3550b7b55811a912dca65f0d0fedd?source=copy_link#35d3550b7b5581a591a8f778400eb69d)