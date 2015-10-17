#### POST /api/v1/auth/sign_in
##### Request:
###### Params:
* **email** (required)
* **password** (required)

##### Responce:
###### JSON:

    {
        "data": {
            "complex_name": String
        }
    }

###### Headers:
* **access-token** String
* **client** String
* **uid** String
* **expiry** Number

###### Status:
**200**

***
##### GET /api/v1/auth/validate_token

***
##### GET /api/v1/people