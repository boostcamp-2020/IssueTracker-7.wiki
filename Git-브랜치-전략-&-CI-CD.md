## Git 브랜치 전략 - Git Flow 

![image](https://user-images.githubusercontent.com/20080283/97242494-60b9f680-1837-11eb-9ded-7c47eb466d3c.png)
출처: [링크](https://medium.com/devsondevs/gitflow-workflow-continuous-integration-continuous-delivery-7f4643abb64f)

### 1. branch

#### main branch
    - 릴리즈 브랜치

#### dev branch 명
    - dev-ios
    - dev-client
    - dev-server

#### branch 전략
    // feature, fix, refactor 가 뭔지 보충설명이 필요하지 않을까요 ??
    - feature, fix, refactor + / 깃헙 이슈 아이디
```
- 예시
   - feature/1
   - fix/2
   - refactor/3
```

### 2. // git flow 프로세스를 적는게 좋지 않을까요 ?? ex) master 에서 최초로 브랜치 3개 분기 후 각각 ios, client, server develop 에서 필요한 기능에 따라 feature 를 따서 작업, 작업이 끝나면 develop 으로 merge
ex) (다른 wiki 에서 참고)
스프린트 마다 feature들을 선정 및 작성한다.
develop에서 feature를 따서 작업을 한다.
작업이 끝난 feature 는 develop 으로 머지된다.
스프린트 단위로 작업이 끝나면 develop 에서 realease로 머지가 된다.(버전 관리)
release에서 QA 이상이 없을 시, 해당 버전이 master 로 배포가 된다.(이때, 병합한 커밋에 Release 버전 태그를 부여!)
QA에서 버그 발생시 hotfix 또는 다음 스프린트 계획으로 작업한다.


### 2. 배포주기
// - 스프린트 작업이 끝나면 release 로 머지 ? 저희가 참고하는 wiki 에는 release 로 일단 머지를 하고 테스트한 후 이상이 없으면 master 로 배포, 이상이 있을 시 hotfix 로 넘기거나 다음주 스프린트로 넘기네요.
- day4 18:30 코드 프리징 시, 릴리즈
- day5 오전에 버그수정이 있었으면 다시 릴리즈
