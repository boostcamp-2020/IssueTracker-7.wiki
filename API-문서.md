### Auth
|메소드|경로|설명|링크|
|-|-|-|-|
|POST	|api/signup|회원가입|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Auth-API#%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)
|POST	|api/signin|로그인|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Auth-API#%EB%A1%9C%EA%B7%B8%EC%9D%B8)
|GET	|api/auth/github|깃헙 로그인 및 회원가입|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Auth-API#%EA%B9%83%ED%97%99-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EB%B0%8F-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)
|POST	|api/auth/apple|애플 로그인 및 회원가입|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Auth-API#%EC%95%A0%ED%94%8C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EB%B0%8F-%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85--%EB%B3%B4%EB%A5%98)
|GET	|api/auth/token|토큰 발급|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Auth-API#%ED%86%A0%ED%81%B0)

### User
|메소드|경로|설명|링크|
|-|-|-|-|
|GET	|api/user|전체 User 불러오기|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/User-API#%EC%A0%84%EC%B2%B4-user-%EB%B6%88%EB%9F%AC%EC%98%A4%EA%B8%B0)

### Issue
|메소드|경로|설명|링크|
|-|-|-|-|
|GET	|api/issue|전체 Issue 불러오기|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Issue-API#%EC%A0%84%EC%B2%B4-issue-%EB%B6%88%EB%9F%AC%EC%98%A4%EA%B8%B0)
|GET	|api/issue/:issue_id|단일 Issue 불러오기|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Issue-API#%EB%8B%A8%EC%9D%BC-issue-%EB%B6%88%EB%9F%AC%EC%98%A4%EA%B8%B0)
|POST	|api/issue|Issue 생성|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Issue-API#issue-%EC%83%9D%EC%84%B1)
|PUT	|api/issue/:issue_id|Issue 수정|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Issue-API#issue-%EC%88%98%EC%A0%95)


### Comment
|메소드|경로|설명|링크|
|-|-|-|-|
|GET	|api/issue/:issue_id/comment|전체 Comment 불러오기|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Comment-API#comment-----%ED%99%95%EC%9D%B8-%ED%95%84%EC%9A%94)
|GET	|api/issue/:issue_id/comment/:comment_id|단일 Comment 불러오기|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Comment-API#%EB%8B%A8%EC%9D%BC-comment-%EB%B6%88%EB%9F%AC%EC%98%A4%EA%B8%B0)
|POST	|api/issue/:issue_id/comment|Comment 추가|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Comment-API#comment-%EC%B6%94%EA%B0%80)
|PUT	|api/issue/:issue_id/comment/:comment_id|Comment 수정|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Comment-API#comment-%EC%88%98%EC%A0%95)
|DELETE	|api/issue/:issue_id/comment/:comment_id|Comment 삭제|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Comment-API#comment-%EC%82%AD%EC%A0%9C)

### Assignee
|메소드|경로|설명|링크|
|-|-|-|-|
|GET	|api/user|전체 User 불러오기|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/User-API#%EC%A0%84%EC%B2%B4-user-%EB%B6%88%EB%9F%AC%EC%98%A4%EA%B8%B0)
|GET	|api/issue/:issue_id/assignee|Issue의 Assignee 불러오기|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Assingnee-API#issue%EC%9D%98-assignee-%EB%B6%88%EB%9F%AC%EC%98%A4%EA%B8%B0)
|GET	|api/issue/:issue_id/assignee/:assignee_id|단일 Assignee 불러오기|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Assingnee-API#%EB%8B%A8%EC%9D%BC-assignee-%EB%B6%88%EB%9F%AC%EC%98%A4%EA%B8%B0)
|POST	|api/issue/:issue_id/assignee|Issue에 Assignee 추가|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Assingnee-API#issue%EC%97%90-assignee-%EC%B6%94%EA%B0%80)
|DELETE	|api/issue/:issue_id/assignee/:assinee_id|이슈에 Assignee 삭제|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Assingnee-API#issue%EC%97%90-assignee-%EC%82%AD%EC%A0%9C)


### Label - 전체 Label에 대한 CRUD
|메소드|경로|설명|링크|
|-|-|-|-|
|GET	|api/label|전체 label 불러오기|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Label--API#%EC%A0%84%EC%B2%B4-label-%EB%B6%88%EB%9F%AC%EC%98%A4%EA%B8%B0)
|GET	|api/label/:label_id|단일 label 불러오기|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Label--API#%EB%8B%A8%EC%9D%BC-label-%EB%B6%88%EB%9F%AC%EC%98%A4%EA%B8%B0)
|POST	|api/label|label 생성|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Label--API#label-%EC%83%9D%EC%84%B1)
|PUT	|api/label/:label_id|label 수정|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Label--API#label-%EC%88%98%EC%A0%95)
|DELETE	|api/label/:label_id|label 삭제|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Label--API#label-%EC%82%AD%EC%A0%9C)


### Label - Issue의 Label에 대한 CRUD
|메소드|경로|설명|링크|
|-|-|-|-|
|GET	|api/issue/:issue_id/label|Issue의 Label 불러오기|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Label--API#issue%EC%9D%98-label-%EB%B6%88%EB%9F%AC%EC%98%A4%EA%B8%B0)
|POST	|api/issue/:issue_id/label|Issue에 Label 추가|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Label--API#issue%EC%97%90-label-%EC%B6%94%EA%B0%80)
|DELETE	|api/issue/:issue_id/label/:label_id|Issue에 Label 삭제|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Label--API#issue%EC%9D%98-label-%EC%82%AD%EC%A0%9C)


### Milestone - 전체 Milestone에 대한 CRUD
|메소드|경로|설명|링크|
|-|-|-|-|
|GET	|api/milestone|milestone 불러오기|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Milestone-API#%EC%A0%84%EC%B2%B4-milestone-%EB%B6%88%EB%9F%AC%EC%98%A4%EA%B8%B0)
|POST	|api/milestone|milestone 생성|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Milestone-API#milestone-%EC%83%9D%EC%84%B1)
|PUT	|api/milestone/:milestone_id|milestone 수정|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Milestone-API#milestone-%EC%88%98%EC%A0%95)
|DELETE	|api/milestone/:milestone_id|milestone 삭제|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Milestone-API#milestone-%EC%82%AD%EC%A0%9C)

### Milestone - Issue의 Milestone에 대한 CRUD
|메소드|경로|설명|링크|
|-|-|-|-|
|GET	|api/issue/:issue_id/milestone|Issue의 milestone 불러오기|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Milestone-API#issue%EC%9D%98-milestone-%EB%B6%88%EB%9F%AC%EC%98%A4%EA%B8%B0)
|POST	|api/issue/:issue_id/milestone/:milestone_id|Issue에 milestone 추가|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Milestone-API#issue%EC%97%90-milestone-%EC%B6%94%EA%B0%80)
|DELETE	|api/issue/:issue_id/milestone/:milestone_id|Issue의 milestone 삭제|[링크](https://github.com/boostcamp-2020/IssueTracker-7/wiki/Milestone-API#issue%EC%97%90-milestone-%EC%82%AD%EC%A0%9C)