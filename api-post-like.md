#### Create like:

##### Request

Description: Like and dislike are processed by one endpoint. If post has like, response value of param `like` will be `true`. If not - `like` will be `false`.

method: `POST`

endpoint: `api/post/like/`

authorization: `JWT <token>`

params: 
```json
{
    "post_id": "33",
}
```

##### Response Success

```json
{
    "status": "OK",
    "data": {
        "post_id": "33",
        "like": true,
    }
}
```

##### Response Error (one of several)

```json
{
    "status": "FAIL",
    "errors": {
        "post_id": [
            "This field is required."
        ]
    }
}
```
