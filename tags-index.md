## Index

**Route** 
```javascript 
/tags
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
  "tags": [
    {
      "id": 1,
      "name": "Desarrollo de software"
    },
    {
      "id": 2,
      "name": "Venta de examples"
    },
    {
      "id": 3,
      "name": "Textiles"
    },
    {
      "id": 4,
      "name": "Musica y entretenimiento"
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