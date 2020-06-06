#### Login user:

##### Request

method: `POST`

endpoint: `api/user/login/`

params: 
```json
{
    "username": "john",
    "password": "12345678"
}
```

##### Response Success

```json
{
    "status": "OK",
    "data": {
        "user": "john",
        "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1c2VyX2lkIjoxLCJ1c2VybmFtZSI6ImFkbWluIiwiZXhwIjoxNTkyNjcyNjUxLCJlbWFpb"
    }
}
```

##### Response Error (one of several)

```json
{
    "status": "FAIL",
    "errors": {
        "non_field_errors": [
            "Unable to log in with provided credentials."
        ]
    }
}
```