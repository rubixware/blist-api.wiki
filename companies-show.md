## Show

**Route** 
```javascript 
/companies/:id <- el ID de la company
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
  "company": {
    "id": 1,
    "email": "admin@example.com",
    "name": "example express",
    "description": "Example description",
    "address_id": null,
    "category": 1,
    "tags": [
      "Desarrollo de software",
      "Venta de examples"
    ],
    "website": "http://example.com",
    "facebook": "fb.com/example",
    "twitter": "twitter.com/example",
    "phone": "555-458-9631",
    "contact_email": "contacto@example.com"
  }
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