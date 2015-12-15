# Auth

## API

- GET /auth/me (private)
- POST /auth
- DELETE /auth (private)

## GET /auth/me

`private`

#### Request

- header

```
{
    "X-Session-Token": "12uhbe1o231824130481"
}
```

#### Response

- body

```
{
    "status": 200,
    "result": {
        "user": {
            "id": "dslfn309ru2093",
            "name": "kikurage",
            "created": 1234567890,
            "updated": 1234567890,
            "token": "dlsfjaijfwo392ur0985u2"
        }
    }
}
```

## POST /auth

#### Request

- body

```
{
    "name": "kikurage",
    "password": "kikurage_password"
}
```

#### Response

- body

```
{
    "status": 200,
    "result": {
        "user": {
            "id": "dslfn309ru2093",
            "name": "kikurage",
            "created": 1234567890,
            "updated": 1234567890,
            "token": "dlsfjaijfwo392ur0985u2"
        }
    }
}
```

## DELETE /auth

`private`

#### Request

- header

```
{
    "X-Session-Token": "12uhbe1o231824130481"
}
```

#### Response

- body

```
{
    "status": 201,
    "result": {}
}
```