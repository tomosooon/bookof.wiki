全てのモデル

- BookMaterial
- Book
- User
- Request
- Review


モデル定義
- BookMaterial 本のインスタンス
  - user (User) 誰が持っているか
  - isbn (string)
  - uuid (string)
- Book 本という概念
  - isbn (string)
  - reviews ([Review])
  - requests ([Request])
- Review
  - star (int 1~5)
  - message (text)
  - isbn (string)
  - user (User)
- User
  - email
  - Reviews ([Review])
  - bookMaterials ([BookMaterial])
- Request
  - Book (Book)


