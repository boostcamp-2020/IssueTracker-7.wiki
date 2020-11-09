
# Comment ---> 확인 필요

<hr>

## 전체 Comment 불러오기
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
| get     | api/issue/:issue_id/comment |전체 Comment 불러오기|

### Request
```
```

### Response

status: 200
```
{
    [
        {
            id: 1,
            content: "이슈 등록 시 입려한 comment",
            updated_at: "2020-11-01 18:13:00",
            mentions: {
                id: 1,
                user_id:"camper",
                photo_url: "https://avatars2.githubusercontent.com/u/61968474?v=4"
            }            
        },
        {
            id: 2,
            content: "새로운 이슈에 달린 comment",
            updated_at: "2020-11-01 19:13:00",
            mentions: {
                id: 2,
                user_id:"camper2",
            photo_url: "https://avatars2.githubusercontent.com/u/61968474?v=4"
            }
        }
    ]
}
```

<hr>

## 단일 Comment 불러오기
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
| get     |api/issue/:issue_id/comment/:comment_id |단일 Comment 불러오기|

### Request
```
```

### Response

status: 200
```
{
    {
        id: 1,
        content: "이슈 등록 시 입려한 comment",
        updated_at: "2020-11-01 18:13:00",
        mentions: {
            id: 1,
            user_id:"camper",
            photo_url: "https://avatars2.githubusercontent.com/u/61968474?v=4"
        }            
    },
}
```


<hr>

## Comment 추가

| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
| POST     |api/issue/:issue_id/comment |Comment 추가|

### Request
```
body {
    content: "새로운 comment",
}
```

### Response
status: 200
```
{
    {
        id: 1,
        content: "이슈 등록 시 입려한 comment",
        updated_at: "2020-11-01 18:13:00",
        mentions: {
            id: 1,
            user_id:"camper",
            photo_url: "https://avatars2.githubusercontent.com/u/61968474?v=4"
        }            
    },
}
```

<hr>

## Comment 수정
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
| PUT    |api/issue/:issue_id/comment/:comment_id|Comment 수정

### Request
```
body {
    content: "수정된 comment",
}
```

### Response
status: 200
```
{
    {
        id: 1,
        content: "수정한 comment",
        updated_at: "2020-11-01 19:16:00",
        mentions: {
            id: 1,
            user_id:"camper",
            photo_url: "https://avatars2.githubusercontent.com/u/61968474?v=4"
        }            
    },
}
```

<hr>

## Comment 삭제
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
| DELETE    |api/issue/:issue_id/comment/:comment_id|Comment 삭제|

### Request
```
```

### Response
status: 200
```
{
    message: "success"   
}
```

<hr>