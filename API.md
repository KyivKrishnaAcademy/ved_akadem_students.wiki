## Base url http://students.veda-kiev.org.ua

***

### POST /api/v1/auth/sign_in
#### Request:
###### Params:
* **email** (required)
* **password** (required)

#### Responce:

##### Success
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
200

##### Failure
###### JSON:

    {
        "errors": [
            "Invalid login credentials. Please try again."
        ]
    }

###### Status:
401

***
### GET /api/v1/auth/validate_token
#### Request:
###### Params:
* **access-token** (required)
* **client** (required)
* **uid** (required)

#### Responce:
##### Success
###### JSON:

    {
        "success": true,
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
200

##### Failure
###### JSON:

    {
        "success": false,
        "errors": [
            "Invalid login credentials"
        ]
    }

###### Status:
401

***
##### GET /api/v1/people