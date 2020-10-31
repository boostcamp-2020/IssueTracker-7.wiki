| 메소드 | 경로 | 설명 |
| -------- | -------- | -------- |
|GET     | api/issue/:issue_id/assignee| Issue의 Assignee 불러오기|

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
           user_id: camper1
       },
       {
           id:2,
           user_id: camper2
       }
   ]
}
```