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
    "url": "localhost:31415/repository/Exercise2"
  },
  {
    "slug": "Exercise3",
    "contents": "...",
    "url": "localhost:31415/repository/Exercise3"
  }
```