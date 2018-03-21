# エンドポイント

## register
```
POST
#{ip}:5000/register

params
{
  "sender": "",
  "name": "",
  "isbn": "",
  "book_material_id": ""
}

response
{
  "message": "Register request has been accepted."
}
```

## request
```
POST
#{ip}:5000/request

params
{
  "sender": "",
  "isbn": "",
  "request_id": "",
  "from_date": ""
}

response
{
  "message": "Request request has been accepted."
}
```

## accept
```
POST
#{ip}:5000/accept

params
{
  "sender": "",
  "isbn": "",
  "request_id": "",
  "recipient": "",
}

response
{
  "message": "Accept request has been accepted."
}
```

## review
```
POST
#{ip}:5000/review

params
{
  "sender": "",
  "isbn": "",
  "message": "",
  "star": "",
}

response
{
  "message": "Review request has been accepted."
}
```