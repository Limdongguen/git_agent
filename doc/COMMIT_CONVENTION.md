# Commit Convention

## 커밋 메시지 구조

```
[<type>(<scope>)] <subject>

<body>

<footer>
```

---

## Type 종류

| Type | 설명 |
|------|------|
| `Feat` | 새로운 기능 추가 |
| `Fix` | 버그 수정 |
| `Docs` | 문서 수정 |
| `Style` | 코드 포맷팅, 세미콜론 누락 등 (로직 변경 없음) |
| `Refactor` | 코드 리팩토링 (기능 변경 없음) |
| `Test` | 테스트 코드 추가 및 수정 |
| `Chore` | 빌드 설정, 패키지 관리 등 기타 변경 |

---

## 규칙

- `subject`는 50자 이내로 작성
- `subject`는 마침표 없이 작성
- `subject`는 현재형 동사로 시작 (add, fix, update 등)
- `body`는 72자마다 줄바꿈
- `body`에는 **무엇을**, **왜** 변경했는지 작성
- `footer`에는 관련 이슈 번호 기입 (예: `Closes #123`)

---

## 예시

```
[feat(auth)] add login with Google OAuth

사용자가 Google 계정으로 로그인할 수 있도록 OAuth 2.0 연동을 추가함.
기존 이메일 로그인과 병행 사용 가능.

Closes #42
```

```
[fix(api)] handle null response from user endpoint

유저 정보 API에서 null 응답 시 앱이 크래시되는 문제를 수정함.
```

```
docs: add COMMIT_CONVENTION.md
```
