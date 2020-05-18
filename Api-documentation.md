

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



