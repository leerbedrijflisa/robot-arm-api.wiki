```
GET /user
```

### Request
Field 		  | Description
------------------|--------------------------------
`name`     | The name of the user.
`lastName` | The lastname of the user.
`userName` | The usernem of the user.
`email`    | The email of the user.
`password` | The password of the user.

### Response
>Result

```
{
  "name": "Example",
  "lastName": "Example",
  "userName": "Exampletje",
  "email": "Example@hotmail.com",
  "password": "example"
}
```

If the user cannot be found the result will be ,
```
The username or password is not correct or is not registered
```
