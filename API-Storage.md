## Storage
> [POST /v1/storage/](https://github.com/wafflestudio18-5/team7-server/wiki/API-Storage#%EB%8B%B4%EC%95%84%EA%B0%80%EA%B8%B0)  담아가기   
> [DELETE /v1/storage/](https://github.com/wafflestudio18-5/team7-server/wiki/API-Storage#%EB%8B%B4%EC%95%84%EC%98%A8-%EA%B8%80-%EC%82%AD%EC%A0%9C) 담아온 글 삭제   
> [GET /v1/storage/](https://github.com/wafflestudio18-5/team7-server/wiki/API-Storage#%EB%8B%B4%EC%95%84%EC%98%A8-%EA%B8%80-%EB%AA%A9%EB%A1%9D) 담아온 글 목록   

***

### 담아가기   
   
* URL   
/v1/storage/   
* Method:   
`POST`   
* URL Params   
`None`   
* Data Params   
**Required:**   
담아갈 글       
    `posting_id`   
* Success Response:   
    * Code: 201    
      Content:   
      ```
      {
          "id": User id,   
          "username": User username,
          "stored_postings": [
              {
                  "id": Posting id,
                  "title": Tilte titlename,
                  "content": Posting content,        
                  "stored_at": Storage created_at,
              },
              ...
          ],(담아온 글이 없는 경우 [])
      }
      ```
* Error Response:
* Sample Call:
* Notes:   
***

### 담아온 글 삭제   
   
* URL   
/v1/storage/   
* Method:   
`DELETE`   
* URL Params   
`None`   
* Data Params   
**Required:**   
 담아온 글에서 삭제할 Posting       
    `posting_id`   
* Success Response:   
    * Code: 200    
      Content:   
      ```
      {
          "id": User id,   
          "username": User username,
          "stored_postings": [
              {
                  "id": Posting id,
                  "title": Tilte titlename,
                  "content": Posting content,       
                  "stored_at": Storage created_at,
              },
              ...
          ],(담아온 글이 없는 경우 [])
      }
      ```
* Error Response:
* Sample Call:
* Notes:   
***

### 담아온 글 목록  
   
* URL   
/v1/storage/   
* Method:   
`GET`   
* URL Params   
`page`   
* Data Params   
`None`  
  
* Success Response:   
    * Code: 200    
      Content:   
      ```
      {   
           "stored_postings": [
              {
                  "id": Posting id,
                  "title": Tilte titlename,
                  "content": Posting content,        
                  "stored_at": Storage created_at,
              },
              ...
          ],(담아온 글이 없는 경우 [])  
           "exists_more": Boolean   
      }   
      ```
* Error Response:
* Sample Call:
* Notes:   
