全てのモデル

- BookMaterial
- Book
- User
- Request
- Review


モデル定義
- BookMaterial 本のインスタンス
  - user (User) 誰が持っているか
  - book (Book)
  - uuid (string)
- Book 本という概念
  - isbn (string)
  - reviews ([Reviews])
  - requests ([Request])
  - bookMaterials ([BookMaterials])
- Review
  - star (int 1~5)
  - message (text)
  - isbn (string)
  - user (User)
- User
  - email
  - bookMaterials ([BookMaterial])
- Request
  - book (Book) いつから借りたいのか
  - user (User)
  - fromDate (timestamp)



モデル図
- https://www.dropbox.com/s/ph1hesr7o2fqy47/IMG_0147.JPG?dl=0

