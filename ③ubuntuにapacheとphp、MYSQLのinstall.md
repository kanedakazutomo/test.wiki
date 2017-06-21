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
　　[画像6.21Apache2起動確認]<br><br>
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
　　VMを接続しubuntu内の構造の把握を行い、理解度を深めました。<br>
　　[参考サイト2](http://qiita.com/hal1437/items/a601236d9d3b8f98d097)にあるように、<br>
　　インストールの順番により、ほとんど自動で設定が行われることがわかり解決しました。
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
https://github.com/kanedakazutomo/test/blob/sample002/2017%206%E6%9C%88%E7%A0%94%E4%BF%AE%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%E7%94%BB%E5%83%8F/6.13phpinfo%E5%AE%9F%E8%A1%8C%E7%B5%90%E6%9E%9C1.png