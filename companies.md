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
  "id": 1,
  "email": "admin@example.com",
  "created_at": "2015-10-11T01:10:35.651Z",
  "updated_at": "2015-10-11T01:10:35.651Z",
  "name": null,
  "description": null,
  "category_id": null,
  "contact_id": null,
  "address_id": null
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