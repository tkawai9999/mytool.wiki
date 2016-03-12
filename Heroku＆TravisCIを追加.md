
## heroku環境設定

* サインアップ
https://www.heroku.com/ にアクセスし、sign up for freeボタン押す
名前やメールアドレスなど必要な情報を指定して登録
Manage-accountのBillingを設定しクレジット情報を登録
（アドオン利用の場合は無料利用でもクレジット登録が必要）

* toolbeltのインストール
https://devcenter.heroku.com/start
でphp-setupを選択し、standalone版のtoolbeltダウンロードをクリック
（今回はcentosにインストールするので、standalone)
画面に以下URLが出たので、コマンドで実行する
<pre>
wget -qO- https://toolbelt.heroku.com/install.sh | sh
echo 'export PATH="/usr/local/heroku/bin:$PATH"' >> ~/.bash_profile
exec $SHELL -l
</pre>

* 必要なパッケージのインストール
<pre>
sudo yum -y install git gcc openssl-devel readline-devel zlib-devel
</pre>

* ruby のインストール
<pre>
# 準備
git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile
echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
exec $SHELL -l
# renvのインストール（rubyが必要なので。renvはrubyのバージョン管理までしてくれるツール）
git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
rbenv install --list
バージョンリストがでるので、最新のrubyをインストール
rbenv install -v 2.3.0
# rubyの設定
rbenv rehash
rbenv versions
rbenv global 2.3.0  #最新版に設定
</pre>

* 鍵の設定
公開鍵、秘密鍵をサーバの~/.sshに配置し、公開鍵をherokuに登録
<pre>
cd .ssh
heroku keys:add id_rsa.pub
</pre>

* herokuコマンドが利用できるか確認
<pre>
heroku
heroku version
</pre>

## herokuへのデプロイ

前提：[[MyToolセットアップ]]で動く環境がある事

<pre>
# heroku用のブランチをきる
git checkout -b heroku_try

# ログインユーザを修正してコミット（パスワードは記載しないこと）
vi fuel/app/tasks/inituser.php
→作成したいユーザを編集する（group=100は管理者、group=1は一般ユーザ）。

vi .gitignore
#/composer.lock

# コミット

# herokuアプリ作成
heroku create
→表示されるアプリ名などの情報はおさえておく

#cleardbを作成
heroku addons:add cleardb:ignite

# herokuの環境設定
heroku config:set FUEL_ENV=staging
heroku config →確認


#アプリをデプロイ
git push heroku heroku_try:master


#clerDBにテーブル等作成
heroku run "php oil refine migrate"
heroku run "php oil refine migrate --packages=auth"
heroku run "php oil refine seed"
heroku run "php oil refine InitUser"

#表示確認
https://アプリ/

</pre>

## travisCI準備

* アカウントの作成(要GitHubアカウント）
https://travis-ci.org/
でAuthorize application

* Travis CIへのリポジトリ登録
TravisCI画面のaccountsで、対象のリポジトリを指定する


## travisCIでテスト

<pre>
# travis.ymlの修正
vi .travis.yml
mailaddressの部分を自分のアドレスに変更

# DB接続部分の修正
vi fuel/app/config/test/db.php
→userはroot,パスワード未指定に変更

vi .gitignore
#fuel/app/config/test/db.php　→コメントアウト

vi fuel/app/tests/model/todo.php
→saveData_ng1のテストをコメントアウト（travisCIのDBだと結果が異なるため）

# 修正をコミット

# git hubにpush
git push origin heroku_try

# 結果確認
TravisCI画面でテストの状況、結果確認が可能。また指定アドレスにメールも飛ぶ
</pre>

## travisCIでテスト後にherokuにpush

* heroku APIトークンの取得
heroku auth:token
を実行、APIトークンが出力されるので控えておく

* 修正
<pre>
vi .travis.yaml
以下追加し、git にpush
deploy:
  provider: heroku
  api_key:
    secure: 上記APIトークン
  app: アプリ名
  on:
    branch: heroku_try  ← 対象のbranchを指定 
</pre>

* gitにpush(deployしない場合ネスト空白が必要かも（git hubのwikiだと消えているので）
<pre>
git push origin heroku_try
</pre>