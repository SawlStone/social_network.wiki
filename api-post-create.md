#### Create post:

##### Request

method: `POST`

endpoint: `api/post/create/`

authorization: `JWT <token>`

params: 
```json
{
    "title": "Title 1",
    "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt.",
    "created_at": "2020-06-06T17:11:23Z" optional
}
```

##### Response Success

```json
{
    "status": "OK",
    "data": {
        "id": 30,
        "title": "Title 1",
        "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt.",
        "created_at": "2020-06-06T17:11:23Z",
        "updated_at": "2020-06-06T17:11:23Z",
        "user": 1
    }
}
```

##### Response Error (one of several)

```json
{
    "status": "FAIL",
    "errors": {
        "text": [
            "This field is required."
        ]
    }
}
```
