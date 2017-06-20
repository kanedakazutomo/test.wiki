## apache、php、MYSQLのinstall
・[参考サイト1](https://www.deep-deep.jp/blog_engineer/archives/4275)<br> 
　のインストール作業を参考にapt-get update→apt-get installコマンドで<br>
　各パッケージをインストール<br>
　【実行コマンド】<br>
　　*sudo apt-get install ssh*<br>
　　*sudo apt-get install openssh-server*<br>
　　*ifconfig*<br>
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