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
                "created": "2015-10-10",
                "updated": "2015-10-10",
            },
            {
                "id": "dslfn309ru2093",
                "name": "kikurage",
                "created": "2015-10-10",
                "updated": "2015-10-10",
            },
            ...
            {
                "id": "dslfn309ru2093",
                "name": "kikurage",
                "created": "2015-10-10",
                "updated": "2015-10-10",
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
            "created": "2015-10-10",
            "updated": "2015-10-10"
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
            "created": "2015-10-10",
            "updated": "2015-10-10"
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
            "created": "2015-10-10",
            "updated": "2015-10-10"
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
