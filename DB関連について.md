## 管理方法
flask_sqlalchemyを利用してmysqlでもpostgreでも使えるようにする  
migrateはflask_migrateを利用する

### DBのテーブルの生成方法
```rb
# migrateを行うためのファイルを自動生成(既に適用)
$ FLASK_APP=receve_api.py flask db init

# モデル(テーブル)内容に沿ってmigrateファイルを生成
$ FLASK_APP=receve_api.py flask db migrate
# migrateファイルに沿ってテーブルを変更
$ FLASK_APP=receve_api.py flask db upgrade
```

### migrate:resetがしたい時
flask_migrateにはmigrate:resetのようなコマンドが無いので  
- DBを削除→DBを生成
- upgradeし直す

でDBのresetを行う
```rb
# DBを削除
$ mysql -u root -p -e "drop database DB"

# DBを生成
$ mysql -u root -p -e "create database DB"

# migrateファイルに沿ってテーブルを変更
$ FLASK_APP=receve_api.py flask db upgrade
```

### vagrant 
- ローカルにmysql

### wercker 
- 別のコンテナにmysql
### heroku
-  アドオンを入れて自動生成されたpostgre
```
Tsuyoposon:Koukoku-project tsuyoshi$ heroku run FLASK_APP=receve_api.py flask shell --remote staging
 ▸    heroku-cli: update available from 6.13.5 to 6.99.0-ec9edad
Running FLASK_APP=receve_api.py flask shell on ⬢ koukoku-project-develop... up, run.6193 (Free)
Python 3.6.5 (default, May  4 2018, 18:15:35) 
[GCC 5.4.0 20160609] on linux
App: receve_api [production]
Instance: /app/instance
>>> from twitter_receve.koukokuDB.database import db
>>> db.drop_all()
>>> db.create_all()
>>> 
now exiting InteractiveConsole...
```