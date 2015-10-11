## Index

**Route** 
```javascript 
/companies 
```

**Method**
```ruby 
GET
```

**Headers**
```ruby 
Accept: application/json
Accept: application/vnd.blistapi.v1
```

**Request params**
```ruby 
{ }
```  

**Response Success** *Code*:  `200`
```ruby
{
  "companies": [
    {
      "id": 1,
      "email": "admin@example.com",
      "created_at": "2015-10-10T21:59:07.052Z",
      "updated_at": "2015-10-10T21:59:22.879Z",
      "auth_token": "f08190b766d44bcca37edfa1bb7a4784"
    }
  ]
}
```
**Response Error** *Code*:  `422`
```ruby
{
  "errors": [
    {
      "message": "Dunno, try again",
      "code": " ¯\_(ツ)_/¯ " 
    }
  ]
}
```