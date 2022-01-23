
## GET
```
admin/tickets/:id
```

## Header
`Bearer <adminAccessToken>`

## Body Params
| name        | type   | description     | Required |
| ----------- | ------ | --------------- | -------- |
| status | String  | ['confirm-deposit', 'pending-deposit', 'enter', 'non-deposit' ] 중 하나의 값 | Required    |
| _id | String  | 고유 아이디(몽고아이디 형식) | Required    |


## Response 
## data : {ticketStatus}

## 성공시
```json
{
    "status": 200,
    "success": true,
    "data": {
        "_id": "61e0453bb063b6962b939cdc",
        "status": "pending-deposit",
        "phoneNumber": "01094768640",
        "ticketNumber": 2,
        "adminTicket": false,
        "accountName": "이찬진",
        "createdAt": "2022-01-13T15:28:59.133Z",
        "updatedAt": "2022-01-23T13:31:52.097Z",
        "__v": 0
    }
}
```


## 실패시 

### 1. _id가 몽고아이디 형식이 아닐 경우
```json
{
    "status": 400,
    "success": false,
    "message": "검증오류",
    "data": [
        {
            "value": "61e0453bb063b6962b939cd",
            "msg": "몽고아이디 형식이여야 합니다.",
            "param": "_id",
            "location": "params"
        }
    ]
}

### 2. Status가 올바르지 않을 때 
```json
{
    "status": 400,
    "success": false,
    "message": "검증오류",
    "data": [
        {
            "value": "pending-depsit",
            "msg": "Status 필요합니다.",
            "param": "status",
            "location": "body"
        }
    ]
}



