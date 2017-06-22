# 課題内容
OracleのVirtualBoxをダウンロードしてきてローカルにubuntuをインストールする<br>
出来上がったubuntuにwindows側のTeratermでログインし、<br>
/usr/local<br>
直下に0バイトのaaaa.txtというファイルを作成する<br>
# 作業内容
## VirtualBoxのダウンロード
1.[ダウンロードページ](http://www.oracle.com/technetwork/server-storage/virtualbox/downloads/index.html?ssSourceSiteId=otnjp) より、「Oracle VM VirtualBox Base Packages」の「 Windows Installer」を<br>
　選択しVirtualBox5.1.22.をダウンロードしました。<br>
　>>ダウンロードの際に、どのパッケージをダウンロードすべきか判断できませんでしたが、<br>
　　佐藤さんにアドバイスをもらい、解決しました。<br><br>
![VirtualBoxダウンロード](https://user-images.githubusercontent.com/29188699/27412396-3b9bbc8e-572f-11e7-9e37-4b1cbf9a8376.png)
2.[参考サイト1](https://eng-entrance.com/virtualbox-install)を参考に操作を進め、VirtualBoxをインストールしました。
## Ubuntuのダウンロード
1.Ubuntuの公式サイトから[isoファイル 64bit版](https://www.ubuntu.com/download/desktop) をダウンロードしました。
## VMの作成
1.[参考サイト2](http://sicklylife.hatenablog.com/entry/2016/11/28/210512) を参考に操作を進め、VirtualBox上での設定を実施しました。<br><br>
　【設定内容】<br>
　　・VMの作成<br>
　　　a.VMの名前　→　他のVMと区別できれば、どのようなものでも構いません。<br>
　　　b.OSタイプとバージョン　→　「タイプ：Linux」<br>
　　　　　　　　　　　　　　　　 「バージョン：Ubuntu 64bit」を選択しました。<br>
　　　c.メモリーサイズ　→　「2048 MB」に設定しました。<br>
　　　d.ハードディスク　→　「仮想ハードディスクを追加しない」を選択しました。<br><br>
2.上記設定後、VM上設定画面で「作成」を選択し、VMを作成しました。<br>
## VMにUbuntuをインストール
1.Ubuntuインストールのために、作成後VMの設定を[参考サイト2](http://sicklylife.hatenablog.com/entry/2016/11/28/210512)を参考にし実施しました。<br>
　VirtualBox上で、作成したVMを選択し、設定画面を開き下記設定を実施しました。<br><br>
　【設定内容】<br>
　　・仮想ハードディスクドライブの追加<br>
　　　a.ハードディスクのファイルタイプ　→　「VDI」を選択しました。<br>
　　　b.物理ハードディスクにあるストレージ　→　「可変サイズ」を選択しました。<br>
　　　c.ファイルの場所とサイズ　→　場所は任意の場所で構いません。<br>
　　　　　　　　　　　　　　　　 　サイズ「20.00 GB」に変更しました。<br><br>
　　・仮想光学ドライブを追加<br>
　　　a.コントローラー:IDE　→　ダウンロードしたUbuntuのisoファイルを追加しました。<br><br>
2.VirtualBox上で、作成したVMを選択し、起動させインストールを実施しました。<br>
　>>Ubuntuが起動しませんでした。ダウンロードしたisoファイルのサイズを確認すると<br>
　　ダウンロード成功時よりファイルサイズが小さく、ダウンロード自体が失敗している<br>
　　ことが発覚し、再度ダウンロードを実施し解決しました。<br>
## ネットワーク設定
　>>プロミスキャスモードの設定、ホストオンリーネットワークの作成が行われておらず<br>
　　TeratermとのSSH接続がうまくいきませんでした。<br>
　　slackを通じアドバイスを受け、[参考サイト3](http://iwamocchan11.hatenadiary.jp/entry/2015/08/05/224915)を参考にし解決しました。<br>
　　接続できない原因を調べる際にはWindows上でコマンドプロンプトを使い、VMネットワーク<br>
　　IPアドレス二つに対しpingコマンドでping疎通確認を行いました。<br><br>
1.VirtualBox上で、作成したVMを選択し、設定画面を開き、<br>
　[参考サイト3](http://iwamocchan11.hatenadiary.jp/entry/2015/08/05/224915)を参考にし、下記設定を実施しました。<br><br>
　【設定内容】<br>
　　・二つのネットワークアダプターを有効化(NAT、ホストオンリーアダプター)<br>
　　　○NAT<br>
　　　a.アダプタータイプ　→　「準仮想化ネットワーク」を選択しました。<br>
　　　b.プロミスキャスモード　→　「全て許可」を選択しました。<br>
　　　○ホストオンリーアダプター<br>
　　　a.アダプタータイプ　→　「準仮想化ネットワーク」を選択しました。<br>
　　　b.プロミスキャスモード　→　「全て許可」を選択しました。<br><br>
2.VirtualBox上の環境設定にて、[参考サイト3](http://iwamocchan11.hatenadiary.jp/entry/2015/08/05/224915)を参考にし、<br>
　ホストオンリーネットワークの設定を実施しました。<br> <br>
　【設定内容】<br>
　　・ホストオンリーネットワークの追加<br>
　　  ホストオンリーネットワークがない場合には、ホストオンリーネットワークを追加します。<br>
　　 「ホストオンリーネットワークの編集」を選択し、IPv4アドレス、IPv4ネットマスクの設定<br>
　　　及びDHCPサーバーの有効化設定を実施しました。
## VM上UbuntuにWindows側のTeratermでログイン
1.VM上Ubuntuを起動しました。<br><br>
2.Ctrl + Alt + T でターミナルを起動しました。<br><br>
3.[参考サイト4](http://qiita.com/a_k0406/items/660e686285ead5ac93f4)を参考にし、ubuntuにSSHをインストールし<br>
　TeratermとSSH接続できるようにしました。<br><br>
　【実行コマンド】<br>
　　*sudo apt-get install ssh*<br>
　　*sudo apt-get install openssh-server*<br>
　　*ifconfig*<br><br>
4.ifconfigコマンドで得たVM上ubuntuのIPアドレスにWindows側のteratermから<br>
　SSH接続しました。<br>
　※ユーザー名、パスフレーズはVMに設定したものと一致します。
## /usr/localにaaaa.txtの作成
1.UbuntuにTeratermでログイン後、 mkdirコマンドでディレクトリを作成しました。<br><br>
　【実行コマンド】<br>
　　*mkdir -p usr/local*<br><br>
2.touchコマンドでファイルを作成しました。<br><br>
　【実行コマンド】<br>
　　*sudo touch aaaa.txt*<br>
　　*ls -l*<br>