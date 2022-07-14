1. 띄어쓰기는 Dash(-)를 사용하세요.
2. 기능 이름은 ToDo 리스트를 참조하세요.
3. 타입 첫글자를 대문자로 적어주세요.

## Branch Type Sample
|종류|사용패턴|특징|
|------|---|---|
|main|main|프로덕션 스냅샷<br>가장 최신의 배포된 버전|
|dev|dev|릴리즈 계획에 따라서 Github에서 기본 브랜치로 지정|
|release|release|AWS에 배포되는 브랜치|
|feat|feat/기능이름-세부기능이름 <br> feat/UserInfo-SignIn |기존 페이지에 새로운 기능을 만든 브랜치<br>dev에 병합|
|hotfix|hotfix/이슈번호 <br> hotfix/911|메인에 병합|


## Branch Name Sample
```
feat/기능이름-세부기능이름
feat/UserInfo-SignIn
```

> Branch 이름 변경
`git branch -m [OLD_BRANCH] [NEW_BRANCH]`