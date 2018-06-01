### 1.영수증 목록

- 기본 정보

Group | URL | Method | Description | Authentication | Heder 
------| --- | ------ | ----------- | -------------- | ----- 
receipt | /receipts | GET | 영수증 리스트 조회 | X | X

- 파라메터 정보

ParameterName | Type | Description
------ | --- | ------ 
pageNo | Number | 불러올 페이지 번호
tag | String | 검색할 태그명
period | String | 기간정보 (D : 일간, W : 주간, M : 월간)

- 호출 방법 `receipts?pageNo=1&tag=30대,집사자,태그는,콤마구분&period=D`

--------------------------------

### 2.영수증 입력

- 기본 정보

Group | URL | Method | Description | Authentication | Heder 
------| --- | ------ | ----------- | -------------- | ----- 
receipt | /receipts | POST | 영수증 데이터 입력 | O | Token 

- 파라메터 정보

ParameterName | Type | Description
------ | --- | ------ 
param1 | type | description

- 호출 방법 `receipts`