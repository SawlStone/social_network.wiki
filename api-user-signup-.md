#### Signup user:

##### Request

method: `POST`

endpoint: `api/user/signup/`

params: 
```json
{
    "username": "john",
    "email": "john@gmail.com",
    "password": "12345678"
}
```

##### Response Success

```json
{
    "status": "OK",
    "data": {
        "username": "john",
        "email": "john@gmail.com"
    }
}
```

##### Response Error (one of several)

```json
{
    "status": "FAIL",
    "errors": {
        "username": [
            "A user with that username already exists."
        ],
        "password": [
            "This field is required."
        ]
    }
}
```