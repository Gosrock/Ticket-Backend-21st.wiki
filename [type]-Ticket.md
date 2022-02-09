## Ticket : object
| Name             | Type   | Description           |
| ---------------- | ------ | --------------------- |
| _id | String |   고유 아이디  |
| status      | String | ['confirm-deposit', 'pending-deposit', 'enter', 'non-deposit' ] 중 하나의 값 |
| phoneNumber | String or null | 전화번호( 어드민 티켓인 경우 없을 수있음) |
| ticketNumber | Number |  티켓 연번   |
| adminTicket | Boolean |  공짜티켓은 true  공짜티켓이 아닌경우 false |
| accountName | String | 입금자명  |
| createdAt | String |UTC +00 기준 티켓 발급 일시  |
| updatedAt | String |UTC +00 티켓 정보가 업데이트 된 시간  |
| studentID | String |  (코로나대응) 학번 정보 추가  |
| smallGroup | Boolean | (코로나대응) 소모임 여부  |
| manager | String or null |  티켓의 정보를 수정한 관련관리자 아이디  |

## 티켓 상태

![image 3](https://user-images.githubusercontent.com/13329304/149650903-ae7503ba-f368-4a6d-a429-1c2f3a20736e.png)

['confirm-deposit', 'pending-deposit', 'enter', 'non-deposit' ]
 - confirm-deposit 입금 확인 완료된 상태
 - pending-deposit 입금 확인 중인 상태
 - enter 입장 완료된 상태
 - non-deposit 미입금 처리

## createdAt 
관리자 페이지 인경우 moment 사용해서 로컬 시간대(UTC +9) 로 변경 하셔야합니다.

```json
        {
            "status": "pending-deposit",
            "phoneNumber": "01094768640",
            "ticketNumber": 6,
            "adminTicket": false,
            "accountName": "이찬진",
            "_id": "61e04612a23178aaf5c2631d",
            "createdAt": "2022-01-13T15:32:34.100Z",
        }
```

