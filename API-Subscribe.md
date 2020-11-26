## Subscribe
> [POST /v1/subscribe/ 구독하기](https://github.com/wafflestudio18-5/team7-server/wiki/API-Subscribe#subscribe)   
> [DELETE /v1/subscribe/ 구독취소](https://github.com/wafflestudio18-5/team7-server/wiki/API-Subscribe#unsubscribe)   
> [GET /v1/subscribe/ 구독 글 목록](https://github.com/wafflestudio18-5/team7-server/wiki/API-Subscribe#%EA%B5%AC%EB%8F%85-%EA%B8%80-%EB%AA%A9%EB%A1%9D)   
> [GET /v1/subscribe/writers/ 구독 작가 목록](https://github.com/wafflestudio18-5/team7-server/wiki/API-Subscribe#%EA%B5%AC%EB%8F%85-%EC%9E%91%EA%B0%80-%EB%AA%A9%EB%A1%9D)     
> [GET /v1/subscribe/subscribers/ 구독자 목록](https://github.com/wafflestudio18-5/team7-server/wiki/API-Subscribe#%EB%82%98%EB%A5%BC-%EA%B5%AC%EB%8F%85%ED%95%98%EB%8A%94-%EA%B5%AC%EB%8F%85%EC%9E%90-%EB%AA%A9%EB%A1%9D) 

***

###  Subscribe
구독하기
* URL   
/v1/subscribe/   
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
###  Unsubscribe
구독취소
* URL   
/v1/subscribe/   
* Method:   
`DELETE`   
* URL Params   
`None`   
* Data Params   
**Required:**   
구독 취소할 User     
    `writer_id` #글 작성자(피구독자)   
* Success Response:   
    * Code: 200    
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
          ],(구독하는 작가(User)가 없는 경우 [])
      }
      ```
* Error Response:
* Sample Call:
* Notes:   

***

###  구독 글 목록
구독 메뉴의 메인페이지, 내가 구독한 작가들의 글들 최신순으로 나열   
* URL   
/v1/subscribe/   
* Method:   
`GET`   
* URL Params   
`None`   
* Data Params   
`None`   
* Success Response:   
    * Code: 200    
      Content:   
      ```
      {
          "id": User id,   
          "username": User username,
          "postings": [ (내가 구독하는 작가들의 글)
              {
                  "id": Posting id,
                  "title": Title titlename (or id?)(or Title Object?{}),
                  "content": Posting content,
                  "writer": User username (or id?)(or User obejct?{}),
                  "created_at": Posting created_at,
              },
              ...
          ],(구독하는 작가의 글들이 없는 경우 [])
      }
      ```
* Error Response:
* Sample Call:
* Notes:   

***

###  구독 작가 목록
구독목록 - 내가 구독  
* URL   
/v1/subscribe/writers/   
* Method:   
`GET`   
* URL Params   
`None`   
* Data Params   
`None`   
* Success Response:   
    * Code: 200    
      Content:   
      ```
      {
          "id": User id,   
          "username": User username,
          "writers": [ (내가 구독하는 작가들)
              {
                  "id": User id,
                  "username": User username,
                  "description": User description,
              },
              ...
          ],(구독하는 작가(User)가 없는 경우 [])
      }
      ```
* Error Response:
* Sample Call:
* Notes:   

***

###  나를 구독하는 구독자 목록
구독목록 - 나를 구독  
* URL   
/v1/subscribe/subscribers/   
* Method:   
`GET`   
* URL Params   
`None`   
* Data Params   
`None`   
* Success Response:   
    * Code: 200    
      Content:   
      ```
      {
          "id": User id,   
          "username": User username,
          "subscribers": [ (나를 구독하는 구독자들)
              {
                  "id": User id,
                  "username": User username,
                  "description": User description,
              },
              ...
          ],(나를 구독하는 User가 없는 경우 [])
      }
      ```
* Error Response:
* Sample Call:
* Notes: