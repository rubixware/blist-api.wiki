## CREATE

**Route** 
```javascript 
/sessions
```

**Method**
```ruby 
POST
```

**Headers**
```ruby 
Accept: application/json
Accept: application/vnd.blistapi.v1
```

**Request params**
```ruby 
{ "session": 
    { 
      "email": "admin@example.com", 
      "password": "password"
    }
}
```  

**Response Success** *Code*:  `200`
```ruby
{
  auth_token: "token chido para hacer peticiones"
}
```
**Response Error** *Code*:  `401`
```ruby
{
  "errors": [
    {
      "message": "Credenciales invalidas",
      "code": " ¯\_(ツ)_/¯ " 
    }
  ]
}
```