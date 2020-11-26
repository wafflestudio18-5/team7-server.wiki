## Posting
GET /v1/title : 글감 List 조회

POST /v1/title : 글감 생성(관리자만 쓸 수 있도록 하기)

GET /v1/title/{title-pk} : 글감 하나에 있는 글들 조회

DELETE /v1/title : 글감 삭제(글감을 삭제할 일이 있을지 모르겠지만..?)

POST /v1/title/{title-pk}/posting : title-pk에 해당하는 글감에 대한 글쓰기

GET /v1/posting : 앱 켜면 가장 먼저 나오는 오늘의 글감 - 인용구 - 읽을거리 보여주기 

POST /v1/posting : 오늘의 글감에 대한 글 쓰기. `POST /v1/title/{title-pk}/posting`에서 title-pk만 자동으로 정해주는 건데, 사실 이 API가 별도로 있어야 하는지 헷갈림. 

GET /v1/posting/{posting-id} : posting-id에 해당하는 글 보기

PUT /v1/posting/{posting-id} : posting-id 에 해당하는 글 수정

DELETE /v1/posting/{posting-id} : posting-id 에 해당하는 글 삭제


---

## List titles(글감들)
- **URL**  

  /v1/title

- **Method**  

  `GET`

- **URL Params**
filter 기능을 위해 필요. 

  `time` : day, week, month 중 하나. 오늘/이번주/이번달. 없으면 전체

  `order` : earlist, most_read중 하나. 없으면 가장 최근 것부터. 

  `official` : 있으면 공식 글만. 없으면 전체. 

  `query` : 이름으로 글감 검색할 때 사용.

- **Data Params**
  
  `None`

  **Required**:

- **Success Response**
- **Error Response**
- **Sample Call**:
- **Notes**: 

## List postings in a title
- **URL**

  /v1/title/{title-pk}

- **Method**

  `GET`

- **URL Params**

  `None`

- **Data Params**
  **Required**:


- **Success Response**
  - code: 200
  - Content:
    ```
    {
      "title": "TITLE",
      "postings": [
        "title": "TITLE",
        "posting": ......
      ]
    }
    ```

- **Error Response**


- Sample Call:


- Notes: 

## Write a posting
글쓰기 기능입니다. 

- URL

  /v1/title/{title-pk}/posting  
  /v1/posting

- **Method**

  `POST`

- URL Params


- Data Params


- Required:
- Success Response
- Error Response
- Sample Call:
- Notes: 

## Search postings and titles(글감)
- **URL**
- **Method**

  `GET`

- **URL Params**
- **Data Params**
- **Required**:
- **Success Response**
- **Error Response**
- **Sample Call**:
- **Notes**: 
