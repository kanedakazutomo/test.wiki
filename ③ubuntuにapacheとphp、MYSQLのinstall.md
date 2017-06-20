# 課題内容
②で構築したubuntuにapache2.4とphp7、mysql5.7をinstallして連携する<br>
サーバールートにindex.phpファイルを置き、phpinfoの実行結果を表示する<br>
# 作業内容
## apache、php、MYSQLのinstall
1.キーワード検索「Apache2.4 PHP7 MySQL5.7 ubuntu」を実施し、見つけた[参考サイト1](https://www.deep-deep.jp/blog_engineer/archives/4219)<br> 
　のインストール作業を参考にし、Ubuntuのターミナルで各パッケージをインストールしました。<br>
　・Apache 2.4
　【実行コマンド】<br>
　　*sudo apt-get upgrade*<br>
　　*sudo apt-get install python-software-properties*<br>
　　*sudo apt-add-repository ppa:ondrej/apache2*<br>
　　*sudo apt-get update*<br>
　　*sudo apt-cache policy apache2*<br>
　　*sudo apt-get install apache2*<br>
　　sudo service apache2 start*<br>
　php
　【実行コマンド】<br>
　　*sudo apt-add-repository ppa:ondrej/php*<br>
　　*sudo apt-get update*<br>
　　*sudo apt-cache policy php7.0*<br>
　　*sudo apt-get -y install php7.0*<br>
　　*sudo apt-cache policy apache2*<br>
　　*sudo apt-get install apache2*<br>
　　sudo service apache2 start*<br>
  ＞参考サイト1の設定については行えなかったが、その後必要ないことが発覚
## apache、phpの連携
　＞インストール後の設定をどのようにすればApacheとphpが連携するのかわからず、<Br>
　　時間を費やしてしまい、アドバイスを受けWinscpをインストールし、ubuntu内の<br>
　　構造の把握を行い、理解度を深めた<br>
　　キーワード検索を行い、[参考サイト2](http://qiita.com/hal1437/items/a601236d9d3b8f98d097)にあるように、<br>
　　インストールの順番により、ほとんど自動で設定が行われることがわかり解決
## php+apache動作確認
・[参考サイト2](http://qiita.com/hal1437/items/a601236d9d3b8f98d097) を参考に、<br>
　/var/www/htmlにphpinfo実行ファイルを作成<br>
・http://VM上UbuntuのIP/phpinfo実行ファイル名 にアクセス。現在使用しているphpの詳細情報を閲覧