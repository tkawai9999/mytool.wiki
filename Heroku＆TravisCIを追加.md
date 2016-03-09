
# heroku環境設定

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

# herokuへのデプロイ


#heroku用のブランチをきる（以下は例）
git checkout -b heroku_test

#ログインユーザを修正してコミット（パスワードは記載しないこと）
vi fuel/app/tasks/inituser.php
→作成したいユーザを編集する（group=100は管理者、group=1は一般ユーザ）。

vi .gitignore　＝＞これは「いらないかも）
#/composer.lock


#herokuの環境設定
heroku config:set FUEL_ENV=staging
heroku config →確認

#herokuアプリ作成
heroku create

#cleardbを作成
heroku addons:add cleardb:ignite
heroku config

#アプリをデプロイ
git push heroku heroku_test:master

#clerDBにテーブル等作成
heroku run "php oil refine migrate"
heroku run "php oil refine migrate --packages=auth"
heroku run "php oil refine seed"
heroku run "php oil refine InitUser"


#表示確認
https://stark-inlet-12863.herokuapp.com/

#herokuログ確認
heroku logs



