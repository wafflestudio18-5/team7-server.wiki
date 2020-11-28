## Posting
> [GET /titles](https://github.com/wafflestudio18-5/team7-server/wiki/API-Posting#read-titles) : 글감 List  

> [GET /postings](https://github.com/wafflestudio18-5/team7-server/wiki/API-Posting#read-postings) : 글감과 글들 보기  
> [GET /postings/today](https://github.com/wafflestudio18-5/team7-server/wiki/API-Posting#read-postings-today) : 오늘의 글감과 글들 보기  
> [POST /postings](https://github.com/wafflestudio18-5/team7-server/wiki/API-Posting#write-a-posting) : 글 쓰기   
> [GET /postings/{posting_id}](https://github.com/wafflestudio18-5/team7-server/wiki/API-Posting#read-a-posting) : 글 보기  
> [PUT /postings/{posting_id}](https://github.com/wafflestudio18-5/team7-server/wiki/API-Posting#update-a-posting) : 글 수정  
> [DELETE /postings/{posting_id}](https://github.com/wafflestudio18-5/team7-server/wiki/API-Posting#delete-a-posting) : 글 삭제  
> [GET /postings/{user_id}]() : 특정 작가 글들 읽기? 조승한님께 질문  

> [POST /admin/titles](https://github.com/wafflestudio18-5/team7-server/wiki/API-Posting#create-a-title) : 글감 생성  
> [DELETE /admin/titles](https://github.com/wafflestudio18-5/team7-server/wiki/API-Posting#delete-a-title) : 글감 삭제  

---

## Read titles
글감 리스트 보여주기
- **URL**  

  /title

- **Method**  

  `GET`

- **URL Params**
filter 기능을 위해 필요. 

  `time`:StringChoice[day, week, month]. 오늘/이번주/이번달. 없으면 전체

  `order`:StringChoice["earlist", "most_read"]. 없으면 가장 최근 것부터. 

  `official`:Boolean - 공식 글 / 전체 글. 

  `query`:String - 이름으로 글감 검색할 때 사용.

  `cursor`:String, `pageSize`:Int

- **Data Params**
  
  `None`

- **Success Response**:
  - Code: 200

    Content:
    ```
    {
      "titles": [
        {
          "id": Title id,
          "titlename": Title name,
          
        },
        ...
      ], (없으면 [])
      "has_next": Boolean,
      "cursor": String?
    }
    ``` 
- **Error Response**
- **Sample Call**:
- **Notes**: 

## Read postings
해당 글감과 글 리스트

- **URL**

  /postings

- **Method**

  `GET`

- **URL Params**

  **Required**:

  `query`:String - URL Param (글감 이름)

- **Data Params**

  `None`

- **Success Response**
  - code: 200 OK
  - Content:
    ```
    {
      "title": {
        "titlename": 
      },
      "postings": [
        {
          "username": User name,
          "posting": Posting content,
          "created_at": Posting created_at,
        },
        ...
      ], (글이 없으면 [])
      "has_next": Boolean,
      "cursor": String?
    }
    ```

- **Error Response**
  Code: 401 BAD REQUEST   
  Contents: {"error": "the title does not exist"}

- Sample Call:

- Notes: 

## Read postings today
오늘의 글감과 글 리스트

- **URL**

  /postings/today

- **Method**

  `GET`

- **URL Params**

  `None`

- **Data Params**

  `None`

- **Success Response**
  - code: 200 OK
  - Content:
    ```
    {
      "title": Title name,
      "postings": [
        {
          "id": Posting id,
          "username": User name,
          "posting": Posting content,
          "created_at": Posting created_at,
        },
        ...
      ], (글이 없으면 [])
      "has_next": Boolean,
      "cursor": String?    
    }
    ```

- Error Response

- Sample Call:

- Notes: 

## Write a posting
글 쓰기. 

- **URL**

  /postings  

- **Method**

  `POST`

- URL Params

  Optional: 
  `query` : 글감 이름. 

- Data Params

  `None`

- Success Response
  
  Code: 201 CREATED

  Contents:
  ``` 
    {
      "id": Posting id,
      "titlename": Title name,
      "username": User name,
      "posting": Posting content,
      "created_at": Posting created_at,
    }
  ```

- Error Response
- Sample Call:
- Notes: 

## Read a posting
글 읽기. 

- **URL**

  /postings/{posting_id}  

- **Method**

  `GET`

- URL Params

  `query` : 글감 이름. 없어도 글쓰기 가능. 

- Data Params

  `None`

- Success Response
  
  Code: 201 CREATED

  Contents: 
  ```
  {
    "id": Posting id,
    "titlename": Title name,
    "username": User name,
    "posting": Posting content,
    "created_at": Posting created_at,
  }
  ```

- Error Response
- Sample Call:
- Notes: 

## Update a posting
글 수정하기.

- **URL**

  /postings/{posting_id}  

- **Method**

  `PUT`

- URL Params

  `query` : 글감 이름. 없어도 글쓰기 가능. 

- Data Params

  `None`

- Success Response
  
  Code: 200 OK

  Contents: 
  ```
  {
    "id": Posting id,
    "titlename": Title name,
    "username": User name,
    "posting": Posting content,
    "created_at": Posting created_at,
  }
  ```

- Error Response
- Sample Call:
- Notes: 

## Delete a posting
글 삭제하기.

- **URL**

  /postings/{posting_id}  

- **Method**

  `DELETE`

- URL Params

  `query` : 글감 이름. 없어도 글쓰기 가능. 

- Data Params

  `None`

- Success Response
  
  Code: 200 OK

  Contents: `None`

- Error Response
- Sample Call:
- Notes: 


## Create a title
(관리자)글감 생성

- **URL**

  /admin/titles  

- **Method**

  `POST`

- URL Params
  
  **Required**:

  `name`: 글감 이름

- Data Params

  `None`

- Success Response
  
  Code: 201 CREATED

  Contents: `None`

- Error Response
- Sample Call:
- Notes: 

## Delete a title
(관리자)글감 삭제

- **URL**

  /admin/titles  

- **Method**

  `DELETE`

- URL Params
  
  **Required**:

  `name`: 글감 이름

- Data Params

  `None`

- Success Response
  
  Code: 200 OK

  Contents: `None`

- Error Response
- Sample Call:
- Notes: 