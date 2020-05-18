

## This document holds the information about the API's provided by the ```mlbd-auth-service-spring```


<details>
<summary> Registration</summary>

* Registration
</details>

<details>
<summary>Login</summary>

* Login
* Refresh Token
* Request Token
* SNS Login
* SNS code Login
</details>

<details>
<summary>Reset Password</summary>

* Reset Password
* Check Token
* Reset Password change Password

</details>

<details>
<summary>Email Verification</summary>

* Email Verification
* Check Token
</details>

<details>
<summary>User </summary>

* User Get By Id
* Me
* User Search
* User Update
* User Delete
* User Toggle Delete Status
</details>

**Registration**   
_URL_   `POST /v1/Registration`

|Header                  | Value              | Description|
|------------------------|--------------------|------------|
|Content-Type |  application/json||


_Request Body: raw_

`{`   
	`"email": "test@sekai-lab-bd.com",`   
	`"phone":"",`   
	`"password": "test1234",`   
	`"redirect_url":"http://localhost:8080/v1/check-token",`   
	`"role_type":"CUSTOMER",`   
	`"user_meta": {`   
		`"first_name": "eA",`   
		`"last_name": "jdhfjdf",`   
		`"dob": "2020-03-11"`   
		`}`   
`}`   

Response 

`{`   
    `"id": 16`      
`}`   


***

**Login**   
_URL_ `POST /v1/oauth/token`

|Header                  | Value              | Description|
|------------------------|--------------------|------------|
|Content-Type |  application/json||
|Authorization| Basic d2ViYXBwOnBhc3N3b3Jk||

_Request body: x-www-form-urlencoded_   
|key| Value              | Description|
|------------------------|--------------------|------------|
|grant_type | password||
|username| test@sekai-lab-bd.com||
|password| your_password||

_Response _   

`_{_   `
    `_"access_token":  `
 
 `"eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX25hbWUiOiJhc2lmLnJuYSsxQGdtYWlsLmNvbSIsInNjb3BlIjpbInJlYWQiLCJ3cml0ZSJdLCJpZCI6MywiZXhwIjoxNTg5Nzg2MDIxLCJhdXRob3JpdGllcyI6WyJBRE1JTiJdLCJqdGkiOiJlYWFmZjdhYi0yOThiLTQ4NTEtOTdmNS0yM2U1NjY1NDY3ZmMiLCJjbGllbnRfaWQiOiJ3ZWJhcHAifQ.T4UBC_EwbAinLJ7M0k6JQXHp3oKhh0x52AD2nyRPNCUULGv-YeOBzyWn54TTip7lnEaiJJCUUk1RbzArkKdlf4xgYgyE2NyQTGJYxzg9urtV-JbFZpbffEB0xILCWR31Xj-KwHivu81uOPKcM8z9gpLOs6cQ7HkMOd8eFzBAdRcYeNGZyGF4Tbs4RVXRdnPZrpL8Abdhh_C8B8jAkdTbqu1SxWqiLfJ_1vkZkL9G7QI6wuCUMUwO99FLY82zRxUl6n9s7ND2PvscyXkWQVD5L8E5kfUUCoc8u04V4HXe-D1EepRpL72QGy8LcD1irt5ZmpM9bCneQ9z5udCK3wDKAA",_   `
    `_"token_type": "bearer",_   `
    `_"refresh_token":  "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX25hbWUiOiJhc2lmLnJuYSsxQGdtYWlsLmNvbSIsInNjb3BlIjpbInJlYWQiLCJ3cml0ZSJdLCJhdGkiOiJlYWFmZjdhYi0yOThiLTQ4NTEtOTdmNS0yM2U1NjY1NDY3ZmMiLCJpZCI6MywiZXhwIjoxNTkxNTEwNDIxLCJhdXRob3JpdGllcyI6WyJBRE1JTiJdLCJqdGkiOiIxZWJlMjVlOS1iMmUxLTRlYTYtOWI1Yi1lYTU0NzBhMWRjYmQiLCJjbGllbnRfaWQiOiJ3ZWJhcHAifQ.P7F4SSaNsXNda8NH-4hCkYFYhRph5kYyNOCvzxTd_YE_TWlu5J7ZXNaS1gwqvLCnuUyEjfdqDyM38SpuYz9MmCj2sritsww7gSM87EUDUV45fGxkGu30lEhpjjo-Uxgs07s1dF9OHtGkyat8MFr9S9mVx_2O7SFAwKAp19SR62CABCqyOw2eRnUFtggLbZiO7MCtvB_uDHRRBeJ4IOAXndWrbDhnhOvWc74jMDppfAvabVyeAW9gBirXhfCautZINIVA1vJn-u3nX9OH1f87v1XCHooL1JifAVqFF2oBij2JZhzI0CKJyVdNQcdIbmmY7ukJirkbRHwvV0hJtOfQtg",_   `
    `_"expires_in": 3599,_   `
    `_"scope": "read write",_   `
    `_"id": 3,_   `
    `_"authorities": [_   `
        `_"ADMIN"_   `
    `_],_    `
    `_"user_name": "test@sekai-lab-bd.com",_   `
    `_"jti": "eaaff7ab-298b-4851-97f5-23e5665467fc"_   `
`_}_`