```
POST /levels/
```
Field             | Description									| ???		| Allowed values
------------------|-----------------------------------------------------------------------------|---------------|-------------------------------------------------------------------
`Slug`            | The title of the level                                                      |Required       |String
`Contents`        | The contents of the level                                                                         |Required       |String

### Example

>Request

```
  {
    "slug": "Exercise2",
    "contents": "contents"
  }
```
>Result

```
{
  "slug": "Exercise2",
  "contents": "contents",
  "url": "http://www.robotarm.com/repository/Exercise2"
}
```

