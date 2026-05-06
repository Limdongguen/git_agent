# 프로젝트 개요

이 프로젝트는 Git과 GitHub 사용법을 익히기 위한 실습을 진행합니다.

## 파일 구성

- 실습에서는 `README.md` 파일만 사용합니다.

---

## Commit Convention

커밋 시 아래 컨벤션을 반드시 따릅니다. 자세한 내용은 `doc/COMMIT_CONVENTION.md`를 참고하세요.

### 커밋 메시지 구조

```
[<type>(<scope>)] <subject>

<body>

<footer>
```

### Type 종류

| Type | 설명 |
|------|------|
| `Feat` | 새로운 기능 추가 |
| `Fix` | 버그 수정 |
| `Docs` | 문서 수정 |
| `Style` | 코드 포맷팅, 세미콜론 누락 등 (로직 변경 없음) |
| `Refactor` | 코드 리팩토링 (기능 변경 없음) |
| `Test` | 테스트 코드 추가 및 수정 |
| `Chore` | 빌드 설정, 패키지 관리 등 기타 변경 |

### 규칙

- `subject`는 50자 이내로 작성
- `subject`는 마침표 없이 작성
- `subject`는 현재형 동사로 시작 (add, fix, update 등)
- `body`는 72자마다 줄바꿈
- `body`에는 **무엇을**, **왜** 변경했는지 작성
- `footer`에는 관련 이슈 번호 기입 (예: `Closes #123`)
