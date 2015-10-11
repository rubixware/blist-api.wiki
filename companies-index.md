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
    "name": "example name",
    "description": "example desc",
    "address_id": null,
    "tags": [
      "Desarrollo de software",
      "Venta de examples"
    ],
    "category": "Start up",
    "website": "http://example.com",
    "facebook": "fb.com/example",
    "twitter": "twitter.com/example",
    "phone": "555-458-9631",
    "contact_email": "contacto@example.com"
  },
  {
     ...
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