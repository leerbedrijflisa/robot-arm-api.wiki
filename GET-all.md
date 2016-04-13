```
GET /levels
```

### Request

Field 		  | Description
------------------|--------------------------------
`slug`     | The title of the level.
`Contents` | The contents of the level.
`Url`      | The url for the level.

### Response
##### Example

>Result

```
  {
    "slug": "Exercise2",
    "contents": "...",
    "url": "http://www.robotarm.com/repository/Exercise2"
  },
  {
    "slug": "Exercise3",
    "contents": "...",
    "url": "http://www.robotarm.com/repository/Exercise3"
  }
```