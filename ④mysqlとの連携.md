# 課題内容
③でインストールしたphpとmysqlを連携し、phpでmysqlが動かせる環境を構築する<br>
連携確認の為、phpmyadminをinstallして設定する
# 作業内容
## phpとmysqlの連携確認
1.③のphpinfoの実行結果によりphpとmysqlが連携していることを確認しました。<br>
　phpとmysqlが連携されている場合、<br>
　phpinfo実行結果にmysqlのライブラリが下記のように表示されます。<br>
　![mysql-phpinfor](https://user-images.githubusercontent.com/29188699/27413748-4cdf6fc8-5738-11e7-8886-185a815f8e9a.png)<br><br>
　※phpとmysqlが連携されていない場合、<br>
　　php.iniを編集し連携させます。
## phpmyadminのダウンロード
1.teratermからVMにログインし、[Webサイト](http://www.phpmyadmin.net/phpMyAdmin-4.7.1-all-languages.tar.gz)から<br>
　phpMyAdmin-4.7.1-all-languages.tar.gzをダウンロードしようとしました。<br><br>
　【実行コマンド】<br>
　　*cd /var/www/*<br>
　　*sudo wget http://www.phpmyadmin.net/phpMyAdmin-4.7.1-all-languages.tar.gz*<br>
　　*sudo tar zxvf phpMyAdmin-4.7.1-all-languages.tar.gz*<br><br>
　>>ダウンロード後ファイルを tar zxvf コマンドで解凍しようとしましたが、<br>
　　できませんでした。下記エラーメッセージからダウンロードが失敗していることが<br>
　　わかりました。原因はwgetコマンド時の指定URLに誤りがあったためでした。<br>
　　正しくは下記URLでした。<br>
　　https://files.phpmyadmin.net/phpMyAdmin/4.7.1/phpMyAdmin-4.7.1-all-languages.tar.gz<br><br>
　※エラーメッセージ<br>
　　gzip: stdin: not in gzip format<br>
　　tar: Child returned status 1<br>
　　tar: Error is not recoverable: exiting now<br><br>
2.キーワード検索「ubuntu phpmyadmin インストール」を実施し、見つけた[参考サイト1](https://www.server-world.info/query?os=Ubuntu_14.04&p=mysql&f=2)<br>
　を参考にしphpmyadminをダウンロードしました。<br><br>
　【実行コマンド】<br>
　　*sudo apt-get install phpmyadmin*<br>
　　*sudo /etc/init.d/apache2 restart*<br>
## apache+phpadminの設定
1.[参考サイト2](http://zaka-think.com/linux/ubuntu/ubuntu%E3%81%A7phpmyadmin%E3%82%92%E5%B0%8E%E5%85%A5%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95/)
を参考にし二つの設定ファイルをシンボリックリンクでつなげました。<br><br>
　【実行コマンド】<br>
　　*sudo ln -s /etc/phpmyadmin/apache.conf /etc/apache2/conf-enabled/phpmyadmin.conf*<br>
　　*sudo /etc/init.d/apache2 reload*<br><br>
2.「http:// VM上UbuntuのIP/phpmyadmin」 にアクセスし、rootでログインしました。<br>
　※パスワードはmysqlインストール時に設定したものと一致します。<br>
　![画像phpmyadminログイン後画面](https://user-images.githubusercontent.com/29188699/27413764-655b585a-5738-11e7-823f-a66eb0fc0919.png)