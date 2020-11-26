## Subscribe
> `POST /v1/subscribe/` subscribe 구독하기   
> `DELETE /v1/subscribe/` unsubscribe 구독취소하기   
> `GET /v1/subscribe/` 구독한 작가들의 **글** 리스트   
> `GET /v1/subscribe/writer/` 내가 구독한 작가목록__ **구독목록(내가구독)**     
> `GET /v1/subscribe/subscriber/` 나를 구독한 사람목록__ **구독목록(나를 구독)**   

***

###  Subscribe
구독할 작성자의 페이지에서 `구독하기` 버튼
* URL   
/v1/subscribe/   
* Method:   
`POST`   
* URL Params   
`None`   
* Data Params   
**Required:**     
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
              }
          ],
      }
      ```
* Error Response:
* Sample Call:
* Notes: