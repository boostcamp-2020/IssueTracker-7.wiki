## Git 브랜치 전략 - Git Flow 

![image](https://user-images.githubusercontent.com/20080283/97242494-60b9f680-1837-11eb-9ded-7c47eb466d3c.png)
출처: [링크](https://medium.com/devsondevs/gitflow-workflow-continuous-integration-continuous-delivery-7f4643abb64f)

### 1. branch

#### master branch

#### dev branch 명
    - dev-ios
    - dev-frontend
    - dev-backend

#### branch 전략
    - feature, fix, refactor + / 깃헙 이슈 아이디
```
- 예시
   - feature/1
   - fix/2
   - refactor/3
```

### 2. git flow 프로세스

1. master 에서 최초로 dev-ios, dev-frontend, dev-backend 브랜치로 분기
2. 각 dev 브랜치에서 필요한 기능에 따라 feature 브랜치를 따서 작업
3. 작업이 끝나면 해당 feature 브랜치를 dev 브랜치로 PR
4. 1주 스프린트 작업을 마치면 각각의 develop 브랜치에서 release 브랜치로 PR 한다. ( 병합한 커밋에 release 버전 태그를 부여 )
5. 1) 버그 발생 시 hotfix 브랜치를 따서 버그 수정 or 상황에 따라 다음 스프린트 계획으로 넘긴다.
   2) 버그 없을 시 master 브랜치로 merge

- **작업 전 PR 로 인해 dev 브랜치에 변경 이력이 있는 경우 로컬의 dev 브랜치를 최신 상태로 만들어줘야 한다.**
  - 1. dev 로 checkout 후 pull(fetch+merge) 해서 최신 상태로 만든다.
  - 2. feature 로 체크아웃 및 작업한다.
  - 3. feature 브랜치를 dev에 PR 한다.


### 3. 배포주기
- day4 18:30 코드 프리징 시, 릴리즈
- day5 오전에 버그수정이 있었으면 다시 릴리즈
