After running the project `oauth_client_details`, `accounts`, `roles` and `role_users` tables are created in the database.

* **oauth_client_details** : This table contains [Oauth2](https://oauth.net/code/) client information. Please insert values accordingly. `client_id` and `client_secret` will be used to login to this system.

* **accounts** This table contains presumably common account attributes such as `email`, `email_verified` etc.

* **roles** This table contains role details. 

* **role_users** This table is used to map `accounts` table with `roles`. 