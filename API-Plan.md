# Plan

## API

- GET /plan
- GET /plan/:userName
- POST /plan (private)
- PATCH /plan/:userName/:planId (private)
- DELETE /plan/:userName/:planId (private)

## GET /plan

#### Response

- body

```
{
    "status": 200,
    "result": {
        "plans": [
            {
                "id": "dslfn309ru2093",
                "title": "伊豆",
                "owner": "kikurage",
                "userId": "dnafirgoanrugn",
                "created": "2015-10-10",
                "updated": "2015-10-10",
            },
            {
                "id": "dslfn309ru2093",
                "title": "伊豆",
                "owner": "jinssk",
                "userId": "dnafirgoanrugn",
                "created": "2015-10-10",
                "updated": "2015-10-10",
            },
            ...
            {
                "id": "dslfn309ru2093",
                "title": "伊豆",
                "owner": "dooor",
                "userId": "dnafirgoanrugn",
                "created": "2015-10-10",
                "updated": "2015-10-10",
            }
        ]
    }
}
```

## GET /plan/:userName

#### Response

- body

```
{
    "status": 200,
    "result": {
        "plans": [
            {
                "id": "dslfn309ru2093",
                "title": "伊豆",
                "owner": "kikurage",
                "userId": "dnafirgoanrugn",
                "created": "2015-10-10",
                "updated": "2015-10-10",
            },
            {
                "id": "dslfn309ru2093",
                "title": "伊豆",
                "owner": "kikurage",
                "userId": "dnafirgoanrugn",
                "created": "2015-10-10",
                "updated": "2015-10-10",
            },
            ...
            {
                "id": "dslfn309ru2093",
                "title": "伊豆",
                "owner": "kikurage",
                "userId": "dnafirgoanrugn",
                "created": "2015-10-10",
                "updated": "2015-10-10",
            }
        ]
    }
}
```

## POST /plan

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
    "title": "伊豆"
}
```

#### Response

```
{
    "status": 200,
    "result": {
        "plan": {
            "id": "dslfn309ru2093",
            "title": "伊豆",
            "owner": "kikurage",
            "userId": "dnafirgoanrugn",
            "created": "2015-10-10",
            "updated": "2015-10-10",
        }
    }
}
```

## PATCH /plan/:userName/:planId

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
    "title": "Updated 伊豆"
}
```

#### Response

```
{
    "status": 200,
    "result": {
        "plan": {
            "id": "dslfn309ru2093",
            "title": "Updated 伊豆",
            "owner": "kikurage",
            "userId": "dnafirgoanrugn",
            "created": "2015-10-10",
            "updated": "2015-10-10",
        }
    }
}
```

## DELETE /plan/:userName/:planId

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
    "stauts": 201,
    "result": {}
}
```