# URL設計
----
## 欲しい機能
* ユーザの新規登録(POST)
* ログイン(POST)
* ログアウト(POST)
* セーブデータの登録SAVE(POST)
* セーブデータの取得(GET)
* セーブデータの削除(DELETE)

## /user_reg/
* ユーザの新規登録
* POST
* Request-Body
```
{id:string, password:string}
```
passwordはsha512で暗号化してDBに保存する。  
IDが重複してたら400を返す。  

## /login/
* ユーザログイン
* POST
* Request-Body
```
{id:string, password:string}
```
ログイン成功したらワンタイムトークンを生成してDBに保温
ワンタイムトークンをユーザに返す。
* Response-Body
```
{id:string, token:string}
```

## /logout/
* ユーザログアウト
* POST
* ワンタイムトークンの更新
* Request-body
```
{id:stintg, token:string}
```
* Response-body
```
{id:int, message:string}
```
## /save_list_get/
* 該当ユーザのセーブリストの取得(GET)
* GET

## /save_get/
* セーブデータの取得(GET)
* GET

## /seve_reg/
* セーブデータの登録(POST)
* POST

## /seve_del/
* セーブデータの削除(DELETE)
* DELETE

## /user_del/
* ユーザデータの削除(DELETE)
* DELETE