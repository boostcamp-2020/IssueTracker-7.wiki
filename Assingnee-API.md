<hr>

## 전체 Assignee 불러오기 
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
|GET     | api/assignee|전체 Assignee 불러오기    |

### Request
```
```

### Response

status: 200
```
{ 
   [
       {
           id:1,
           user_id: camper1,
           photo_url: "https://avatars2.githubusercontent.com/u/61
       },
       {
           id:2,
           user_id: camper2,
           photo_url: "https://avatars2.githubusercontent.com/u/61
       }
   ]
}
```

<hr>

## Issue의 Assignee 불러오기
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
|GET     | api/issue/:issue_id/assignee|Issue의 Assignee 불러오기 |

### Request
```
```

### Response
status: 200
```
{ 
   [
       {
           id:1,
           user_id: camper1,
           photo_url: "https://avatars2.githubusercontent.com/u/61
       },
       {
           id:2,
           user_id: camper2,
           photo_url: "https://avatars2.githubusercontent.com/u/61
       }
   ]
}
```

<hr>

## 단일 Assignee 불러오기
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
|GET     | api/issue/:issue_id/assignee/:assignee_id| 단일 Assignee 불러오기|

### Request
```
```

### Response
status: 200
```
{ 
   {
       id:1,
       user_id: camper1,
       photo_url: "https://avatars2.githubusercontent.com/u/61,
       user_has_issue: {...}
   }
}
```

<hr>

## Issue에 Assignee 추가

| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
|POST     | api/issue/:issue_id/assignee|Issue에 Assignee 추가|

### Request
```
body
{
    user_id: 1
}
```

### Response

status: 200
```
{ 
   {
       id:1,
       user_id: camper1,
       photo_url: "https://avatars2.githubusercontent.com/u/61,
       user_has_issue: {...}
   }
}
```

<hr>

## Issue에 Assignee 삭제

| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
|DELETE     | api/issue/:issue_id/assignee/:assignee_id|Issue에 Assignee 삭제|

### Request
```
```

### Response

status: 200
```
{ 
   message: 'success'
}
```
<hr>