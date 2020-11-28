## Scrap
> [POST postings/{posting_id}/scrap](https://github.com/wafflestudio18-5/team7-server/wiki/API-Scrap#%EB%8B%B4%EC%95%84%EA%B0%80%EA%B8%B0)  담아가기   
> [DELETE postings/{posting_id}/scrap](https://github.com/wafflestudio18-5/team7-server/wiki/API-Scrap#%EB%8B%B4%EC%95%84%EC%98%A8-%EA%B8%80-%EC%82%AD%EC%A0%9C) 담아온 글 삭제   
> [GET postings/scrapped](https://github.com/wafflestudio18-5/team7-server/wiki/API-Scrap#%EB%8B%B4%EC%95%84%EC%98%A8-%EA%B8%80-%EB%AA%A9%EB%A1%9D) 담아온 글 목록   

***

### 담아가기   
   
* URL   
`postings/{posting_id}/scrap`   
* Method:   
`POST`   
* URL Params   
`None`   
* Data Params.  
      
* Success Response:   
    * Code: 201    
      Content:   
      ```
      {
          "stored_postings": [
              {
                  "id": Posting id,
                  "title": Tilte titlename,
                  "content": Posting content,        
                  "scrapped_at": Scrap created_at,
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
`postings/{posting_id}/scrap`   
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
          "stored_postings": [
              {
                  "id": Posting id,
                  "title": Tilte titlename,
                  "content": Posting content,       
                  "scrapped_at": Scrap created_at,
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
`postings/scrapped`   
* Method:   
`GET`   
* URL Params   
`cursor, page_size`   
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
                  "scrapped_at": Scrap created_at,
              },
              ...
          ],(담아온 글이 없는 경우 [])  
           "has_next": Boolean,
           "cursor": String?(값이 있을 수도 있고 없을 수도 있다.)   
      }   
      ```
* Error Response:
* Sample Call:
* Notes:   
