
<hr>

## 전체 label 불러오기
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
| get     | api/label |전체 label 불러오기	|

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
            name: 'frontend',
            description: '',
            color: ''#000000'
        }
    ]
}
```

<hr>

## 단일 label 불러오기

| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
| get     | api/label/:label_id |단일 label 불러오기	|

### Request
```
```

### Response
status: 200
```
{
    id: 1,
    name: 'frontend',
    color: '#000000',
    description: 'text'
}
```

<hr>

## label 생성
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
| post     | api/label|label 생성	|

### Request
```
body 
{
    id: 1,
    name: 'backend',
    description: 'text',
    color: '#cccccc',
}
```

### Response
status: 200
```
{
    status: 'ok'
}
```

<hr>

## label 수정
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
|put     | api/label/:label_id|label 수정    |

### Request
```
body 
{
    id: 1,
    name: 'feature',
    description: 'text',
    color: '#eeeeee',
}
```

### Response
status: 200
```
{
    status: 'ok'
}
```

<hr>

## label 삭제
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
|delete     | api/label/:label_id|label 삭제    |

### Request
```
```

### Response
status: 200
```
{
    status: 'ok'
}
```

<hr>

## Issue의 label 불러오기
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
|get     | api/issue/:issue_id/label|Issue의 label 불러오기    |

### Request
```
```

### Response
status: 200
```
{
    title: "새로운 이슈"
    labels: [
        {
            id: 1,
            name: "frontend",
            color: "#000000",
            description: ''
        },
        {
            id: 2,
            name: "backend",
            color: "#cccccc",
            description: ''
        }
    ]
}
```

<hr>

## Issue에 label 추가
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
|post     | api/issue/:issue_id/label|Issue에 label 추가    |

### Request
```
```

### Response
status: 200
```
{ 
    issueId: 1,
    labelId: 6,
    createAt: "2020-11-08T15:14:16.618Z",
    updatedAt: "2020-11-08T15:14:16.618Z"
}
```

<hr>

## Issue의 label 삭제
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
|delete     | api/issue/:issue_id/label/:label_id|Issue의 label 삭제    |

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
