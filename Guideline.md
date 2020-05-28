After running the project `oauth_client_details`, `accounts`, `roles` and `role_users` tables are created in the database.

* **oauth_client_details** : This table contains [Oauth2](https://oauth.net/code/) client information. Please insert values accordingly. `client_id` and `client_secret` will be used to login to this system.

* **accounts** This table contains presumably common account attributes such as `id`, `user_name`, `email`, `email_verified` etc.

* **roles** This table contains role details. 

* **role_users** This table is used to map `accounts` table with `roles`. 


Accounts table stores only basic information, to store additional user information please add new tables, then add the table name in `role` table with associate roles. For example check `src\main\resources\scripts\business_seeder.sql` file.


Now that our database is prepared to hold all necessary user information, we can register new user. Registration process can be customized using [Registration configuration](https://github.com/asif-pvt/test/wiki/Configurations#registration-configuration)

SNS Registration/login is available with the following providers
* FACEBOOK
* GOOGLE
* TWITTER
* INSTAGRAM
* YAHOO JAPAN

Use [Login configuration](https://github.com/asif-pvt/test/wiki/Configurations#login-configuration) to customize user login


User can perform CRUD to himself only, to allow other user use this [configuration](https://github.com/asif-pvt/test/wiki/Configurations#user-configuration)

User can change password. [Configure here] whether to send email or call back or both during reset password.

 
### **Summary**   
* Run the project which creates `oauth_client_details`, `accounts`, `roles` and `role_users` tables in database.
* Create ```user meta tables``` to hold user meta information and provide role accordingly(by inserting user meta table name in role table).
* Configure registration/login if needed.
* Call APIs to Register, login or user CRUD.