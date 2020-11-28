## User
> [POST /users](https://github.com/wafflestudio18-5/team7-server/wiki/API-User#회원가입) 회원가입   
> [PUT /users/login](https://github.com/wafflestudio18-5/team7-server/wiki/API-User#로그인) 로그인   
> [POST /users/logout](https://github.com/wafflestudio18-5/team7-server/wiki/API-User#로그아웃) 로그아웃   
> [GET /users/me](https://github.com/wafflestudio18-5/team7-server/wiki/API-User#유저-정보) 유저 정보(본인만 가능)   
> [GET /users/{user_id}] 유저 정보(다른 사람)   
> [PUT /users/me](https://github.com/wafflestudio18-5/team7-server/wiki/API-User#유저-정보-업데이트) 유저 정보 업데이트(본인만 가능)   
> [GET /users/{user_id}/postings](https://github.com/wafflestudio18-5/team7-server/wiki/API-User#유저-포스팅) 유저 포스팅   
***
## 회원가입
- **URL**  

  /users

- **Method**  

  `POST`

- **URL Params**

  None

- **Data Params**
  
  **Required**:

  `facebookid=[string]` `accessToken=[string]` `nickname=[string]`

- **Success Response**
    - **Code:** 201   
      **Content**
      ```
      {
        "user": {
          "id": user id,
          "nickname": Nickname,
          "description": User description,
          "first_posted_at": First Posting Time,
        }
        "access_token": String
      }
      ```
- **Error Response**
- **Sample Call**:
- **Notes**: 

***
## 로그인
- **URL**  

  /users/login

- **Method**  

  `PUT`

- **URL Params**

  None

- **Data Params**
  
  **Required**:

  `facebookid=[string]` `accessToken=[string]`

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      {
        "user": {
          "id": user id,
          "nickname": Nickname,
          "description": User description,
          "first_posted_at": First Posting Time,
        }
        "access_token": String
      }
      ```
- **Error Response**
- **Sample Call**:
- **Notes**: 

***
## 유저 정보   
   
- **URL**  

  /users/me

- **Method**  

  `GET`

- **URL Params**

  None

- **Data Params**
  
  **Required**:

  None

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      {
        "id": user id
        "username": User name,
        "nickname": Nickname,
        "description": User description,
        "first_posting": First Posting Time,
      }
      ```
- **Error Response**
- **Sample Call**:
- **Notes**: 

***
## 유저 정보 업데이트   
   
- **URL**  

  /users/me

- **Method**  

  `PUT`

- **URL Params**

  None

- **Data Params**
  
  **Required**:
  `nickname=[string]` `description=[string]`

  None

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      {
        "id": user id
        "username": User name,
        "nickname": Nickname,
        "description": User description,
        "first_posting": First Posting Time,
      }
      ```
- **Error Response**
- **Sample Call**:
- **Notes**: 

***
## 유저 포스팅   
유저의 nickname, description, 공개된 포스팅들을 반환합니다.   
   
- **URL**  

  /postings/{user_id}

- **Method**  

  `GET`

- **URL Params**

  `page` : page number

- **Data Params**
  
  **Required**:

  None

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      {
        "nickname": Nickname,
        "description": User description,
        "first_posting": First Posting Time,
        "count": Number of postings,
        "postings": [
          {
            "id": Posting id,
            "titlename": Title name,
            "username": User name,
            "user_id" : User id,
            "posting": Posting content,
            "created_at": Posting created_at,
          },
          ...postings
        ]
        "next": Next Page number (Null if there is no next page)
        "previous": Previous Page number (Null if there is no previous page)
      }
      ```
- **Error Response**
- **Sample Call**:
- **Notes**: 
