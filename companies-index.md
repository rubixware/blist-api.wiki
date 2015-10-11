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
    "name": "Examples express",
    "description": "Examples express le vende, le ofrece, le viene manejando lo que viene siendo un contenido super epico, poco convencional, maravilloso",
    "category_id": 2,
    "tags": [
      "Desarrollo de software",
      "Cabras a domicilio"
    ],
    "website": "http://example.com",
    "facebook": "http://fb.com/example",
    "twitter": "http://t.co/example",
    "phone": "555-452-6398",
    "contact_email": "contact@example.com",
    "street": "Avenida Example",
    "suburb": "Hacienda el example",
    "city": "San example",
    "region": "Nuevo exaple",
    "latitude": "25.660569",
    "longitude": "-100.420176"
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