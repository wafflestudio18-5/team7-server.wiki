## User
> [POST /user](https://github.com/wafflestudio18-5/team7-server/wiki/API-User#회원가입) 회원가입   
> [PUT /user/login](https://github.com/wafflestudio18-5/team7-server/wiki/API-User#로그인) 로그인   
> [POST /user/logout](https://github.com/wafflestudio18-5/team7-server/wiki/API-User#로그아웃) 로그아웃   
> [GET /user](https://github.com/wafflestudio18-5/team7-server/wiki/API-User#유저-정보) 유저 정보   
> [PUT /user](https://github.com/wafflestudio18-5/team7-server/wiki/API-User#유저-정보-업데이트) 유저 정보 업데이트   
***
## 회원가입
- **URL**  

  /user

- **Method**  

  `POST`

- **URL Params**

  None

- **Data Params**
  
  **Required**:

  `facebookid=[string]` `accessToken=[string]` `nickname=[string]`

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      {
        "auth_token": "TOKEN"
      }
      ```
- **Error Response**
- **Sample Call**:
- **Notes**: 

***
## 로그인
- **URL**  

  /user/login

- **Method**  

  `PUT`

- **URL Params**

  None

- **Data Params**
  
  **Required**:

  `facebookid=[string]` `accessToken=[string]`

- **Success Response**
    - **Code:** 201   
      **Content**
      ```
      {
        "auth_token": "TOKEN"
      }
      ```
- **Error Response**
- **Sample Call**:
- **Notes**: 

***
## 로그아웃   
token을 invalidate합니다.   
- **URL**  

  /user/logout

- **Method**  

  `POST`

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
        
      }
      ```
- **Error Response**
- **Sample Call**:
- **Notes**: 

***
## 유저 정보   
   
- **URL**  

  /user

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
        "phone_number": Phone number,
        "nickname": Nickname,
        "description": User description,
        "last_login": User last_login,
        "date_joined": User date_joined,
      }
      ```
- **Error Response**
- **Sample Call**:
- **Notes**: 

***
## 유저 정보 업데이트   
   
- **URL**  

  /user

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
        "phone_number": Phone number,
        "nickname": Nickname,
        "description": User description,
        "last_login": User last_login,
        "date_joined": User date_joined,
      }
      ```
- **Error Response**
- **Sample Call**:
- **Notes**: 