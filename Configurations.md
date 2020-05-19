### This project allows customization through different configuration properties in `src\main\resources\application.properties`

1. **Registration configuration** : At least one of the following unique parameters are supposed to be mandatory during registration.
    * username
    * email
    * phone
    * provider_id

To make email and phone mandatory set `registration.mandatory.parameters=phone,email`. With this setting during registration user must provide email and phone number while username and provider_id remains optional.

To send verification email during set `registration.verification.email=true`

To get user registration information in callback set your callback url in `registration.callback.url`

Provide which role should be assigned to user during SNS registration in `registration.sns.role`

In the properties file update `Account management` section to provide default values.

***

2. **Login configuration** :jnjnjf

