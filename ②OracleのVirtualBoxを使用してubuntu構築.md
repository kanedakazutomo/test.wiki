## VirtualBoxのダウンロード
1.[ダウンロードページ](http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html?ssSourceSiteId=otnjp) より、「Oracle VM VirtualBox Base Packages」の「 Windows Installer」を<br>
　選択しVirtualBox5.1.22.をダウンロードしました。<br>
　>>ダウンロードの際に、どのパッケージをダウンロードすべきか判断できませんでしたが、<br>
　　佐藤さんにアドバイスをもらい、解決しました。<br>
・[参考サイト](https://eng-entrance.com/virtualbox-install)を参考に操作を進め、VirtualBoxをインストールしました。
## Ubuntuのダウンロード
・Ubuntuの公式サイトから[isoファイル 64bit版](https://www.ubuntu.com/download/desktop) をダウンロードしました。
## VMの作成
・[参考サイト](http://sicklylife.hatenablog.com/entry/2016/11/28/210512) を参考に操作を進め、VirtualBox上で各設定を行いました。<br>
　>>操作に従いVMを作成しましたが、Ubuntuが起動しませんでした。。ダウンロードしたisoファイルのサイズを確認すると<br>
　　ダウンロード自体が失敗していることが発覚し、再度ダウンロードを実施し解決しました。
## ネットワーク設定
・VMの設定で二つのネットワークアダプターを有効化(NAT、ホストオンリー)<br>
　＞プロミスキャスモードの設定を行っておらず接続がうまくいかなかったが、<br>
　　slackを通じアドバイスを受け解決<br>
・VirtualBox上の環境設定にて、ホストオンリーネットワークの設定を行った<br> 
　[参考サイト](http://iwamocchan11.hatenadiary.jp/entry/2015/08/05/224915) <br>
　を参考に操作を進めた<br>
　＞ホストオンリーネットワークの作成が行われておらず接続がうまくいかなかったが、<br>
　　上記と同様にslackを通じアドバイスを受け解決
## VM上UbuntuにWindows側のTeratermでログイン
・VM上Ubuntuを起動<br>
・Ctrl + Alt + T でターミナルを起動<br>
・[参考サイト](http://qiita.com/a_k0406/items/660e686285ead5ac93f4) <br>
　を参考にubuntuにSSHをインストールし接続できるようにした<br>
・ifconfigコマンドで得たVM上ubuntuのIPアドレスを使いWindows側のteratermと接続
## /usr/localにaaaa.txtの作成
・UbuntuにTeratermでログイン後、 mkdirコマンドでディレクトリ作成<br>
・sudo touch aaaa.txtでファイル作成