## User
> [POST /users](https://github.com/wafflestudio18-5/team7-server/wiki/API-User#회원가입) 회원가입   
> [PUT /users/login](https://github.com/wafflestudio18-5/team7-server/wiki/API-User#로그인) 로그인   
> [GET /users/me](https://github.com/wafflestudio18-5/team7-server/wiki/API-User#유저-정보) 유저 정보(본인만 가능)   
> [GET /users/{user_id}](https://github.com/wafflestudio18-5/team7-server/wiki/API-User#유저-정보-ID) 유저 정보(모드 사람)   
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

  `facebookid=[string]` `access_token=[string]` `nickname=[string]`

- **Success Response**
    - **Code:** 201   
      **Content**
      ```
      {
        "user": {
          "id": user id,
          "nickname": Nickname,
          "description": User description(String 빈 문자열(default) 가능),
          "first_posted_at": First Posting Time,
        }
        "access_token": String
      }
      ```
- **Error Response**   
    - 페이스북 토큰이 유효하지 않은 경우   
      **Code:** 400   
      **Content**
      ```
      {   
        "errorcode": 10001,   
        "message": "Invalid facebook token"   
      }
      ```
    - 닉네임이 중복된 경우   
      **Code:** 400   
      **Content**
      ```
      {   
        "errorcode" : 10002,   
        "message": "Nickname duplicate"   
      }
      ```
    - 이미 가입된 User인 경우   
      **Code:** 400   
      **Content**
      ```
      {   
        "errorcode" : 10005,   
        "message": "User already signed up"   
      }
      ```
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

  `facebookid=[string]` `access_token=[string]`

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      {
        "user": {
          "id": user id,
          "nickname": Nickname,
          "description": User description(String 빈 문자열(default) 가능),
          "first_posted_at": First Posting Time,
        }
        "access_token": String
      }
      ```
- **Error Response** 
    - 페이스북 토큰이 유효하지 않은 경우   
      **Code:** 400   
      **Content**
      ```
      {   
        "errorcode": 10001,   
        "message": "Invalid token"   
      }
      ```
    - 회원가입 하지 않은 User가 login 요청하는 경우   
      **Code:** 400   
      **Content**
      ```
      {   
        "errorcode": 10006,   
        "message": "Not signed up"   
      }
      ```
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
        "id": user id,
        "nickname": Nickname,
        "description": User description,
        "first_posted_at": First Posting Time,
        "count_public_postings": Integer,
        "count_all_postings": Integer,
      }
      ```
- **Error Response**
    - User가 권한이 없음   
      **Code:** 401   
      **Contents**: 
      ```
      {
        "errorcode": 10004,
        "message": "User is not authorized"
      }
      ```
- **Sample Call**:
- **Notes**: 

***
## 유저 정보 ID   
   
- **URL**  

  /users/{user_id}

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
        "id": user id,
        "nickname": Nickname,
        "description": User description,
        "first_posted_at": First Posting Time,
        "count_public_postings": Integer,
        "Subscribing": Boolean // 구독중이면 True
      }
      ```
- **Error Response**
    - 해당 id의 user가 존재하지 않는 경우   
      **Code:** 400   
      **Content**
      ```
      {   
        "errorcode": 10003,
        "message": "User does not exist"   
      }   
      ```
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
        "nickname": Nickname,
        "description": User description,
        "first_posted_at": First Posting Time,
      }
      ```
- **Error Response**
    - 닉네임이 중복된 경우   
      **Code:** 400   
      **Content**
      ```
      {   
        "errorcode": 10002,   
        "message": "Nickname duplicate"   
      }
      ```
    - User가 권한이 없음   
      **Code:** 401   
      **Contents**: 
      ```
      {
        "errorcode": 10004,
        "message": "User is not authorized"
      }
      ```
- **Sample Call**:
- **Notes**: 

***
## 유저 포스팅   
유저의 nickname, description, 공개된 포스팅들을 반환합니다.   
   
- **URL**  
  /users/{user_id}/postings

- **Method**  

  `GET`

- **URL Params**

  `cursor` `page_size`

- **Data Params**
  
  **Required**:

  None

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      {
        "postings": [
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
          ...postings
        ] (없으면 빈 list)
        "has_next": Boolean,
        "cursor": String?
      }
      ```
- **Error Response**
    - 해당 id의 user가 존재하지 않는 경우   
      **Code:** 400   
      **Content**
      ```
      {   
        "errorcode": 10003,
        "message": "User does not exist"  
      }   
      ```
- **Sample Call**:
- **Notes**: 
