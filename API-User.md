## User
> [POST /user](https://github.com/wafflestudio18-5/team7-server/wiki/API-User#%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85) 회원가입   
> [PUT /user/login](https://github.com/wafflestudio18-5/team7-server/wiki/API-User#%EB%A1%9C%EA%B7%B8%EC%9D%B8) 로그인   
> [POST /user/logout](https://github.com/wafflestudio18-5/team7-server/wiki/API-User#%EB%A1%9C%EA%B7%B8%EC%95%84%EC%9B%83) 로그아웃   
> [GET /user](https://github.com/wafflestudio18-5/team7-server/wiki/API-User#%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%A0%95%EB%B3%B4) 사용자 정보   
> [PUT /user](https://github.com/wafflestudio18-5/team7-server/wiki/API-User#사용자-정보-업데이트) 사용자 정보 업데이트   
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
## 사용자 정보   
   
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
        "nickname": Nickname,
        "phone_number": Phone number,
        "introduction": 한 줄 소개,
        "last_login": User last_login,
        "date_joined": User date_joined,
      }
      ```
- **Error Response**
- **Sample Call**:
- **Notes**: 

***
## 사용자 정보 업데이트   
   
- **URL**  

  /user

- **Method**  

  `PUT`

- **URL Params**

  None

- **Data Params**
  
  **Required**:
  `nickname=[string]` `introduction=[string]`

  None

- **Success Response**
    - **Code:** 200   
      **Content**
      ```
      {
        "id": user id
        "username": User name,
        "nickname": Nickname,
        "phone_number": Phone number,
        "introduction": 한 줄 소개,
        "last_login": User last_login,
        "date_joined": User date_joined,
      }
      ```
- **Error Response**
- **Sample Call**:
- **Notes**: 