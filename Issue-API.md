
<hr>

## 전체 Issue 불러오기
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
| get     | api/issue |전체 Issue 불러오기	|

### Request
```
// 자세한 사항은 github에서 filter 추가 시 상단 페이지에 표시되는 url 참고
param {
    q: is:open is:issue author:domino8788 label:"🔙 backend" ...
}
```

### Response
status: 200
```
{
    [
        {
            id: 1,
            title: "README 문서 작성",
            status: ENUM(open, closed),
            created_at: '2020-10-28 00:00:00',
            updated_at: '2020-11-04 16-03-10',
            labels: [{
                id: 1,
                name: "feature",
                description: "기능",
                color: "#465656"
            }],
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
            }],
            author:{
                id: 1,
                user_id:"camper",
                photo_url: 'http://`~',
                type: "github"
            },
            milestone: {
                id: 1,
                title: "1주차 릴리즈",
                due_date: '2020-11-01',
                description: "1주차 릴리즈에 대한 milestone"
            },
            "comments": [
            {
                "id": 1,
                "content": "comment 테스트",
                "created_at": "2020-10-20 00:00:00",
                "updated_at": "2020-10-20 00:00:00",
                "user_id": 1,
                "mentions": {
                    "id": 1,
                    "user_id": "12322445",
                    "photo_url": null,
                    "type": "github"
                }
            }]
        },...
    ]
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
    "id": 1,
    "title": "README 문서 작성",
    "status": ENUM(open, closed),
    "created_at": "2020-10-28 00:00:00",
    "updated_at": "2020-11-04 16:03:10",
    "author": {
        "id": 5,
        "user_id": "camper",
        "photo_url": 'http://`~',
        "type": "github"
    }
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
    title: "새로운 이슈", // not null
    milestone_id: 1, // nullable
    content: 'new content', //not null
    label_id_list: [1,2,3], //nullable
    assignee_id_list: [1,2,3], //nullable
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
    created_at: "2020-10-28 00:00:00",
    updated_at: "2020-11-04 16:03:10",
    author: {
        id: 5,
        user_id: "camper",
        photo_url: 'http://`~',
        type: "github"
    }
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