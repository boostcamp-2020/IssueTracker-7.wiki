### auth
|메소드|경로|설명|링크|
|-|-|-|-|
|POST	|api/user/signup|회원가입|[링크]()
|POST	|api/user/login|로그인|[링크]()
|GET	|api/user/auth/github|깃헙 로그인 및 회원가입|[링크]()
|POST	|api/user/auth/apple|애플 로그인 및 회원가입|[링크]()

### Issue
|메소드|경로|설명|링크|
|-|-|-|-|
|GET	|api/issue|전체 Issue 불러오기|[링크]()
|GET	|api/issue/:issue_id|Issue 불러오기|[링크]()
|POST	|api/issue|Issue 생성|[링크]()
|PUT	|api/issue/:issue_id|Issue 수정|[링크]()


### Comment
|메소드|경로|설명|링크|
|-|-|-|-|
|GET	|api/issue/:issue_id/comment|전체 Comment 불러오기|[링크]()
|GET	|api/issue/:issue_id/comment/:comment_id|단일 Comment 불러오기|[링크]()
|POST	|api/issue/:issue_id/comment|Comment 추가|[링크]()
|PUT	|api/issue/:issue_id/comment/:comment_id|Comment 수정|[링크]()
|DELETE	|api/issue/:issue_id/comment/:comment_id|Comment 삭제|[링크]()

### Assignee
|메소드|경로|설명|링크|
|-|-|-|-|
|GET	|api/assignee|전체 Assignee 불러오기|[링크]()
|GET	|api/issue/:issue_id/assignee|Issue의 Assignee 불러오기|[링크]()
|GET	|api/issue/:issue_id/assignee/:assignee_id|단일 Assignee 불러오기|[링크]()
|POST	|api/issue/:issue_id/assignee|Issue에 Assignee 추가|[링크]()
|DELETE	|api/issue/:issue_id/assignee/:assinee_id|이슈에 Assignee 삭제|[링크]()


### Label - 전체 Label에 대한 CRUD
|메소드|경로|설명|링크|
|-|-|-|-|
|GET	|api/label|전체 label 불러오기|[링크]()
|GET	|api/label/:label_id|단일 label 불러오기|[링크]()
|POST	|api/label|label 생성|[링크]()
|PUT	|api/label/:label_id|label 수정|[링크]()
|DELETE	|api/label/:label_id|label 삭제|[링크]()


### Label - Issue의 Label에 대한 CRUD
|메소드|경로|설명|링크|
|-|-|-|-|
|GET	|api/issue/:issue_id/label|Issue의 Label 불러오기|[링크]()
|POST	|api/issue/:issue_id/label|Issue에 Label 추가|[링크]()
|DELETE	|api/issue/:issue_id/label/:label_id|Issue에 Label 삭제|[링크]()


### Milestone - 전체 Milestone에 대한 CRUD
|메소드|경로|설명|링크|
|-|-|-|-|
|GET	|api/milestone|milestone 불러오기|[링크]()
|POST	|api/milestone|milestone 생성|[링크]()
|PUT	|api/milestone/:milestone_id|milestone 수정|[링크]()
|DELETE	|api/milestone/:milestone_id|milestone 삭제|[링크]()

### Milestone - Issue의 Milestone에 대한 CRUD
|메소드|경로|설명|링크|
|-|-|-|-|
|GET	|api/issue/:issue_id/milestone|milestone 불러오기|[링크]()
|GET	|api/issue/:issue_id/milestone/:milestone_id|milestone 불러오기|[링크]()
|POST	|api/issue/:issue_id/milestone|milestone 생성|[링크]()
|PUT	|api/issue/:issue_id/milestone/:milestone_id|milestone 수정|[링크]()
|DELETE	|api/issue/:issue_id/milestone/:milestone_id|milestone 삭제|[링크]()