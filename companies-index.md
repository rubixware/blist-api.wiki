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
      "name": null,
      "description": null,
      "category_id": null,
      "contact_id": null,
      "address_id": null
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