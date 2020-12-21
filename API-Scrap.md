## Scrap
> [POST postings/{posting_id}/scrap](https://github.com/wafflestudio18-5/team7-server/wiki/API-Scrap#%EB%8B%B4%EC%95%84%EA%B0%80%EA%B8%B0)  담아가기   
> [POST postings/{posting_id}/unscrap](https://github.com/wafflestudio18-5/team7-server/wiki/API-Scrap#%EB%8B%B4%EC%95%84%EC%98%A8-%EA%B8%80-%EC%82%AD%EC%A0%9C) 담아온 글 삭제   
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
`None`      
* Success Response:   
    * Code: 200    
      Content:               
* Error Response:   
    * 존재하지 않는 게시글(담아가기 전에 게시글이 삭제된 경우)   
      Code: 400      
      Content:   
      ```
             {
                 "errorcode": "20003",
                 "message": "Posting does not exist"
             }
      ```    
    * 이미 담아간(스크랩한) 글에 대한 담아가기 요청   
      Code: 400      
      Content:   
      ```
             {
                 "errorcode": "40001",
                 "message": "Posting is already scrapped"
             }
      ```
* Sample Call:
* Notes:   
***

### 담아온 글 삭제   
   
* URL   
`postings/{posting_id}/unscrap`   
* Method:   
`POST`   
* URL Params   
`None`   
* Data Params   
`None`
* Success Response:   
    * Code: 200    
      Content:         
* Error Response:
    * 존재하지 않는 게시글(unscrap전에 게시글이 삭제된 경우)   
      Code: 400      
      Content:   
      ```
             {
                 "errorcode": "20003",
                 "message": "Posting does not exist"
             }
      ```
    * 담지 않은(스크랩하지 않은) 글에 대한 담기취소 요청   
      Code: 400      
      Content:   
      ```
             {
                 "errorcode": "40002",
                 "message": "Posting is not scrapped"
             }
      ```   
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
           "cursor": String?(값이 있을 수도 있고 없을 수도 있음)   
      }   
      ```
* Error Response:
* Sample Call:
* Notes:   
