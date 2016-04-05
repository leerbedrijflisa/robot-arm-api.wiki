```
POST /levels/
```

### Request

Field             | Description									| ???		| Allowed values
------------------|-----------------------------------------------------------------------------|---------------|-------------------------------------------------------------------
`Slug`            | The title of the level                                                      |Required       |String
`Contents`        | The contents of the level                                                                         |Required       |String

>Request

```
  {
    "slug": "Exercise2",
    "contents": "contents"
  }
```

### Response

Field             | Description									| ???		| Allowed values
------------------|-----------------------------------------------------------------------------|---------------|-------------------------------------------------------------------
`Url`            | The url of the level                                                      |Required       |String

### Example

>Result

```
{
  "slug": "Exercise2",
  "contents": "contents",
  "url": "http://www.robotarm.com/repository/Exercise2"
}
```

