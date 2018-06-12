## heroku(本番環境:heroku ステージング環境:staging)
### 本番環境:heroku
- issuが完了した時のみマージ
- 動かし続け公開することが前提
```rb:マージコマンド
# マージ
$ git checkout master
$ git merge issues-00 
$ git push
```
### ステージング環境:staging
- 作業ブランチで動作を確認したい時にその都度アップ
- 確認したいときのみ動かし公開しないことが前提
```rb:プッシュコマンド
# ステージングにアップ
$ git push staging issues-00:master --force
```

### 環境変数の入れ方
```rb:
# 本番環境
$ heroku config:set NANTOKA="nantoka" --remote heroku
# ステージング
$ heroku config:set NANTOKA="nantoka" --remote staging
```


### 参考サイト
- [Herokuでステージング環境をブランチを切って作成する](http://kayakuguri.github.io/blog/2014/07/02/heroku-staging/)