```
POST /levels/
```

### Request

Field             | Description									| Required		| Allowed values
------------------|-----------------------------------------------------------------------------|---------------|-------------------------------------------------------------------
`Slug`            | The title of the level                                                      |Required       |Letters and numbers only.
`Contents`        | The contents of the level                                                                         |Required       |String

>Example

```
  {
    "slug": "Exercise2",
    "contents": "contents"
  }
```

### Response

Field             | Description									| Required		| Allowed values
------------------|-----------------------------------------------------------------------------|---------------|-------------------------------------------------------------------
`Url`            | The url of the level                                                      |Auto       |Slug

> Example

```
{
  "slug": "Exercise2",
  "contents": "contents",
  "url": "http://www.robotarm.com/repository/Exercise2"
}
```

