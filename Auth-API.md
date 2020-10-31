<hr>

## 회원가입
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
| POST     | api/auth/signup     | 회원가입     |


### Request
```
body
{
    user_id: 'boostcamper',
    password: '1q2w3e4r',
    name: "camper"
}
```

### Response
status: 302
```
redirect: /login
```

<hr>

## 로그인
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
| POST     | api/auth/signin     | 로그인     |


### Request
```
body
{
    user_id: 'boostcamper',
    password: '1q2w3e4r',
}
```

### Response
status: 200
```
 token: 'asdfsadf349923483425dsf',
 name: "domino8788",
 type: "",
```

<hr>

## 깃헙 로그인 및 회원가입
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
| POST     | api/auth/github     |  깃헙 로그인 및 회원가입    |


### Request
```
redirect: github oauth page
```

### Response
status: 302
```
redirect: /api/auth/github/callback    
if success: redirect: /login
if failure: redirect: /login
```

<hr>

## 애플 로그인 및 회원가입 // 보류
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
| POST     | api/auth/apple     |  애플 로그인 및 회원가입    |


### Request
```
body
{
    user_id: 'domino8788',   
}
```

### Response

status: 302
```
{
     token: 'asdfsadf349923483425dsf',
     name: "domino8788",
     type: "apple"
}
```

<hr>

## 토큰
| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
| get     | api/auth/token     |토큰 발급|

### Request
```
{}
```

### Response
status: 200
```
{
    token: 'asdfsadf349923483425dsf',
    name: "domino8788",
    type: "token_type"
}
```

<hr>

