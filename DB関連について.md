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
$ heroku run FLASK_APP=receve_api.py flask shell --remote staging
>>> from twitter_receve.koukokuDB.database import db
>>> db.drop_all()
>>> db.create_all()
>>> 
now exiting InteractiveConsole...
```