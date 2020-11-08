
<hr>

## 전체 Milestone 불러오기
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
| get     | api/milestone |전체 Milestone 불러오기	|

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
            title: '1주차',
            due_date: 2020-11-03,
            description: '1차 릴리즈'
        },
        {
            id: 2,
            title: '2주차',
            due_date: 2020-11-10,
            description: '2차 릴리즈'
        }
    ]
}
```

<hr>

## Milestone 생성

| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
|post     | api/milestone |Milestone 생성	|

### Request
```
body
{
    title: '3주차',
    due_date: 2020-11-17
    description: '3차 릴리즈'
}
```

### Response
status: 200
```
{
    id: 3,
    title: '3주차',
    due_date: 2020-11-17
    description: '3차 릴리즈'
}
```

<hr>

## Milestone 수정
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
|put     | api/milestone/:milestone_id |Milestone 수정	|

### Request
```
body
{
    title: '3주차',
    due_date: '2020-11-17'
    description: '3차 릴리즈'
}
```

### Response
status: 200
```
{
    id : 3,
    title: '3주차',
    due_date: '2020-11-17'
    description: '3차 릴리즈'
}
```

<hr>

## Milestone 삭제
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
|delete     | api/milestone/:milestone_id |Milestone 삭제	|

### Request
```
```

### Response
status: 200
```
{
    message: '삭제 되었습니다.'
}
```

<hr>

## Issue의 Milestone 불러오기
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
|get     | api/issue/:issue_id/milestone |Issue의 Milestone 불러오기	|

### Request
```
```

### Response
status: 200
```
{
    milestones: [
        {
            id: 1
            title: '1주차',
            due_date: '2020-11-03'
            description: '1차 릴리즈'
            
        }, 
        {
            id: 2
            title: '2주차',
            due_date: '2020-11-10'
            description: '2차 릴리즈'
        }
    ]
}
```

<hr>


## Issue에 Milestone 추가
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
|post     | api/issue/:issue_id/milestone/:milestone_id |Issue에 Milestone 추가	|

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

## Issue에 Milestone 삭제
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
|delete     | api/issue/:issue_id/milestone|Issue에 Milestone 삭제	|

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
