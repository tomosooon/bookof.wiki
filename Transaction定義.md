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
    - uuid : 本のuuid（string）
  - request
    - isbn
    - fromDate : いつから（date）
    - uuid : requestのuuid(string)
  - accept
    - isbn
    - request_uuid
    - recipient (受信者のアドレス) ⇒ これはメールアドレスとする  
  - review
    - isbn (string)
    - message (text)
    - star (int: 0~5)
    - recipient (受信者のアドレス) ⇒ これはメールアドレスとする  
