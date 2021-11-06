
# User Routes

| Method        | URL                  | description            |
| ------------- | -------------        |-------------           |
| POST          | /user/signup  |create a new user  |
| POST           | /user/login  |authenticate  a user|

## **User Signup**
* **URL**

    /user/signup

* **Method**

    POST

* **Headers**

    `Content-Type: application/json`

* **Request Params**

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

* **Request Params**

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


# Product Routes

| Method        | URL                  | description            |
| ------------- | -------------        |-------------           |
| POST          | /product  |create a new product  |
| GET           | /product/:id  |return a specific product|
| GET           | /product  |return all products|
| DELETE           | /product/:id  |delete a product|
| PUT        | /product/:id  |update a product|

## Create Product

* **URL**

    /product

* **Method**

    POST

* **Headers**

    `Content-Type: application/json`

* **Request Params**

    1. name: string
    2. description: string
    3. quantity: number
    4. price: number
    5. status: number
    6. supplier_id: foreign_key

* **example** :

    `{'name':'product_name', 'description':'product_description', 'quantity':'1', 'price':'1.0', 'status':'2', 'supplier_id':'1'}`

*  **cURL command**

    `curl -X POST http://localhost:8080/api/v1/product -H 'Content-Type: application/json' -d '{"name":"name", "description":"description", "quantity":1, "price":12, "status":2, "supplier_id":1}'`

*  **Success Response**
    * **code** 201
    * **content** `{message: 'Product was created successfully}'`

*  **Error Response**

    * **code** 422
    * **content** `{message: 'Product was not created}'`

## Update Product

* **URL**

    /product/:id

* **Method**

    PUT

* **Headers**

    `Content-Type: application/json`

* **Request Params**
    1. id: number
    2. name: string
    3. description: string
    4. quantity: number
    5. price: number
    6. status: number
    7. supplier_id: foreign_key


* **example** :

    `{'id':1, 'name':'product_name', 'description':'product_description', 'quantity':'1', 'price':'1.0', 'status':'2', 'supplier_id':'1'}`

*  **cURL command**

    `curl -X POST http://localhost:8080/api/v1/product -H 'Content-Type: application/json' -d '{"id":1, "name":"name", "description":"description", "quantity":1, "price":12, "status":2, "supplier_id":1}'`

*  **Success Response**
    * **code** 200
    * **content** `{message: 'Product was updated successfully}'`

*  **Error Response**
  
    * **code** 404
    * **content** `{message: 'Product was not found}'`

    or

    * **code** 422
    * **content** `{message: 'Product was not updated}'`

## Delete Product

* **URL**

    /product/:id

* **Method**

    DELETE

* **Headers**

    `Content-Type: application/json`

* **Request Params**
    1. id: number

* **example** :

    `{'id':1}`

*  **cURL command**

    `curl -X DELETE http://localhost:8080/api/v1/product`

*  **Success Response**
    * **code** 200
    * **content** `{message: 'Product was Deleted successfully}'`

*  **Error Response**
  
    * **code** 404
    * **content** `{message: 'Product was not found}'`

## Fetch Product

* **URL**

    /product/:id

* **Method**

    GET

* **Headers**

    `Content-Type: application/json`

* **Request Params**
    1. id: number

* **example** :

    `{'id':1}`

*  **cURL command**

    `curl -X POST http://localhost:8080/api/v1/product -H 'Content-Type: application/json' -d '{"id": 1}'`

*  **Success Response**
    * **code** 200
    * **content** 
    ` {
        "id": 1,
        "name": "product_name",
        "description": "product_description",
        "quantity": 1,
        "price": 1,
        "status": 2,
        "created_at": "2021-10-08T19:06:23.749Z",
        "updated_at": "2021-10-08T19:06:23.749Z",
        "supplier_id": 1
    } `

*  **Error Response**
  
    * **code** 404
    * **content** `{message: 'Product was not found}'`






# Supplier Routes

| Method        | URL                  | description            |
| ------------- | -------------        |-------------           |
| POST          | /supplier  |create a new supplier  |
| GET           | /supplier/:id  |return a specific supplier|
| GET           | /supplier  |return all suppliers|
| DELETE           | /supplier/:id  |delete a supplier|
| PUT        | /supplier/:id  |update a supplier|

## Create Supplier

* **URL**

    /supplier

* **Method**

    POST

* **Headers**

    `Content-Type: application/json`

* **Request Params**

    1. email: string
    2. name: string
    3. phone: number
    4. address: number
    5. field: number

* **example** :

    `{'email':'email@email.com', 'name':'supplier_name', 'phone':'123456789', 'address':'supplier_address', 'field':'supplier_field'}`

*  **cURL command**

    `curl -X POST http://localhost:8080/api/v1/supplier -H 'Content-Type: application/json' -d '{"email":"email@email.com", "name":"supplier_name", "phone":"123456789", "address":"supplier_address", "field":"supplier_field"}'`

*  **Success Response**
    * **code** 201
    * **content** `{message: 'Supplier was created successfully}'`

*  **Error Response**
  
    * **code** 422
    * **content** `{message: 'Supplier was not created}'`

## Update Supplier

* **URL**

    /supplier/:id

* **Method**

    PUT

* **Headers**

    `Content-Type: application/json`

* **Request Params**
    1. email: string
    2. name: string
    3. phone: number
    4. address: number
    5. field: number


* **example** :

    `{'id':1, 'email':'email@email.com', 'name':'supplier_name', 'phone':'123456789', 'address':'supplier_address', 'field':'supplier_field'}`
*  **cURL command**

    `curl -X PUT http://localhost:8080/api/v1/supplier -H 'Content-Type: application/json' -d '{"id":1, "name":"supplier_name", "phone":"123456789", "address":"supplier_address", "field":"supplier_field"}'`

*  **Success Response**
    * **code** 200
    * **content** `{message: 'Supplier was updated successfully}'`

*  **Error Response**
  
    * **code** 404
    * **content** `{message: 'Supplier was not found}'`

    or

    * **code** 422
    * **content** `{message: 'Supplier was not updated}'`

## Delete Supplier

* **URL**

    /supplier/:id

* **Method**

    DELETE

* **Headers**

    `Content-Type: application/json`

* **Request Params**
    1. id: number

* **example** :

    `{'id':1}`

*  **cURL command**

    `curl -X DELETE http://localhost:8080/api/v1/supplier -H 'Content-Type: application/json' -d '{"id":1}'`

*  **Success Response**
    * **code** 200
    * **content** `{message: 'Supplier was deleted successfully}'`

*  **Error Response**
  
    * **code** 404
    * **content** `{message: 'Supplier was not found}'`

## Fetch Supplier

* **URL**

    /supplier/:id

* **Method**

    GET

* **Headers**

    `Content-Type: application/json`

* **Request Params**
    1. id: number

* **example** :

    `{'id':1}`

*  **cURL command**

    `curl -X POST http://localhost:8080/api/v1/supplier -H 'Content-Type: application/json' -d '{"id": 1}'`

*  **Success Response**
    * **code** 200
    * **content** 
    ` {
        "id": 1,
        "email": "email@email.com",
        "name": "supplier_name",
        "phone": "123456789",
        "address": "supplier_address",
        "field": "supplier_field",
        "created_at": "2021-10-08T19:06:23.749Z",
        "updated_at": "2021-10-08T19:06:23.749Z",
    } `

*  **Error Response**
  
    * **code** 404
    * **content** `{message: 'Supplier was not found}'`