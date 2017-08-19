# DB設計
## user
* id (PRIMARY KEY, UNIQUE) : varchar(128)
* password (sha512で暗号化) :  varchar(128)
* login_count (ログイン回数) : int
* last_login (最終ログイン時刻) : datatime
* token (ワンタイムトークン) : varchar(512)

## savedata
* id (PRIMARY KEY, UNIQUE) : int
* user_id (foreign key) : varchar(128)
* wwa_id : varchar(128)
* hp : int 
* at : int
* df : int
* money : int
* player_x : int
* player_y : int
* long_password : text
* save_time (最終セーブ時刻) : datatime
* comment (ユーザが任意に入力できるコメント) : string

## itembox
* id(PRIMARY KEY, UNIQUE) : int
* savedata_id (foreign key) : int
* item_id : int
