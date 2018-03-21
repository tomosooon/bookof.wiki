チェーンにどういう情報を保存するか

isbnは13で一旦共通化する。10ケタで入力されたときは自動変換
http://maehrm.hatenablog.com/entry/20141225/p1

- 種類
  - register
  - request
  - accept
  - review
  - (delete)
  - (reject)
  - (cancel)
  - (reserve)
- 共通パラメータ
  - kind (string, [register,request,accept,review])
  - index （uniqueなコントラクトのID）
  - sender （送信者のアドレス） ⇒ これはメールアドレスとする
  - timestamp(date)
- 個別パラメータ
  - register
    - name : 本の名前（string）
    - isbn : 本のisbnコード（string）
    - book_material_id : 本のuuid（string）
  - request
    - isbn
    - from_date : いつから（date）
    - request_id : requestのuuid(string)
  - accept
    - isbn
    - request_id
    - recipient (受信者のアドレス) ⇒ これはメールアドレスとする  
  - review
    - isbn (string)
    - message (text)
    - star (int: 0~5)

sampleのchain
```
{"index":1,"previous_hash":"1","proof":100,"timestamp":1521525624.3692,"transactions":[]}
{"index":2,"previous_hash":"e9ef7a778e6a9448a61b6cac850e705c747eda1923b14c038cf499bcdcace688","proof":35594,"timestamp":1521525684.8702,"transactions":[{"kind":"register","sender":"tomoaki@fringe81.com","name":"\u672c\u306e\u540d\u524d","isbn":"9784088700113","book_material_id":"\u672c\u306euuid"},{"kind":"request","sender":"fujino@fringe81.com","isbn":"9784088700113","from_date":"2018-03-21","request_id":"request\u306euuid"}]}
{"index":3,"previous_hash":"be7cb336b8c82cd7e48f8a6085d5d5e1a57750ae7fdc5e7aab42acd69567e4b8","proof":17418,"timestamp":1521525711.618,"transactions":[{"kind":"accept","sender":"tomoaki@fringe81.com","isbn":"9784088700113","request_id":"request\u306euuid","recipient":"fujino@fringe81.com"},{"kind":"register","sender":"fujino@fringe81.com","name":"\u30b8\u30fc\u30ce\u672c","isbn":"9784088700113","book_material_id":"jino"},{"kind":"review","sender":"fujino@fringe81.com","isbn":"9784088700113","message":"\u30ec\u30d3\u30e5\u30fc\u306e\u5185\u5bb9\u3060\u3088\uff01","star":4}]}
```

sample のjson
```json
[
  {
    "index": 1,
    "previous_hash": "1",
    "proof": 100,
    "timestamp": 1521525624.3692129,
    "transactions": [

    ]
  },
  {
    "index": 2,
    "previous_hash": "e9ef7a778e6a9448a61b6cac850e705c747eda1923b14c038cf499bcdcace688",
    "proof": 35594,
    "timestamp": 1521525684.870164,
    "transactions": [
      {
        "kind": "register",
        "sender": "tomoaki@fringe81.com",
        "name": "本の名前",
        "isbn": "9784088700113",
        "book_material_id": "本のuuid"
      },
      {
        "kind": "request",
        "sender": "fujino@fringe81.com",
        "isbn": "9784088700113",
        "from_date": "2018-03-21",
        "request_id": "requestのuuid"
      }
    ]
  },
  {
    "index": 3,
    "previous_hash": "be7cb336b8c82cd7e48f8a6085d5d5e1a57750ae7fdc5e7aab42acd69567e4b8",
    "proof": 17418,
    "timestamp": 1521525711.618001,
    "transactions": [
      {
        "kind": "accept",
        "sender": "tomoaki@fringe81.com",
        "isbn": "9784088700113",
        "request_id": "requestのuuid",
        "recipient": "fujino@fringe81.com"
      },
      {
        "kind": "register",
        "sender": "fujino@fringe81.com",
        "name": "ジーノ本",
        "isbn": "9784088700113",
        "book_material_id": "jino"
      },
      {
        "kind": "review",
        "sender": "fujino@fringe81.com",
        "isbn": "9784088700113",
        "message": "レビューの内容だよ！",
        "star": 4
      }
    ]
  }
]

```