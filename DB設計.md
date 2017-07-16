# DB設計
## user
* id (PRIMARY KEY, UNIQUE)
* password (sha512で暗号化)

## savedata
* id (PRIMARY KEY, UNIQUE)
* user_id
* hp
* at
* df
* money
* item
* PlayerX
* PlayerY
* long_password
* comment (ユーザが任意に入力できるコメント)