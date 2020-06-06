#### Analytics user activity:

##### Request

method: `GET`

endpoint: `api/analytics/user_activity/`

authorization: `JWT <token>`

##### Response Success

```json
{
    "status": "OK",
    "data": {
        "last_login": "2020-06-05T12:49:48.409800Z",
        "last_activity": "2020-06-06T15:46:22.854346Z"
    }
}
```
