# Project-Izu API

## Common

#### Entry Point

- `http://izu.hakaba.xyz/api/v1/`

#### How to handle token

##### when Request

- Add token as value to HTTP Header for X-Session-Token

##### when Response

- token is included in response body

#### Response Format

- json (or protocol buffers)

##### JSON

###### `on success`

```
{
    "status": 200, // HTTP Status Code
    "result": {
        "object": { // name of object. object{} or objects[]
            "property": "value",
            "property": "value",
            ...
            "property": "value"
        }
    }
}
```

###### `on error`

```
{
    "status": 400 // HTTP Status Code
    "result": {
        "error": {
            "message": "INVALID_PARAMETER" // description about occurred error
        }
    }
}
```
