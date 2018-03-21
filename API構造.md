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
  "uuid": ""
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
  "uuid": "",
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
  "request_uuid": "",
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