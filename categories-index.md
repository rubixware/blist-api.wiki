## Index

**Route** 
```javascript 
/categories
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
  "categories": [
    {
      "id": 1,
      "name": "Freelancer"
    },
    {
      "id": 2,
      "name": "Start up"
    },
    {
      "id": 3,
      "name": "PYME"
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