# User Endpoints
## **User Signup**
* **URL**

    /user/signup

* **Method**

    POST

* **Headers**

    `Content-Type: application/json`

* **URL Params**

    1. email: string
    2. password: string

* **example** :

    `{'email':'email@email.com', 'password':'password123'}`

*  **cURL command**

    `curl -X POST http://localhost:8080/api/v1/user/signup -H 'Content-Type: application/json' -d '{"user": {"email":"email@email.com", "password":"password123"}}'`

*  **Success Response**
    * **code** 201
    * **content** `{message: 'User created successfully}'`


## **User Login**
* **URL**

    /user/login

* **Method**

    POST

* **Headers**

    `Content-Type: application/json`

* **URL Params**

    1. email: string
    2. password: string

* **Example**

    `{'email':'email@email.com', 'password':'password123'}`

* **cURL Command**

    `curl -X POST http://localhost:8080/api/v1/user/login -H 'Content-Type: application/json' -d '{"email":"email@gmail.com", "password":"password123"}'`

*  **Success Response**
    * **code** 200
    * **content** 
    ` {
        "id": 1,
        "email": "email@gmail.com",
        "password_digest": "$2a$12$zw02jH8T6jcMIDMsZ077QOnVfzx4yolk5FsAEbue1hnD2BHpDWSHa",
        "created_at": "2021-10-08T19:06:23.749Z",
        "updated_at": "2021-10-08T19:06:23.749Z"
    } `
