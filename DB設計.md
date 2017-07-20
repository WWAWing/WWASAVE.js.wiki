# DB設計
## user
* id (PRIMARY KEY, UNIQUE)
* password (sha512で暗号化)
* login_count (ログイン回数)
* last_login (最終ログイン時刻)
* token (ワンタイムトークン)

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