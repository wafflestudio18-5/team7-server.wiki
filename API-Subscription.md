## Subscription
> [POST /users/{user_id}/subscribe](https://github.com/wafflestudio18-5/team7-server/wiki/API-Subscription#subscribe) 구독하기   
> [POST /users/{user_id}/unsubscribe ](https://github.com/wafflestudio18-5/team7-server/wiki/API-Subscription#unsubscribe) 구독취소   
> [GET /postings/subscribed ](https://github.com/wafflestudio18-5/team7-server/wiki/API-Subscription#%EA%B5%AC%EB%8F%85-%EA%B8%80-%EB%AA%A9%EB%A1%9D) 구독 글 목록 (구독 메뉴 메인화면)   
> [GET /users/subscribed ](https://github.com/wafflestudio18-5/team7-server/wiki/API-Subscription#%EA%B5%AC%EB%8F%85-%EC%9E%91%EA%B0%80-%EB%AA%A9%EB%A1%9D) 구독 작가 목록 (구독 - 내가 구독)     
> [GET /users/subscriber ](https://github.com/wafflestudio18-5/team7-server/wiki/API-Subscription#%EB%82%98%EB%A5%BC-%EA%B5%AC%EB%8F%85%ED%95%98%EB%8A%94-%EA%B5%AC%EB%8F%85%EC%9E%90-%EB%AA%A9%EB%A1%9D) 구독자 목록 (구독 - 나를 구독) 

***

###  Subscribe
구독하기
* URL   
`/users/{user_id}/subscribe`    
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
    * 존재하지 않는 유저     
      Code: 400   
      Content:
      ```
         {
             "errorcode": "10003",
             "message": "User does not exist"
         }
      ```
    * 이미 구독한 User에 대한 구독 요청     
      Code: 400   
      Content:
      ```
         {
             "errorcode": "30001",
             "message": "User is already subscribed"
         }
      ```
* Sample Call:
* Notes:   

***
###  Unsubscribe
구독취소
* URL   
`/users/{user_id}/unsubscribe`    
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
    * 존재하지 않는 유저     
      Code: 400   
      Content:
      ```
         {
             "errorcode": "10003",
             "message": "User does not exist"
         }
      ```
    * 구독하고 있지 않은 User에 대한 구독취소 요청     
      Code: 400   
      Content:
      ```
         {
             "errorcode": "30002",
             "message": "User is not subscribed"
         }
      ```
* Sample Call:
* Notes:   

***

###  구독 글 목록
구독 메뉴의 메인페이지, 내가 구독한 작가들의 글들 최신순으로 나열   
* URL   
`/postings/subscribed`   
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
          "stored_postings": [ (내가 구독하는 작가들의 글)
              {
                "id": Posting id,
                "writer": { 
                  "id": User id,
                  "nickname": String // User nickname,
                }
                "title": String // Title name,
                "content": String // Posting content,
                "alignment": ["LEFT"/"CENTER"] // Posting alignment,
                "created_at": String // Posting created_at,
                "is_public": Boolean,
              },
              ...
          ],(구독하는 작가의 글들이 없는 경우 [])
           "has_next": Boolean,
           "cursor": String?(값이 있을 수도 있고 없을 수도 있음)
      }
      ```
* Error Response:
* Sample Call:
* Notes:   

***

###  구독 작가 목록
구독목록 - 내가 구독  
* URL   
`/users/subscribed`    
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
          "writers": [ (내가 구독하는 작가들)
              {
                  "id": User id,
                  "nickname": UserProfile nickname,
                  "description": UserProfile description,
              },
              ...
          ],(구독하는 작가(User)가 없는 경우 [])
          "has_next": Boolean,
          "cursor": String?(값이 있을 수도 있고 없을 수도 있음)
      }
      ```
* Error Response:
* Sample Call:
* Notes:   

***

###  나를 구독하는 구독자 목록
구독목록 - 나를 구독  
* URL   
`/users/subscriber`      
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
          "subscribers": [ (나를 구독하는 구독자들)
              {
                  "id": User id,
                  "nickname": UserProfile nickname,
                  "description": UserProfile description,
              },
              ...
          ],(나를 구독하는 User가 없는 경우 [])
          "has_next": Boolean,
          "cursor": String?(값이 있을 수도 있고 없을 수도 있음)
      }
      ```
* Error Response:
* Sample Call:
* Notes: