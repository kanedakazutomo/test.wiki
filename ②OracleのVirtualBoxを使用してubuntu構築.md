## VirtualBoxのダウンロード
1.[ダウンロードページ](http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html?ssSourceSiteId=otnjp) より、「Oracle VM VirtualBox Base Packages」の「 Windows Installer」を<br>
　選択しVirtualBox5.1.22.をダウンロードしました。<br>
　>>ダウンロードの際に、どのパッケージをダウンロードすべきか判断できませんでしたが、<br>
　　佐藤さんにアドバイスをもらい、解決しました。<br>
2.[参考サイト1](https://eng-entrance.com/virtualbox-install)を参考に操作を進め、VirtualBoxをインストールしました。
## Ubuntuのダウンロード
1.Ubuntuの公式サイトから[isoファイル 64bit版](https://www.ubuntu.com/download/desktop) をダウンロードしました。
## VMの作成
1.[参考サイト2](http://sicklylife.hatenablog.com/entry/2016/11/28/210512) を参考に操作を進め、VirtualBox上での設定を実施しました。<br>
　【設定内容】<br>
　　a.VMの名前　→　他のVMと区別できれば、どのようなものでも構いません<br>
　　b.OSタイプとバージョン　→　「タイプ：Linux」、「バージョン：Ubuntu 64bit」を選択しました。<br>
　　c.メモリーサイズ　→　「2048 MB」に設定しました。<br>
　　d.ハードディスク　→　「仮想ハードディスクを追加しない」を選択しました。<br>
2.上記設定後、VM上設定画面で「作成」を選択し、VMを作成しました。<br>
## VMにUbuntuをインストール
1.Ubuntuインストールのために、作成後VMの設定を参考サイト2を参考にし実施しました。<br>
　【設定内容】<br>
　　a.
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