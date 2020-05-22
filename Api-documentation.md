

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

#### **Registration**   
_URL_   `POST /v1/Registration`

|Header                  | Value              | Description|
|------------------------|--------------------|------------|
|Content-Type |  application/json||


_Request Body: raw_

| Parameter    | Example                                                                               | Required                                                    | Description                                                         |
|--------------|---------------------------------------------------------------------------------------|-------------------------------------------------------------|---------------------------------------------------------------------|
| email        |                                                                                       | true when mentioned in `registration.mandatory.parameters ` | Regex pattern `^[+-.\\w]+@[-a-z0-9]+(\\.[-a-z0-9]+)*\\.[a-z]{2,6}$` |
| phone        |                                                                                       | true when mentioned in `registration.mandatory.parameters`  |                                                                     |
| username     |                                                                                       | true when mentioned in `registration.mandatory.parameters`  |                                                                     |
| password     | test1234                                                                              | true                                                        | Regex pattern `^(?=.*?[a-zA-Z])(?=.*?\\d)[!-~]{8,100}$`             |
| role_type    |                                                                                       | true                                                        |                                                                     |
| user_meta    | "user_meta": { 		 "first_name": "mahfuj", 		 "last_name": "asif", 		 "dob": "2020-03-11" 		 } | false                                                       | User meta data.                                                     |
| redirect_url |                                                                                       | false                                                       | Redirect uri to send verification email                             |

_Response_   

```
{   
    "id": 16    
} 
```


***

#### **Login**   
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

_Response_   
 

```
{
    "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX25hbWUiOiJhc2lmLnJuYSsxQGdtYWlsLmNvbSIsInNjb3BlIjpbInJlYWQiLCJ3cml0ZSJdLCJpZCI6MywiZXhwIjoxNTg5Nzg2MDIxLCJhdXRob3JpdGllcyI6WyJBRE1JTiJdLCJqdGkiOiJlYWFmZjdhYi0yOThiLTQ4NTEtOTdmNS0yM2U1NjY1NDY3ZmMiLCJjbGllbnRfaWQiOiJ3ZWJhcHAifQ.T4UBC_EwbAinLJ7M0k6JQXHp3oKhh0x52AD2nyRPNCUULGv-YeOBzyWn54TTip7lnEaiJJCUUk1RbzArkKdlf4xgYgyE2NyQTGJYxzg9urtV-JbFZpbffEB0xILCWR31Xj-KwHivu81uOPKcM8z9gpLOs6cQ7HkMOd8eFzBAdRcYeNGZyGF4Tbs4RVXRdnPZrpL8Abdhh_C8B8jAkdTbqu1SxWqiLfJ_1vkZkL9G7QI6wuCUMUwO99FLY82zRxUl6n9s7ND2PvscyXkWQVD5L8E5kfUUCoc8u04V4HXe-D1EepRpL72QGy8LcD1irt5ZmpM9bCneQ9z5udCK3wDKAA",
    "token_type": "bearer",
    "refresh_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX25hbWUiOiJhc2lmLnJuYSsxQGdtYWlsLmNvbSIsInNjb3BlIjpbInJlYWQiLCJ3cml0ZSJdLCJhdGkiOiJlYWFmZjdhYi0yOThiLTQ4NTEtOTdmNS0yM2U1NjY1NDY3ZmMiLCJpZCI6MywiZXhwIjoxNTkxNTEwNDIxLCJhdXRob3JpdGllcyI6WyJBRE1JTiJdLCJqdGkiOiIxZWJlMjVlOS1iMmUxLTRlYTYtOWI1Yi1lYTU0NzBhMWRjYmQiLCJjbGllbnRfaWQiOiJ3ZWJhcHAifQ.P7F4SSaNsXNda8NH-4hCkYFYhRph5kYyNOCvzxTd_YE_TWlu5J7ZXNaS1gwqvLCnuUyEjfdqDyM38SpuYz9MmCj2sritsww7gSM87EUDUV45fGxkGu30lEhpjjo-Uxgs07s1dF9OHtGkyat8MFr9S9mVx_2O7SFAwKAp19SR62CABCqyOw2eRnUFtggLbZiO7MCtvB_uDHRRBeJ4IOAXndWrbDhnhOvWc74jMDppfAvabVyeAW9gBirXhfCautZINIVA1vJn-u3nX9OH1f87v1XCHooL1JifAVqFF2oBij2JZhzI0CKJyVdNQcdIbmmY7ukJirkbRHwvV0hJtOfQtg",
    "expires_in": 3599,
    "scope": "read write",
    "id": 3,
    "authorities": [
        "ADMIN"
    ],
    "user_name": "asif.rna+1@gmail.com",
    "jti": "eaaff7ab-298b-4851-97f5-23e5665467fc"
}
```

***

#### **Refresh Token**

_URL_ `POST /v1/oauth/token`   


|Header                  | Value              | Description|
|------------------------|--------------------|------------|
|Content-Type |  application/json||
|Authorization| Basic d2ViYXBwOnBhc3N3b3Jk||

_Request body: x-www-form-urlencoded_   
|key| Value              | Description|
|------------------------|--------------------|------------|
|grant_type | refresh_token||
|refresh_token| refresh_token_value||

_Response_   
 
```
{
    "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX25hbWUiOm51bGwsInNjb3BlIjpbInJlYWQiLCJ3cml0ZSJdLCJpZCI6MywiZXhwIjoxNTg5NzkzMjMzLCJhdXRob3JpdGllcyI6WyJBRE1JTiJdLCJqdGkiOiI3NGFkYjI1Yi0zZWNlLTQzM2YtODM3OC1hMDUzMTFjOGJkNzUiLCJjbGllbnRfaWQiOiJ3ZWJhcHAifQ.Vw7kB3OFa5qp5ViRYWNK0MsWVA7JFcRDy4JEdW0-G6x74fVoiT36SzJ97Mqf6zd7-whcJH7r3Rk-1kdKy_6V1iDv3vBwHDwC6UYXhHdI4thRXW4zrk36kFq_7Maj8Gz4CKtSK68eqpsCpPhOU1WIc10BfCqM1opjziyUMiIBXlF573RpJehGCtmJIiCTxmoo5Ce5POD-XGeqR--lBw7vh9HiihzOWtNhu6KNTErl_cFWI4BJVxMpDjmFbRMlc1Wi-jaK2UUfcG6DaE_GL_Va-j-BcyLf0abKZR1ET-QKEeyf3sAHP7k-6QUQQhEmnJBhS5N14IyWVXCDEQc5kdQsog",
    "token_type": "bearer",
    "refresh_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX25hbWUiOm51bGwsInNjb3BlIjpbInJlYWQiLCJ3cml0ZSJdLCJhdGkiOiI3NGFkYjI1Yi0zZWNlLTQzM2YtODM3OC1hMDUzMTFjOGJkNzUiLCJpZCI6MywiZXhwIjoxNTkxNTE3NjAwLCJhdXRob3JpdGllcyI6WyJBRE1JTiJdLCJqdGkiOiIxNWE3ZmIyZS00NWY5LTQxOTAtYmVlZi1kZGRmN2ZmYzQ2ZmQiLCJjbGllbnRfaWQiOiJ3ZWJhcHAifQ.k5r62N-JpRa34QQj_H3LL0NIxDvugPuyno_TGBN8jxWTVdsl7KioG2Yw8pf7kvYetfn7K9uKii9GtBmK1hOhvc70CVspAhpdF2pIuKwzGfKQKTB4uKR2nfAt-xhzlT_EDyZBg5-e9sey7qY7seE_bXrtLnwTteKsPBYRyybjATU-EPag0Nfqw-Twqgswm-YSTKaMjB3aCZjD8cYWxDOPmiJRtzTcNQFcHlCeOefg4kErC4FaZQQZGWpEmRPnK9iCAvc9IQmxAalBl9ut4D3wPtBU5iRL081C-F0WdwB5_pSteRoSex4rQiyHiSkRi75q99uGXMGVl5FhMfze7GnUew",
    "expires_in": 3599,
    "scope": "read write",
    "id": 3,
    "authorities": [
        "ADMIN"
    ],
    "user_name": null,
    "jti": "74adb25b-3ece-433f-8378-a05311c8bd75"
}
```

***

#### **Request Token**

_URL_ `POST v1/login/request-token`


|Header                  | Value              | Description|
|------------------------|--------------------|------------|
|Content-Type |  application/json||

_Request Body: raw_

| Parameter     | Example | Required | Description        |
|---------------|---------|----------|--------------------|
| provider      |         | true     | Options: `TWITTER` |
| redirect_url  |         | true     | Oauth1 redirect url| 

_Response_   
 
```
{
    "request_token": "jOqKrAAAAAAA6VyEAAABcibdEXE",
    "token_secret": "mYB9xHSxUPGdf4l3rKfSVHedFqO23UuH",
    "authorization_url": "https://api.twitter.com/oauth/authorize?oauth_token=jOqKrAAAAAAA6VyEAAABcibdEXE"
}
```


***

#### **SNS Login**

_URL_ `POST /v1/login/sns`


|Header                  | Value              | Description|
|------------------------|--------------------|------------|
|Content-Type |  application/json||



_Request Body: raw_

**Parameter**|**Example**|**Required**|**Description**
:-----:|:-----:|:-----:|:-----:
oauth\_client\_id| |TRUE|Oauth application id
oauth\_client\_secret| |TRUE|Oauth application secret
provider|GOOGLE |TRUE|Options: `GOOGLE`, `FACEBOOK`, `TWITTER`, `INSTAGRAM`, `YAHOO_JAPAN`
access\_token| |TRUE|Oauth 1/Oauth 2 token
token\_secret| |FALSE|Oauth 1 token secret

_Response_   
 
```
{
    "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX25hbWUiOm51bGwsInNjb3BlIjpbInJlYWQiLCJ3cml0ZSJdLCJpZCI6MywiZXhwIjoxNTg5NzkzMjMzLCJhdXRob3JpdGllcyI6WyJBRE1JTiJdLCJqdGkiOiI3NGFkYjI1Yi0zZWNlLTQzM2YtODM3OC1hMDUzMTFjOGJkNzUiLCJjbGllbnRfaWQiOiJ3ZWJhcHAifQ.Vw7kB3OFa5qp5ViRYWNK0MsWVA7JFcRDy4JEdW0-G6x74fVoiT36SzJ97Mqf6zd7-whcJH7r3Rk-1kdKy_6V1iDv3vBwHDwC6UYXhHdI4thRXW4zrk36kFq_7Maj8Gz4CKtSK68eqpsCpPhOU1WIc10BfCqM1opjziyUMiIBXlF573RpJehGCtmJIiCTxmoo5Ce5POD-XGeqR--lBw7vh9HiihzOWtNhu6KNTErl_cFWI4BJVxMpDjmFbRMlc1Wi-jaK2UUfcG6DaE_GL_Va-j-BcyLf0abKZR1ET-QKEeyf3sAHP7k-6QUQQhEmnJBhS5N14IyWVXCDEQc5kdQsog",
    "token_type": "bearer",
    "refresh_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX25hbWUiOm51bGwsInNjb3BlIjpbInJlYWQiLCJ3cml0ZSJdLCJhdGkiOiI3NGFkYjI1Yi0zZWNlLTQzM2YtODM3OC1hMDUzMTFjOGJkNzUiLCJpZCI6MywiZXhwIjoxNTkxNTE3NjAwLCJhdXRob3JpdGllcyI6WyJBRE1JTiJdLCJqdGkiOiIxNWE3ZmIyZS00NWY5LTQxOTAtYmVlZi1kZGRmN2ZmYzQ2ZmQiLCJjbGllbnRfaWQiOiJ3ZWJhcHAifQ.k5r62N-JpRa34QQj_H3LL0NIxDvugPuyno_TGBN8jxWTVdsl7KioG2Yw8pf7kvYetfn7K9uKii9GtBmK1hOhvc70CVspAhpdF2pIuKwzGfKQKTB4uKR2nfAt-xhzlT_EDyZBg5-e9sey7qY7seE_bXrtLnwTteKsPBYRyybjATU-EPag0Nfqw-Twqgswm-YSTKaMjB3aCZjD8cYWxDOPmiJRtzTcNQFcHlCeOefg4kErC4FaZQQZGWpEmRPnK9iCAvc9IQmxAalBl9ut4D3wPtBU5iRL081C-F0WdwB5_pSteRoSex4rQiyHiSkRi75q99uGXMGVl5FhMfze7GnUew",
    "expires_in": 3599,
    "scope": "read write",
    "id": 3,
    "authorities": [
        "ADMIN"
    ],
    "user_name": null,
    "jti": "74adb25b-3ece-433f-8378-a05311c8bd75"
}
```

***

#### **SNS Code Login**

_URL_ `POST /v1/login/sns/code`


|Header                  | Value              | Description|
|------------------------|--------------------|------------|
|Content-Type |  application/json||



_Request Body: raw_

**Parameter**|**Example**|**Required**|**Description**
:-----:|:-----:|:-----:|:-----:
oauth\_client\_id| |TRUE|Oauth application id
oauth\_client\_secret| |TRUE|Oauth application secret
provider|GOOGLE|TRUE|Options: `GOOGLE`, `FACEBOOK`, `TWITTER`, `INSTAGRAM`, `YAHOO_JAPAN`
code| |FALSE|Oauth 2 auth code
redirect\_uri| |FALSE|Oauth 2 app redirect uri
request\_token| |FALSE|Oauth 1 request token
token\_secret| |FALSE|Oauth 1 token secret
verifier| |FALSE|Oauth 1 verifier

_Response_   
 
```
{
    "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX25hbWUiOm51bGwsInNjb3BlIjpbInJlYWQiLCJ3cml0ZSJdLCJpZCI6MywiZXhwIjoxNTg5NzkzMjMzLCJhdXRob3JpdGllcyI6WyJBRE1JTiJdLCJqdGkiOiI3NGFkYjI1Yi0zZWNlLTQzM2YtODM3OC1hMDUzMTFjOGJkNzUiLCJjbGllbnRfaWQiOiJ3ZWJhcHAifQ.Vw7kB3OFa5qp5ViRYWNK0MsWVA7JFcRDy4JEdW0-G6x74fVoiT36SzJ97Mqf6zd7-whcJH7r3Rk-1kdKy_6V1iDv3vBwHDwC6UYXhHdI4thRXW4zrk36kFq_7Maj8Gz4CKtSK68eqpsCpPhOU1WIc10BfCqM1opjziyUMiIBXlF573RpJehGCtmJIiCTxmoo5Ce5POD-XGeqR--lBw7vh9HiihzOWtNhu6KNTErl_cFWI4BJVxMpDjmFbRMlc1Wi-jaK2UUfcG6DaE_GL_Va-j-BcyLf0abKZR1ET-QKEeyf3sAHP7k-6QUQQhEmnJBhS5N14IyWVXCDEQc5kdQsog",
    "token_type": "bearer",
    "refresh_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX25hbWUiOm51bGwsInNjb3BlIjpbInJlYWQiLCJ3cml0ZSJdLCJhdGkiOiI3NGFkYjI1Yi0zZWNlLTQzM2YtODM3OC1hMDUzMTFjOGJkNzUiLCJpZCI6MywiZXhwIjoxNTkxNTE3NjAwLCJhdXRob3JpdGllcyI6WyJBRE1JTiJdLCJqdGkiOiIxNWE3ZmIyZS00NWY5LTQxOTAtYmVlZi1kZGRmN2ZmYzQ2ZmQiLCJjbGllbnRfaWQiOiJ3ZWJhcHAifQ.k5r62N-JpRa34QQj_H3LL0NIxDvugPuyno_TGBN8jxWTVdsl7KioG2Yw8pf7kvYetfn7K9uKii9GtBmK1hOhvc70CVspAhpdF2pIuKwzGfKQKTB4uKR2nfAt-xhzlT_EDyZBg5-e9sey7qY7seE_bXrtLnwTteKsPBYRyybjATU-EPag0Nfqw-Twqgswm-YSTKaMjB3aCZjD8cYWxDOPmiJRtzTcNQFcHlCeOefg4kErC4FaZQQZGWpEmRPnK9iCAvc9IQmxAalBl9ut4D3wPtBU5iRL081C-F0WdwB5_pSteRoSex4rQiyHiSkRi75q99uGXMGVl5FhMfze7GnUew",
    "expires_in": 3599,
    "scope": "read write",
    "id": 3,
    "authorities": [
        "ADMIN"
    ],
    "user_name": null,
    "jti": "74adb25b-3ece-433f-8378-a05311c8bd75"
}
```

***

#### **Reset Password**

_URL_ `POST /v1/reset-password`


|Header                  | Value              | Description|
|------------------------|--------------------|------------|
|Content-Type |  application/json||



_Request Body: raw_

**Parameter**|**Example**|**Required**|**Description**
:-----:|:-----:|:-----:|:-----:
email|test@sekai-lab-bd.com|TRUE|Recovery email address
redirect\_url|http://localhost:8080/v1/check-token|TRUE|Redirect user to reset password page   

_Response_   
 
```
HTTP STATUS 201 Created
```

***

#### **Check Token**

_URL_ `GET /v1/check-token`


_Request param_

```
token : token_value
``` 

_Response_   
 
```
{
    "id": 15,
    "username": "mahfujrasif",
    "email": "mahfujasif+3@gmail.com",
    "phone": null,
    "enabled": true,
    "email_verified": true,
    "profile_complete": true,
    "role_type": [
        "CUSTOMER"
    ]
}
```

***

#### **Reset Password change Password**

_URL_ `PUT /v1/reset-password`

|Header                  | Value              | Description|
|------------------------|--------------------|------------|
|Content-Type |  application/json||

_Request param_

```
token : token_value
``` 

_Request Body: raw_

**Parameter**|**Example**|**Required**|**Description**
:-----:|:-----:|:-----:|:-----:
password|test1234|TRUE|Regex pattern ^(?=.*?[a-zA-Z])(?=.*?\\d)[!-~]{8,100}$

_Response_   
 
```
HTTP STATUS 200 Ok 
```

***

#### **Email Verification**

_URL_ `POST /v1/email-verification`


|Header                  | Value              | Description|
|------------------------|--------------------|------------|
|Content-Type |  application/json||



_Request Body: raw_

**Parameter**|**Example**|**Required**|**Description**
:-----:|:-----:|:-----:|:-----:
email|test@sekai-lab-bd.com|TRUE|The email to verify
redirect\_url|http://localhost:8080/v1/check-token|TRUE|Redirect user to verification page

_Response_   
 
```
HTTP STATUS 201 Created
```

***

#### **User Get By Id**

_URL_ `GET /v1/accounts/{{id}}`


_Response_   
 
```
{
    "id": 2,
    "username": null,
    "email": "admin@sekai-lab-bd.com",
    "phone": "0123",
    "enabled": true,
    "email_verified": true,
    "profile_complete": true,
    "role_type": [
        "ADMIN"
    ],
    "account_expired": false,
    "credentials_expired": false,
    "account_locked": false,
    "user_meta": {
        "first_name": "a",
        "last_name": "dfdf",
        "dob": 1583863200000,
        "created_at": 1588246010000,
        "created_by": 0,
        "updated_at": 1588246010000,
        "updated_by": 0
    }
}
```

***
#### **Me**   

_URL_ `GET /v1/accounts/me`


|Header                  | Value              | Description|
|------------------------|--------------------|------------|
|Authorization |  bearer access_token_value||
 

_Response_   
 
```
{
    "id": 2,
    "username": null,
    "email": "admin@sekai-lab-bd.com",
    "phone": "0123",
    "enabled": true,
    "email_verified": true,
    "profile_complete": true,
    "role_type": [
        "ADMIN"
    ],
    "account_expired": false,
    "credentials_expired": false,
    "account_locked": false,
    "user_meta": {
        "first_name": "a",
        "last_name": "dfdf",
        "dob": 1583863200000,
        "created_at": 1588246010000,
        "created_by": 0,
        "updated_at": 1588246010000,
        "updated_by": 0
    }
}
```

***

#### **User Search**   

_URL_ `POST /v1/accounts`


|Header                  | Value              | Description|
|------------------------|--------------------|------------|
|Content-Type |  application/json||
|Authorization |  bearer access_token_value||

_Request Param_

```
size: 10
page: 1
sort: id, asc
```

_Request Body: raw_

**Parameter**|**Example**|**Required**|**Description**
:-----:|:-----:|:-----:|:-----:
role_type| |FALSE|Should provide for multi meta tabe
account|"enabled ":  false,\ "email\_verified" :  true|FALSE| 
user\_meta| "first\_name": "asif", \"last\_name": "rahman"|FALSE| 

_Response_   
 
```
{
    "content": [
        {
            "id": 16,
            "username": null,
            "email": "test@sekai-lab-bd.com",
            "phone": null,
            "enabled": true,
            "email_verified": true,
            "profile_complete": true,
            "role_type": [
                "CUSTOMER"
            ],
            "account_expired": false,
            "credentials_expired": false,
            "account_locked": false,
            "user_meta": {
                "first_name": "a",
                "last_name": "dfdf",
                "dob": 1583863200000
            }
        },
        {
            "id": 1,
            "username": null,
            "email": "test1@sekai-lab-bd.com",
            "phone": null,
            "enabled": true,
            "email_verified": true,
            "profile_complete": true,
            "role_type": [
                "CUSTOMER"
            ],
            "account_expired": false,
            "credentials_expired": false,
            "account_locked": false,
            "user_meta": {
                "first_name": "a",
                "last_name": "dfdf",
                "dob": 1583863200000
            }
        }
    ],
    "pageable": {
        "sort": {
            "sorted": false,
            "unsorted": true
        },
        "offset": 0,
        "page_size": 20,
        "page_number": 0,
        "unpaged": false,
        "paged": true
    },
    "total_pages": 1,
    "total_elements": 2,
    "last": true,
    "size": 20,
    "number": 0,
    "first": true,
    "number_of_elements": 2,
    "sort": {
        "sorted": false,
        "unsorted": true
    }
}
```

***

#### **User Update**

_URL_ `PUT /v1/accounts/{{id}}`


|Header                  | Value              | Description|
|------------------------|--------------------|------------|
|Content-Type |  application/json||
|Authorization |  bearer access_token_value||


_Request Body: raw_

**Parameter**|**Example**|**Required**|**Description**
:-----:|:-----:|:-----:|:-----:
email| |FALSE| 
phone| |FALSE| 
username| |FALSE| 
role| |FALSE| 
user_meta|"user_meta": { "first_name": "mahfuj", "last_name": "asif", "dob": "2020-03-11" }|FALSE| 
enabled| |FALSE| 
email_verified| |FALSE| 
profile_complete| |FALSE| 

_Response_   
 
```
{
    "id": 3,
    "username": null,
    "email": "ssdddddss@ddd.ccc",
    "phone": null,
    "enabled": false,
    "email_verified": true,
    "profile_complete": true,
    "role_type": [
        "CUSTOMER"
    ]
}
```

***

#### **User Delete**

_URL_ `DELETE /v1/accounts/{{id}}`


|Header                  | Value              | Description|
|------------------------|--------------------|------------|
|Authorization |  bearer access_token_value||


_Response_   
 
```
HTTP Status 204 No Content
```

***

#### **User Toggle Delete Status**

_URL_ `PATCH /v1/accounts/{{id}}`


|Header                  | Value              | Description|
|------------------------|--------------------|------------|
|Content-Type |  application/json||
|Authorization |  bearer access_token_value||


_Request Body: raw_

**Parameter**|**Example**|**Required**|**Description**
:-----:|:-----:|:-----:|:-----:
enabled| |TRUE|Disable(delete) or Enable a account

_Response_   
 
```
{
    "id": 3,
    "username": null,
    "email": "ssdddddss@ddd.ccc",
    "phone": null,
    "enabled": true,
    "email_verified": true,
    "profile_complete": true,
    "role_type": [
        "CUSTOMER"
    ]
}
```
