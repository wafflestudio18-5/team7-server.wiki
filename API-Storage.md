## Storage
> POST /v1/storage/  담아가기   
> DELETE /v1/storage/ 담아온 글 삭제   
> GET /v1/storage/ 담아온 글 목록   

***

### 담아가기   
   
* URL   
/v1/subscription/   
* Method:   
`POST`   
* URL Params   
`None`   
* Data Params   
**Required:**   
구독할 User       
    `writer_id` #글 작성자(피구독자)   
* Success Response:   
    * Code: 201    
      Content:   
      ```
      {
          "id": User id,   
          "username": User username,
          "writers": [
              {
                  "id": User id,
                  "username": User username,
                  "description": User description,
              },
              ...
          ],(구독하는 writer(User)가 없는 경우 [])
      }
      ```
* Error Response:
* Sample Call:
* Notes:   
***

### 담아온 글 삭제   
   
* URL   
/v1/subscription/   
* Method:   
`POST`   
* URL Params   
`None`   
* Data Params   
**Required:**   
구독할 User       
    `writer_id` #글 작성자(피구독자)   
* Success Response:   
    * Code: 201    
      Content:   
      ```
      {
          "id": User id,   
          "username": User username,
          "writers": [
              {
                  "id": User id,
                  "username": User username,
                  "description": User description,
              },
              ...
          ],(구독하는 writer(User)가 없는 경우 [])
      }
      ```
* Error Response:
* Sample Call:
* Notes:   
***

### 담아온 글 목록  
   
* URL   
/v1/subscription/   
* Method:   
`POST`   
* URL Params   
`None`   
* Data Params   
**Required:**   
구독할 User       
    `writer_id` #글 작성자(피구독자)   
* Success Response:   
    * Code: 201    
      Content:   
      ```
      {
          "id": User id,   
          "username": User username,
          "writers": [
              {
                  "id": User id,
                  "username": User username,
                  "description": User description,
              },
              ...
          ],(구독하는 writer(User)가 없는 경우 [])
      }
      ```
* Error Response:
* Sample Call:
* Notes:   
