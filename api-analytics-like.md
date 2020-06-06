#### Analytics like:

##### Request

method: `GET`

endpoint: `api/analytics/like/`

authorization: `JWT <token>`

params: 
```date_from=2020-06-02&date_to=2020-06-06```

##### Response Success

```json
{
    "status": "OK",
    "data": [
        {
            "data": "2020-06-02",
            "total_likes": 10
        },
        {
            "data": "2020-06-03",
            "total_likes": 26
        },
    ]
}
```

##### Response Error (one of several)

```json
{
    "status": "FAIL",
    "errors": {
        "date_from": [
            "This field is required."
        ],
        "date_to": [
            "This field is required."
        ]
    }
}
```
