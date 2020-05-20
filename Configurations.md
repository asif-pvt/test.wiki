This project allows customization through different configuration properties in `src\main\resources\application.properties`

#### **Registration configuration** 
At least one of the following unique parameters are supposed to be mandatory during registration.   

    * username   
    * email   
    * phone   
    * provider_id   

To make email and phone mandatory set `registration.mandatory.parameters=phone,email`. With this setting during registration user must provide email and phone number while username and provider_id remains optional.

To send verification email after registration set `registration.verification.email=true`

To get user registration information in callback set your callback url in `registration.callback.url`

Provide which role should be assigned to user during SNS registration in `registration.sns.role`

In the properties file update `Account management` section to provide default values.

***

#### **Login configuration**
Allow user to login with phone or email by setting `login.parameters=phone,email`. 


***

#### **User Configuration**
Use `User management` to configure user actions.
Add Comma separated role list who can access user search API to search any user.
example `user.management.search-api-permission=ADMIN,CUSTOMER`

Similarly set update and delete API permission can be set.

***

#### **Reset password Configuration** : 
`reset.password.send.email` : Send reset password email with default template if true, ignore if false or empty.

`reset.password.callback.url` : Call back to business application when user requests reset password, ignore if empty

***



