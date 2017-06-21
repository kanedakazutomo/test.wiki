# 課題内容
③でインストールしたphpとmysqlを連携し、phpでmysqlが動かせる環境を構築する<br>
連携確認の為、phpmyadminをinstallして設定する
# 作業内容
## phpとmysqlの連携確認
1.phpinfoの実行結果によりphpとmysqlが連携しているのかを確認しました。<br>
　phpとmysqlが連携されている場合、phpinfo実行結果にmysqlライブラリが表示される<br>
　[画像phpinfo実行結果]
　phpとmysqlが連携されていない場合、php.iniを編集し連携させる
## phpmyadminのダウンロード
1.teratermからVMにログインし、Webサイトから<br>
　phpMyAdmin-4.7.1-all-languages.tar.gzをダウンロード<br>
　>>ダウンロード後ファイルをsudo tar zxvf コマンドで解凍しようとしたができなかったため断念(後に原因発覚)<br>
　※エラーメッセージ<br>
　　gzip: stdin: not in gzip format<br>
　　tar: Child returned status 1<br>
　　tar: Error is not recoverable: exiting now<br>
　　そもそもダウンロードに失敗していたため、解凍できず<br>
　　原因：wgetコマンド指定時のURLに誤りがあったため<br>
・apt-get update→apt-get installコマンドでphpadminをダウンロード<br>
・ダウンロード後phpadminディレクトリをmv -v work/ phpadmin/ wwwで移動させた
## apache+phpadminの設定
・参考サイト<br><http://zaka-think.com/linux/ubuntu/ubuntu%E3%81%A7phpmyadmin%E3%82%92%E5%B0%8E%E5%85%A5%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95/> <br>
　を参考にし二つの設定ファイルをシンボリックリンクでつなげた<br>
・http://VM上UbuntuのIP/phpmyadmin にアクセスし、rootでログイン