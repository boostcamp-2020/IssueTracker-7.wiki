
<hr>

## 전체 Issue 불러오기
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
| get     | api/issue |전체 Issue 불러오기	|

Request
```
param {
    milestone_id: 1,
    author_id: 1,
    label_id: 1,
    assignee_id:1,
    is_filter: ENUM(open, closed, yours, assign, mentioning)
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
            milestone: {
                title: "1주차 릴리즈",
                due_date: '2020-11-01',
                description: "1주차 릴리즈에 대한 milestone"
            },
            author:{
                id: 1,
                user_id:"camper",
            },
            status: ENUM(open, closed)
            labels: [{
                id: 1,
                name: "feature",
                description: "기능",
                color: "#465656"
            }]
            assignees: [
            {
                id:1,
                user_id: "camper1",
            },
            {
                id: 2,
                user_id:"camper2",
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
    milestone: {
        title: "1주차 릴리즈",
        due_date: '2020-11-01',
        description: "1주차 릴리즈에 대한 milestone"
    },
    author:{
        id: 1,
        user_id:"camper",
    },
    status: ENUM(open, closed)
    labels: [{
        id: 1,
        name: "feature",
        description: "기능",
        color: "#465656"
    }]
    assignees: [
    {
        id:1,
        user_id: "camper1",
    },
    {
        id: 2,
        user_id:"camper2",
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
    status: "open"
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
    status: "open"
}
```

<hr>