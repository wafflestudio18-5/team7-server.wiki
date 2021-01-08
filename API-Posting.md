## Posting
> [GET /titles](https://github.com/wafflestudio18-5/team7-server/wiki/API-Posting#read-titles) : 글감 List   
> [POST /titles](https://github.com/wafflestudio18-5/team7-server/wiki/API-Posting#create-titles) : 글감 만들기  
> [GET /titles/{title_id}/postings](https://github.com/wafflestudio18-5/team7-server/wiki/API-Posting#read-postings) : 해당 글감으로된 글 목록  
> [GET /titles/today](https://github.com/wafflestudio18-5/team7-server/wiki/API-Posting#read-postings-today) : 오늘의 글감과 글들 보기  
> [POST /postings](https://github.com/wafflestudio18-5/team7-server/wiki/API-Posting#write-a-posting) : 글 쓰기   
> [GET /postings/{posting_id}](https://github.com/wafflestudio18-5/team7-server/wiki/API-Posting#read-a-posting) : 글 보기  
> [PUT /postings/{posting_id}](https://github.com/wafflestudio18-5/team7-server/wiki/API-Posting#update-a-posting) : 글 수정  
> [DELETE /postings/{posting_id}](https://github.com/wafflestudio18-5/team7-server/wiki/API-Posting#delete-a-posting) : 글 삭제  

> ~[POST /admin/titles](https://github.com/wafflestudio18-5/team7-server/wiki/API-Posting#create-a-title) : 글감 생성~  
> ~[DELETE /admin/titles/{titles_id}](https://github.com/wafflestudio18-5/team7-server/wiki/API-Posting#delete-a-title) : 글감 삭제~  

---

## Read titles
글감 리스트 보여주기
- **URL**  

  /titles/

- **Method**  

  `GET`

- **URL Params**
filter 기능을 위해 필요. 

  `time`:["day", "week", "month"]. 전체(default)/오늘/이번 주/이번 달

  `order`:["oldest", "most_read"]. 최근의(default)/처음부터/많이 쓰인

  `official`:["false", "true"]. 모든 글감(default)/공식 글감 

  `query` - 이름으로 글감 검색할 때 사용.

  `cursor`, `pageSize`

- **Data Params**
  
  `None`

- **Success Response**:
  - Code: 200

    Content:
    ```
    {
      "titles": [
        {
          "id": String // Title id,
          "name": String // Title name,
          "count_public_postings": Integer,
          "count_all_postings": Integer,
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

## Create titles
글감 만들기
- **URL**  

  /titles/

- **Method**  

  `POST`

- URL Params
  `None`

- `Data Params**
  
  {
    "name": String
  }

- **Success Response**:
  - Code: 200

    Content:
    ```
    {  
      "id": Title id,
      "name": String,
      "postings": []
    }
    ``` 
- **Error Response**
- **Sample Call**:
- **Notes**: 
  Title을 처음 만들 때는 해당 글감의 postings가 없음

## Read postings
해당 글감과 글 리스트

- **URL**

  /titles/{title_id}/postings

- **Method**

  `GET`

- **URL Params**

  `title_id`

- **Data Params**

  `None`

- **Success Response**
  - code: 200 OK
  - Content:
    ```
    {
      "postings": [
        {
          "writer": { 
            "id": User id,
            "nickname": String // User nickname,
          }

          "id":  Posting id,
          "content": String // Posting content,
          "alignment": ["LEFT"/"CENTER"] // Posting alignment,
          "created_at": String // Posting created_at,
          "is_public": Boolean,
        },
        ...
      ], (글이 없으면 [])
      "has_next": Boolean,
      "cursor": String?
    }
    ```

- **Error Response** 

  Code: 400   
  Contents: 
  ```
  {
    "errorcode": 20002,
    "message": "Title does not exist"
  }
  ```

  or
  Code: 401   
  Contents: 
  ```
  {
    "errorcode": "10004",
    "message": "User is not authorized"
  }
  ```

- Sample Call:

- Notes: 

## Read postings today
오늘의 글감과 글 리스트

- **URL**

  /titles/today

- **Method**

  `GET`

- **URL Params**

  `query` - 이름으로 글감 검색할 때 사용.

  `cursor`, `pageSize`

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
          "writer": { 
            "id": User id,
            "nickname": String // User nickname,
          }
          "content": String // Posting content,
          "alignment": ["LEFT"/"CENTER"] // Posting alignment,
          "created_at": String // Posting created_at,
          "is_public": Boolean,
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

  Required: 
  `None` 

- Data Params

  `Content`: 
    ```
    {
      "title": String // Title name,
      "content": String // Posting content,
      "alignment": ["LEFT"/"CENTER"] // Posting alignment,
      "is_public": Boolean // Posting is_public
    }
    ```

- Success Response
  
  Code: 201 CREATED

  Contents:
  ``` 
    {
      "id": Posting id,
      "title": String // Title name,
      "writer": { 
        "id": User id,
        "nickname": User nickname,
      }, 
      "content": String // Posting content,
      "alignment": ["LEFT"/"CENTER"] // Posting alignment,
      "is_public": Boolean // Posting is_public,
      "created_at": Posting created_at,
    },
  ```

- **Error Response**
  Code: 400   
  Contents: 
  ```
  {
    "errorcode": 20002,
    "message": "The title does not exist"
  }
  ```
  
  or

  Code: 400   
  Contents: 
  ```
  {
    "errorcode": 20004,
    "message": "Content is empty"
  }
  ```

- Sample Call:
- Notes: 

## Read a posting
글 읽기. 

- **URL**

  /postings/{posting_id}  

- **Method**

  `GET`

- URL Params

  `None`

- Data Params

  `None`

- Success Response
  
  Code: 200 OK

  Contents: 
  ```
  {
    "id": Posting id,
    "title": Title name,
    "writer": { 
      "id": User id,
      "nickname": User nickname,
    }, 
    "content": Posting content,
    "alignment": ["LEFT"/"CENTER"] // Posting alignment,
    "is_public": Boolean // Posting is_public
    "created_at": Posting created_at,
  }
  ```

- Error Response
  Code: 401 UNAUTHORIZED
  Content: 
  ```
  {
    "errorcode": 10004,
    "message": "User has no access"
  }
  ```
  or
  Code: 400 BAD REQUEST
  Content: 
  ```
  {
    "errorcode": 20003,
    "message": "Posting does not exist"
  }
  ```


- Sample Call:
- Notes: 

## Update a posting
글 수정하기.

- **URL**

  /postings/{posting_id}  

- **Method**

  `PUT`

- URL Params
  
  `None`

- Data Params

  `Content`: 
    ```
    {
      "content": String // Posting content,
      "alignment": ["LEFT"/"CENTER"] // Posting alignment,
      "is_public": Boolean // Posting is_public
    }
    ```

- Success Response
  
  Code: 200 OK

  Contents: 
  ```
  {
    "id": Posting id,
    "title": Title name,
    "writer": { 
      "id": User id,
      "nickname": User nickname,
    }, 
    "content": String // Posting content,
    "alignment": ["LEFT"/"CENTER"] // Posting alignment,
    "is_public": Boolean // Posting is_public
    "created_at": Posting created_at,
  }
  ```

- Error Response

  Code: 401 UNAUTHORIZED

  Contents: 
  ```
  {
    "errorcode": 10004
    "message": "User is not authorized"

  }
  ```  

  or

  Code: 400   
  Contents: 
  ```
  {
    "errorcode": 20004,
    "message": "Content is empty"
  }
  ```
- Sample Call:
- Notes: 

## Delete a posting
글 삭제하기.

- **URL**

  /postings/{posting_id}  

- **Method**

  `DELETE`

- URL Params

  `None`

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
  `None`

- Data Params

  **Required**:  
  
    `name`: String(title name)


- Success Response
  
  Code: 201 CREATED

  Contents: `None`

- Error Response

  Code: 401 UNAUTHORIZED

  Content: 
  ```
  {
    "errorcode": 10004,
    "message": "User is not authorized"
  }
  ```

  or

  Code: 400   
  Contents: 
  ```
  {
    "errorcode": 20005,
    "message": "Title name is empty"
  }
  ```

  or

  Code: 400   
  Contents: 
  ```
  {
    "errorcode": 20006,
    "message": "Title name is duplicate"
  }
  ```
- Sample Call:
- Notes: 

## Delete a title
(관리자)글감 삭제

- **URL**

  /admin/titles/{titles_id}  

- **Method**

  `DELETE`

- URL Params
  
  `None`

- Data Params

  `None`

- Success Response
  
  Code: 200 OK

  Contents: `None`

- Error Response

  Code: 401 UNAUTHORIZED

  Content: 
  ```
  {
    "errorcode": 10004,
    "message": "User is not authorized"
  }
  ```

- Sample Call:
- Notes: 