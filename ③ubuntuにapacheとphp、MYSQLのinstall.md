# 課題内容
②で構築したubuntuにapache2.4とphp7、mysql5.7をinstallして連携する<br>
サーバールートにindex.phpファイルを置き、phpinfoの実行結果を表示する<br>
# 作業内容
## apache、php、MYSQLのinstall
1.キーワード検索「Apache2.4 PHP7 MySQL5.7 ubuntu」を実施し、<br>
　見つけた[参考サイト1](https://www.deep-deep.jp/blog_engineer/archives/4219)<br> 
　のインストール作業を参考にし、<br>
　Ubuntuのターミナルで各パッケージをインストールしました。<br><br>
　・Apache 2.4<br>
　【実行コマンド】<br>
　　*sudo apt-get upgrade*<br>
　　*sudo apt-get install python-software-properties*<br>
　　*sudo apt-add-repository ppa:ondrej/apache2*<br>
　　*sudo apt-get update*<br>
　　*sudo apt-cache policy apache2*<br>
　　*sudo apt-get install apache2*<br>
　　*sudo service apache2 start*<br>
    ※サーバ起動確認として、ブラウザで「http:// VMubuntuのIP」ページをチェックしました。<br>
　　起動していると下記画像のように表示されます。<br>
　　![画像6.21Apache2起動確認](https://user-images.githubusercontent.com/29188699/27413312-837ded50-5735-11e7-98ab-b45947a3cf26.png)<br><br>
　・php<br>
　【実行コマンド】<br>
　　*sudo apt-add-repository ppa:ondrej/php*<br>
　　*sudo apt-get update*<br>
　　*sudo apt-cache policy php*<br>
　　*sudo apt-get -y install php*<br>
　　*sudo apt-get -y install php7-mysql php-gd php-mbstring*<br>
　　*sudo service apache2 restart*<br>
　　*sudo apt-cache search php-\**<br><br>
　・MYSQL<br>
　【実行コマンド】<br>
　　*cd /usr/local/src*<br>
　　*sudo wget http://dev.mysql.com/get/mysql-apt-config_0.7.3-1_all.deb*<br>
　　*sudo dpkg -i mysql-apt-config_0.7.3-1_all.deb*<br>
    　※画面が立ち上がるので、<br>
　　　=====================================<br>
　　　MySQL Server (Currently selected: mysql-5.7)<br>
　　　を選択<br>
　　　↓<br>
　　　Ok<br>
　　　=====================================<br>
　　　と選択しました。<br>
　　*sudo apt-get update*<br>
　　*sudo apt-cache policy mysql-server*<br>
　　*sudo apt-get install mysql-server*<br>
　　*sudo /etc/init.d/mysql start*<br><br>
2.インストール確認として下記コマンドを実行しました。<br><br>
　　【実行コマンド】<br>
　　　*dpkg -l apache2*<br>
　　　*dpkg -l php*<br>
　　　*dpkg -l mysql-server*<br>
## apache、phpの連携
　>>インストール後の設定をどのようにすればApacheとphpが連携するのか<br>
　　わかりませんでした。<Br>
　　佐藤さんのアドバイスを受け、WindowsでWinscpをインストールし、ホストと<br>
　　VMを接続し視覚化することでubuntu内の構造の把握を行い、理解度を深めました。<br>
　　[参考サイト2](http://qiita.com/hal1437/items/a601236d9d3b8f98d097)にあるように、<br>
　　インストールの順番により、ほとんど自動で設定が行われることがわかり解決しました。<br>
　　※Winscp起動画面<br>
![Winscp1](https://user-images.githubusercontent.com/29188699/27413570-2b1cf8de-5737-11e7-8f44-fad24ccb3bea.png)
　　※Winscpログイン後画面<br>
![Winscp2](https://user-images.githubusercontent.com/29188699/27413575-3233cb02-5737-11e7-8f06-2f9bbfe7f366.png)
## php+apache動作確認
1.[参考サイト2](http://qiita.com/hal1437/items/a601236d9d3b8f98d097) を参考にし、/var/www/htmlにphpinfo実行ファイル index.phpを作成しました。<br><br>
　　【実行コマンド】<br>
　　　*sudo vi /var/www/html/index.php*<br>
    ※下記のようにindex.phpを編集しました。<br>
　　　=====================================<br>
　　　\<?php<br>
　　　phpinfo();<br>
　　　?><br>
　　　=====================================<br><br>
2.「http:// VM上UbuntuのIP/index.php」にアクセスし、現在使用しているphpの<br>
　詳細情報を閲覧しました。<br>
![php実行結果](https://user-images.githubusercontent.com/29188699/27413353-c25e433a-5735-11e7-9d10-00bd0f62832c.png)