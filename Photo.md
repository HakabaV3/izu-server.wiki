# Photo
## Fields
| name | type | nullable | description |
|---|---|---|---|
| id | string | false | unique id |
| userId | string | false | see [[User|User]] |
| planId | string | false | see [[Plan|Plan]] |
| description | string | true | photo description |
| owner | string | false | owner user id. see [[User|User]] |
| date | integer | true | photographed date, UnixTime ex) 1449991055
| latitude | float | true | |
| longitude | float | true | |
| url | string | false | image url |
| created | integer | false | UnixTime ex) 1449991055 |
| updated | integer | false | UnixTime ex) 1449991055 |
