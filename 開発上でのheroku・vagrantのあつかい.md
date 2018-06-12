開発を複数人で統一して行うこと、開発環境(mac/windows)と本番環境(ubuntu/sentOS)で差が出ないようにすること、の２つの条件を満たすため開発環境を定義する

## vagrant(開発環境:ubuntu16.04)
- 仮想環境上で開発を行いmacユーザでもwindowsユーザでも同じOS・同じパッケージで開発できる
- 初期設定は[開発はじめの設定](https://github.com/Tsuyoposon/Koukoku-project/wiki/開発はじめの設定について)に書いてある
### 新しくパッケージをインストールするときの手順
- パッケージインストール
- ```provisions/provision_root.sh``` にインストールコマンドを書く
- 皆に伝え```vagrant provision```を行わせる
### pipでライブラリを入れる時
```rb
# pip で何かをいれる
$ pip install なんとか

# ライブラリ一覧を作成
$ pip freeze > requirements.txt
```
皆に伝え ```vagrant provision``` を行わせる
### 環境変数の入れ方
```rb
# 環境変数一覧・確認
$ export -p
$ export -p | grep なんとか

# 環境変数を加える
$ export TEST="hoge"

# 指定変数を削除
$ export -n なんとか
```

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