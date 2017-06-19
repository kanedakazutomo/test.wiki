## ③ubuntuにapacheとphp、MYSQLのinstall
### apache、php、MYSQLのinstall
・参考サイト(https://www.deep-deep.jp/blog_engineer/archives/4275) のインストール作業を参考に<br>
　apt-get update→apt-get installコマンドで各パッケージをインストール<br>
  ＞参考サイトの設定については行えなかったが、その後必要ないことが発覚
### apache、phpの連携
　＞インストール後の設定をどのようにすればApacheとphpが連携するのかわからず、時間を費やしてしまい、<br>
　　アドバイスを受けWinscpをインストールし、ubuntu内の構造の把握を行い、理解度を深めた
    キーワード検索を行い、参考サイト(http://qiita.com/hal1437/items/a601236d9d3b8f98d097) にあるように、<br>
　　インストールの順番により、ほとんど自動で設定が行われることがわかり解決
### php+apache動作確認
・参考サイト(http://qiita.com/hal1437/items/a601236d9d3b8f98d097) を参考に、/var/www/htmlにphpinfo実行ファイルを作成<br>
・http://VM上UbuntuのIP/phpinfo実行ファイル名 にアクセス。現在使用しているphpの詳細情報を閲覧