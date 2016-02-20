Welcome to the mytool wiki!

パッケージのインストール

    #apache
    最初からインストール済
    
    #php
    sudo yum -y install php php-mbstring php-pdo php-gd php-xml
    
    sudo vi /etc/php.ini
    ; expose_php = On
    expose_php = Off
    
    sudo service httpd restart
    
    cd /var/www/html
    適当にphpファイル作って動く事を確認
    
mysqlのインストール

    #インストール
    sudo yum -y install mysql-server
        
    # Error: Nothing to do の場合は、以下実施（そのままmariadb使ってもいい気もするが一応）
    #mariadbアンインストール
    yum list installed | grep maria
    例）mariadb-libs.x86_64              1:5.5.35-3.el7                        @anacond 
    入っていればアンインストール
    sudo yum -y remove mariadb-libs
    # MySQL公式リポジトリファイルをインストール
    sudo yum -y install http://dev.mysql.com/get/mysql-community-release-el7-5.noarch.rpm
    # MySQLインストール
    sudo yum -y install mysql
    sudo yum -y install mysql-devel
    sudo yum -y install mysql-server
    sudo yum -y install mysql-utilities
    sudo yum -y install php-mysql
    
    # mysqlデーモンの起動
    sudo service mysqld start
    
    # 自動起動設定
    sudo chkconfig mysqld on
    
    # DB初期設定（全てyes)
    /usr/bin/mysql_secure_installation

mysqlの設定

    mysql -uroot -p
        
    #本番用DB（環境に応じて）
    create database mytool;
    #開発用DB（環境に応じて）
    create database mytool_dev;
    #テスト用DB（環境に応じて）
    create database mytool_test;
    create user user_mytool identified by 'パスワード';
    
    GRANT ALL PRIVILEGES ON mytool.* TO user_mytool@localhost identified by 'パスワード';
    GRANT ALL PRIVILEGES ON mytool_dev.* TO user_mytool@localhost identified by 'パスワード';
    GRANT ALL PRIVILEGES ON mytool_test.* TO user_mytool@localhost identified by 'パスワード';
    FLUSH PRIVILEGES;

fuelphpのインストール

    curl get.fuelphp.com/oil | sh
 
    sudo mkdir  -p /var/git
    sudo chown 自分 /var/git
    
    #ソースのダウンロード１（自分用）
    cd /var/git 
    git clone git@github.com:tkawai9999/mytool.git
    
    #ソースのダウンロード２（ソースを落としてやる）
    cd ~/
    curl -L -O https://github.com/tkawai9999/mytool/archive/master.zip
    unzip master.zip
    mv mytool-master /var/git/mytool
    
    #ソースのダウンロード３(fork)
    git hub画面でmytoolのリボジトリを表示しforkボタンで自アカウントに複製、後はダウンロード１と同じ
    
    #インストール
    cd /var/git/mytool
    php composer.phar update
    ※git hubのエラーの場合は、githubアカウントがあれば、出力されているURLにアクセス、トークンを発行・設定することで続行可能
    （一度設定すればそのサーバではok。逆に新しい環境だとトークン聞かれるので都度発行が必要そう。トークンは作成時に一度画面出力されるだけでその後確認は不可っぽい）

fuephpの設定

    #Timezone
    cd /var/git/mytool
    vi fuel/core/config/config.php
        'default_timezone'   => 'Asia/Tokyo',

    #書き込み権限
    php oil refine install

    #db環境の設定
    cp fuel/app/config/production/db.php.default fuel/app/config/production/db.php
    cp fuel/app/config/development/db.php.default fuel/app/config/development/db.php
    cp fuel/app/config/test/db.php.default fuel/app/config/test/db.php 
    vi fuel/app/config/production/db.php
    vi fuel/app/config/development/db.php
    vi fuel/app/config/test/db.php
    環境に合わせて値を修正

apache設定

    sudo ln -s /var/git/mytool/public /var/www/html/mytool
    
    sudo vi /etc/httpd/conf.d/mytool.conf
    <Directory "/var/www/html/mytool">
        AllowOverride All
        #SetEnv FUEL_ENV production
    </Directory>
    ※SetEnvは本番の場合にコメントを外す（デフォルトは開発、testは画面を動かさないのでなし）
    
    sudo service httpd restart

DBデータの初期設定

    #テーブル作成(環境に合わせて実行）
    oil refine migrate 
    FUEL_ENV=test oil refine migrate
    FUEL_ENV=production oil refine migrate
    ※could not find driverエラーになった場合は、php-mysqlがちゃんと入っているか確認
    
    #auth系のテーブル作成(環境に合わせて実行。testは不要）
    oil refine migrate --packages=auth
    FUEL_ENV=production oil refine migrate --packages=auth

    #初期データ登録(環境に合わせて実行）
    php oil refine seed
    FUEL_ENV=production oil refine seed
    FUEL_ENV=test php oil refine seed
    ※テストも実行（初期データがないとテストでエラーになるので）

    #ユーザの作成(環境に合わせて実行）
    vi fuel/app/tasks/inituser.php
    作成したいユーザを編集する（group=100は管理者、group=1は一般ユーザ）。
    php oil refine InitUser
    FUEL_ENV=production oil refine InitUser

確認
* phpunit
<pre>
cd /var/git/mytool/
oil test --group=All
</pre>

* 画面
<pre>
http://サーバ/mytool/
</pre>
※could not find driverエラーになった場合は、apache再起動してみる
※画面でCrypto key errorが出た場合は、crypt.phpを作成し画面の内容を以下ファイルに貼り付ける
<pre>
vi fuel/app/config/crypt.php
</pre>