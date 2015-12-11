# Photo

## API

- GET /plan/:userName/:planId/photo
- POST /plan/:userName/:planId/photo (private)
- PATCH /plan/:userName/:planId/photo/:photoId (private)
- DELETE /plan/:userName/:planId/photo/:photoId (private)

## GET /plan/:userName/:planId/photo

#### Response

- body

```
{
    "stauts": 200,
    "result": {
        "photos": [
            {
                "id": "enwoa483053u5"
                "planId": "enwoa483053u5"
                "userId": "enwoa483053u5"
                "owner": "kikurage"
                "latitude": 32.12345,
                "longitude": 123.12345,
                "date": 1234567890,
                "description": "男4人、恋人岬",
                "created": "2015-10-10",
                "updated": "2015-10-10",
                "url": "http://izu.hakaba.xyz/enwoa483053u5"
            },
            {
                "id": "enwoa483053u5"
                "planId": "enwoa483053u5"
                "userId": "enwoa483053u5"
                "owner": "kikurage"
                "latitude": 32.12345,
                "longitude": 123.12345,
                "date": 1234567890,
                "description": "男4人、恋人岬",
                "created": "2015-10-10",
                "updated": "2015-10-10",
                "url": "http://izu.hakaba.xyz/enwoa483053u5"
            },
            ...
            {
                "id": "enwoa483053u5"
                "planId": "enwoa483053u5"
                "userId": "enwoa483053u5"
                "owner": "kikurage"
                "latitude": 32.12345,
                "longitude": 123.12345,
                "date": 1234567890,
                "description": "男4人、恋人岬",
                "created": "2015-10-10",
                "updated": "2015-10-10",
                "url": "http://izu.hakaba.xyz/enwoa483053u5"
            }
        ]
    }
}
```

## POST /plan/:userName/:planId/photo

`private`

#### Request

- header

```
{
    "X-Session-Token": "12uhbe1o231824130481"
}
```

- body

`Content-Type` must be `*multipart/form-data`*`

- `json`
    - `Content-Disposition: form-data`
    - `name="detail"`
    - `filename="detail.json"`
    - `"Content-Type: application/json"`

```
{
    "detail": {
        "description": "男4人、恋人岬",
        "latitude": 32.12345,
        "longitude": 123.12345,
        "date": 1234567890
    }
}
```

- `image`
    - `Content-Disposition: form-data`
    - `name="photo"`
    - `filename="image.jpg"`
    - `"Content-Type: image/jpg"`

```
 00x0 10x0 02xx 0001
 00x0 10x0 02xx 0001
 00x0 10x0 02xx 0001
 00x0 10x0 02xx 0001
 00x0 10x0 02xx 0001
```

#### Response

- body

```
{
    "status": 200,
    "result": {
        "photo": {
            "id": "enwoa483053u5"
            "planId": "enwoa483053u5"
            "userId": "enwoa483053u5"
            "owner": "kikurage"
            "latitude": 32.12345,
            "longitude": 123.12345,
            "date": 1234567890,
            "description": "男4人、恋人岬",
            "created": "2015-10-10",
            "updated": "2015-10-10",
            "url": "http://izu.hakaba.xyz/enwoa483053u5"
        }
    }
}
```

## PATCH /plan/:userName/:planId/photo/:photoId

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
    "description": "男4人、恋人岬",
    "latitude": 32.12345,
    "longitude": 123.12345,
    "date": 1234567890
}
```

#### Response

- body

```
{
    "status": 200,
    "result": {
        "photo": {
            "id": "enwoa483053u5"
            "planId": "enwoa483053u5"
            "userId": "enwoa483053u5"
            "owner": "kikurage"
            "latitude": 32.12345,
            "longitude": 123.12345,
            "date": 1234567890,
            "description": "男4人、恋人岬",
            "created": "2015-10-10",
            "updated": "2015-10-10",
            "url": "http://izu.hakaba.xyz/enwoa483053u5"
        }
    }
}
```

## DELETE /plan/:userName/:planId/photo/:photoId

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