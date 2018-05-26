
Group | URL | Method | Description | Authentication | Heder | Parameter | Result 
------| --- | ------ | ----------- | -------------- | ----- | ----------| ------
receipt | /receipts | GET | 영수증 리스트 조회 | X | X | 

1. 영수증 조회
 Parameter
1. pageNo => type : Number
2. tag => type : String
3. period => type : String  D : 일간, W : 주간, M : 월간
ex ) receipts?pageNo=1&tag=""&period="D"

Group | URL | Method | Description | Authentication | Heder | Parameter | Result 
------| --- | ------ | ----------- | -------------- | ----- | ----------| ------
receipt | /receipts | POST | 영수증 데이터 입력 | O | Token | 
2. 영수증 입력