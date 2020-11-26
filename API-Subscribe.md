## Subscribe
> `POST /v1/subscribe/` subscribe 구독하기   
> `DELETE /v1/subscribe/` unsubscribe 구독취소하기   
> `GET /v1/subscribe/` 구독한 작가들의 **글** 리스트   
> `GET /v1/subscribe/writer/` 내가 구독한 작가목록__ **구독목록(내가구독)**     
> `GET /v1/subscribe/subscriber/` 나를 구독한 사람목록__ **구독목록(나를 구독)**   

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

###  구독한 작가들의 글 목록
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
                  "title": Title titlename (or id?),
                  "content": Posting content,
                  "writer": User username (or id?),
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

###  구독한 작가 목록
구독목록 - 내가 구독  
* URL   
/v1/subscribe/writer/   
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
/v1/subscribe/subscriber/   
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