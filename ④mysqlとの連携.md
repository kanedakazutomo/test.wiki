# 課題内容
③でインストールしたphpとmysqlを連携し、phpでmysqlが動かせる環境を構築する<br>
連携確認の為、phpmyadminをinstallして設定する
# 作業内容
## phpとmysqlの連携確認
1.phpinfoの実行結果によりphpとmysqlが連携しているのかを確認しました。<br>
　phpとmysqlが連携されている場合、phpinfo実行結果にmysqlライブラリが表示されます。<br>
　[画像phpinfo実行結果]
　phpとmysqlが連携されていない場合、php.iniを編集し連携させます。
## phpmyadminのダウンロード
1.teratermからVMにログインし、[Webサイト](http://www.phpmyadmin.net/phpMyAdmin-4.7.1-all-languages.tar.gz)から<br>
　phpMyAdmin-4.7.1-all-languages.tar.gzをダウンロードしようとしました。<br>

　>>ダウンロード後ファイルを tar zxvf コマンドで解凍しようとしましたが、<br>
　　できませんでした。下記エラーメッセージからダウンロードが失敗していることが<br>
　　わかりました。原因はwgetコマンド指定時のURLに誤りがあったためでした。<br>
　※エラーメッセージ<br>
　　gzip: stdin: not in gzip format<br>
　　tar: Child returned status 1<br>
　　tar: Error is not recoverable: exiting now<br>
2.apt-get update→apt-get installコマンドでphpadminをダウンロード<br>
・ダウンロード後phpadminディレクトリをmv -v work/ phpadmin/ wwwで移動させた
## apache+phpadminの設定
・[参考サイト1](http://zaka-think.com/linux/ubuntu/ubuntu%E3%81%A7phpmyadmin%E3%82%92%E5%B0%8E%E5%85%A5%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95/)
を参考にし二つの設定ファイルをシンボリックリンクでつなげました。<br>
・「http:// VM上UbuntuのIP/phpmyadmin」 にアクセスし、rootでログインしました。