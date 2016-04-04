```
POST /levels/
```
Field             | Description									| ???		| Allowed values
------------------|-----------------------------------------------------------------------------|---------------|-------------------------------------------------------------------
`Slug`            | The title of the level                                                      |Required       |String
`Contents`        | ...                                                                         |Required       |String

### Example

>request
```
  {
    "slug": "Exercise2",
    "contents": "contents"
  }
```
>result
```
{
  "slug": "Exercise2",
  "contents": "contents",
  "url": "http://www.robotarm.com/repository/Exercise2"
}
```

