
<hr>

## 전체 Issue 불러오기
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
| get     | api/issue |전체 Issue 불러오기	|

Request
```
// 자세한 사항은 github에서 filter 추가 시 상단 페이지에 표시되는 url 참고
param {
    q: is:open is:issue author:domino8788 label:"🔙 backend" ...
}
```

Response
status: 200
```
{
    [
        {
            id: 1,
            title: "README 문서 작성",
            status: ENUM(open, closed),
            milestone: {
                title: "1주차 릴리즈",
                due_date: '2020-11-01',
                description: "1주차 릴리즈에 대한 milestone"
            },
            author:{
                id: 1,
                user_id:"camper",
                photo_url: 'http://`~',
                type: "github"
            },
            labels: [{
                id: 1,
                name: "feature",
                description: "기능",
                color: "#465656"
            }]
            assignees: [
            {
                id: 1,
                user_id:"camper",
                photo_url: 'http://`~',
                type: "github"
            },
            {
                id: 2,
                user_id:"camper2",
                photo_url: 'http://`~',
                type: "github"
            }]
        }
    ], ...
}
```

<hr>

## 단일 Issue 불러오기
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
| get     | api/issue/:issue_id |단일 Issue 불러오기	|

### Request
```
```

### Response
status: 200
```
{
            id: 1,
            title: "README 문서 작성",
            status: ENUM(open, closed),
            milestone: {
                title: "1주차 릴리즈",
                due_date: '2020-11-01',
                description: "1주차 릴리즈에 대한 milestone"
            },
            author:{
                id: 1,
                user_id:"camper",
                photo_url: 'http://`~',
                type: "github"
            },
            labels: [{
                id: 1,
                name: "feature",
                description: "기능",
                color: "#465656"
            }]
            assignees: [
            {
                id: 1,
                user_id:"camper",
                photo_url: 'http://`~',
                type: "github"
            },
            {
                id: 2,
                user_id:"camper2",
                photo_url: 'http://`~',
                type: "github"
            }]
}
```

<hr>

## Issue 생성
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
| POST     | api/issue |Issue 생성|

### Request
```
body
{
    title: "새로운 이슈",
    milestod_id: 1,
    author_id: 1,
}
```

### Response
status: 200
```
{
    id: :issue_id,
    title: "새로운 이슈",
    milestone_id:1,
    author_id:1,
    status: ENUM("open", "closed")
}
```

<hr>

## Issue 수정
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
| PUT     | api/issue/:issue_id |Issue 수정|

### Request
```
body
{
    title: "변경된 이슈",
    status: ENUM("open", "closed")
}
```

### Response
status: 200
```
{
    id: :issue_id,
    title: "변경된 이슈",
    milestone_id:1,
    author_id:1,
    status: ENUM("open", "closed")
}
```

<hr>