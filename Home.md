# 新人教育スプリント１まとめ
## ①githubアカウントの構築と2段階認証の設定
### githubアカウントの構築
・参考サイト(https://techacademy.jp/magazine/6235) を参考にgithubにアカウントを作成<br>
### 2段階認証の設定
・キーワード検索「winauth 使い方」を行い、参考サイト(http://dev.classmethod.jp/cloud/aws/winauth/) を参考にWinAuth-3.5.1をダウ<br>　ンロード、「WinAuth.exe」を実行し、「Authenticator」を選択、6桁のワンタイムパスワードを獲得<br>
・キーワード検索「github 二段階認証」を行い、参考サイト(http://qiita.com/katsukii/items/9773e9cfea7d929fcf9c) を参考にGithub設定<br>　画面で「Set up using an app」を選択し、6桁のパスワードを入力<br>
　※ワンタイムパスワードは時間で変化するため最新のものを使用すよう気をつける必要あり<br>
・Githubアカウント画面で右上アイコンから「Settings」を選択、「Security」でTwo-factor authenticationのstatusがonであることを確認
### slackへのアクセス
・キーワード検索「slack」を行い、アカウントを作成<br>
・メールアドレスを佐藤さんに送付し、招待を受けログイン
## ②OracleのVirtualBoxを使用してubuntu構築
### VirtualBoxのダウンロード
・ダウンロードページ(http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html?ssSourceSiteId=otnjp)<br>　より、「Oracle VM VirtualBox Base Packages」の「 Windows Installer」を選択しVirtualBox5.1.22.をダウンロード<br>
　＞ダウンロードの際、どのタイプを選択すべきか判断がつかず、佐藤さんにアドバイスをもらい解決<br>
　参考サイト(https://eng-entrance.com/virtualbox-install) を参考に操作を進め、インストール
### Ubuntuのダウンロード
・Ubuntuの公式サイトからisoファイル 64bit版(https://www.ubuntu.com/download/desktop) をダウンロード
### VMの作成
・参考サイト(http://sicklylife.hatenablog.com/entry/2016/11/28/210512) を参考に操作を進め、VirtualBox上で各設定を行った<br>
　＞操作に従いVMを作成したが、Ubuntuが起動しない問題が発生しファイルサイズを確認<br>
　　ダウンロード自体が失敗していることが発覚し、再度ダウンロードし解決
### ネットワーク設定
・VMの設定で二つのネットワークアダプターを有効化(NAT、ホストオンリー)<br>
  ＞プロミスキャスモードの設定を行っておらず接続がうまくいかなかったが、slackを通じアドバイスを受け解決<br>
・VirtualBox上の環境設定にて、ホストオンリーネットワークの設定を行った<br> 
　参考サイト(http://iwamocchan11.hatenadiary.jp/entry/2015/08/05/224915) を参考に操作を進めた
　＞ホストオンリーネットワークの作成が行われておらず接続がうまくいかなかったが、上記と同様にslackを通じアドバイスを受け解決
### VM上UbuntuにWindows側のTeratermでログイン
・VM上Ubuntuを起動<br>
・Ctrl + Alt + T でターミナルを起動<br>
・参考サイト(http://qiita.com/a_k0406/items/660e686285ead5ac93f4) を参考にubuntuにSSHをインストールし接続できるようにした<br>
・ifconfigコマンドで得たVM上ubuntuのIPアドレスを使いWindows側のteratermと接続
### /usr/localにaaaa.txtの作成
・UbuntuにTeratermでログイン後、 mkdirコマンドでディレクトリ作成<br>
・sudo touch aaaa.txtでファイル作成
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
## ④mysqlとの連携
### phpとmysqlの連携確認
・phpinfoの実行結果によりphpとmysqlが連携しているのかを確認<br>
　phpとmysqlが連携されている場合、phpinfo実行結果にmysqlライブラリが表示される<br>
　phpとmysqlが連携されていない場合、php.iniを編集し連携させる
### phpmyadminのダウンロード
・wgetコマンドで、WebサイトからphpMyAdmin-4.7.1-all-languages.tar.gzをダウンロード<br>
　＞ダウンロード後ファイルをsudo tar zxvf コマンドで解凍しようとしたができなかったため断念(後に原因発覚)<br>
　※エラーメッセージ<br>
　　gzip: stdin: not in gzip format
　　tar: Child returned status 1
　　tar: Error is not recoverable: exiting now
　　そもそもダウンロードに失敗していたため、解凍できず
　　原因：wgetコマンド指定時のURLに誤りがあったため
・apt-get update→apt-get installコマンドでphpadminをダウンロード
・ダウンロード後phpadminディレクトリをmv -v work/ phpadmin/ wwwで移動<br>
###apache+phpmyadminの設定
・参考サイト(http://zaka-think.com/linux/ubuntu/ubuntu%E3%81%A7phpmyadmin%E3%82%92%E5%B0%8E%E5%85%A5%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95/) を参考にし、<br>　sudo ln -s /etc/phpmyadmin/apache.conf /etc/apache2/conf-enabled/phpmyadmin.conf を行い二つの設定ファイルをシンボリックリンクでつなげた
### phpmyadminログイン
・http://VM上UbuntuのIP/phpmyadminページでrootでログイン
## ⑤自分のアカウントに新規リポジトリを構築して、③で作成した<br>　index.phpをmasterに登録する
## ⑥ブランチを切って、index.phpの中身を編集
## ⑦Pullrequestを出して、変更内容を確認しマージする