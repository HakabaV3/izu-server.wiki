# User

## API

- GET /user
- GET /user/:name
- POST /user
- PATCH /user/:name (private)
- DELETE /user/:name (private)

## GET /user

#### Response

- body

```
{
    "status": 200,
    "result": {
        "users": [
            {
                "id": "dslfn309ru2093",
                "name": "kikurage",
                "created": 1234567890,
                "updated": 1234567890,
            },
            {
                "id": "dslfn309ru2093",
                "name": "kikurage",
                "created": 1234567890,
                "updated": 1234567890,
            },
            ...
            {
                "id": "dslfn309ru2093",
                "name": "kikurage",
                "created": 1234567890,
                "updated": 1234567890,
            }
        ]
    }
}
```

## GET /user/:name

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
        }
    }
}
```

## POST /user

#### Resuest

- body

```
{
    "name": "kikurage",
    "password": "kikurage_password"
}
```

#### Request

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
            "token": "dafiaowjf9323"
        }
    }
}
```

## PATCH /user/:name

`private`

#### Request

- header

```
{
    "X-Session-Token": "12uhbe1o231824130481"
}
```

- body

```
{
    "name": "updated_kikurage", // optional
    "password": "updated_kikurage_password" // optional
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
            "name": "updated_kikurage",
            "created": 1234567890,
            "updated": 1234567890,
        }
    }
}
```

## DELETE /user/:name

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
