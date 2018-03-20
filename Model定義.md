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
  - createdAt (timestamp)
- User
  - email
  - Reviews ([Review])
  - bookMaterials ([BookMaterial])
- Request
  - book (Book) いつから借りたいのか
  - user (User)
  - fromWhen (timestamp)
  - createdAt (timestamp)



モデル図
- https://www.dropbox.com/s/ph1hesr7o2fqy47/IMG_0147.JPG?dl=0

