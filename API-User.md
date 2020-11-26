## User
> [POST /user](https://github.com/wafflestudio18-5/team7-server/wiki/API-User/_edit#%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85) 회원가입   
> POST /user/login 로그인   
> POST /user/logout 로그아웃   
> DELETE /user/sign_out 계정 탈퇴   
> GET /user 사용자 정보   
> PUT /user 유저 프로필 업데이트   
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

  `facebookid=[string]` `accessToken=[string]`

  **Required**:

  `nickname=[string]`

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
## 회원가입
- **URL**  

  /user

- **Method**  

  `POST`

- **URL Params**

  None

- **Data Params**
  
  **Required**:

  `facebookid=[string]` `accessToken=[string]`

  **Required**:

  `nickname=[string]`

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
