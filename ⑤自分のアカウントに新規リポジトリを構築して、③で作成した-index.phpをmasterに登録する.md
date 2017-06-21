# 課題内容
自身アカウントに新規のpublicリポジトリを作成し<br>
masterブランチに、③で作成したindex.phpを登録する
# 作業内容
## 新規リポジトリの構築
1.佐藤さんから展開された[参考サイト1](https://techacademy.jp/magazine/6235) を参考にし、リポジトリを作成しました。<br>
　GitHubにログインした状態で、「New Repository」を選択しました。<br>
　次に表示される画面で、下記のように設定しました。<br>
　　a.「Repository name」を入力しました。<br>
　　b.リポジトリの種類は「Public」を選択しました。<br> 
　　c.「Initialize this repository with a README」にチェックをいれませんでした。<br>
　　d.「gitignore」や「license」の項目については、Noneを選択しました。<br>
　必要項目の入力を終え「Create repository」を選択し、リポジトリを作成しました。<br>
2.Githubでのリポジトリ作成後画面でURL項目をSSH接続方式にし、作成したリポジトリのURLを確認しました。<br>
　(GitHubで二重認証設定しているとhttpsではリポジトリごとの<br>
　　 アクセストークンを生成する必要があります。)<br>
3.VMのUbuntuにgitをインストールしました。<br>
　【実行コマンド】<br>
　　*sudo apt install git*<br>
4.[参考サイト1](https://techacademy.jp/magazine/6235)を参考にし、VMのUbuntuに新規ディレクトリを作成しました。<br>
　作成したディレクトリをGitリポジトリに変換しローカルリポジトリにしました。<br>
　【実行コマンド】<br>
　　*mkdir test*<br>
　　*cd test*<br>
　　*git init*<br>
## index.phpをローカルリポジトリにコミット
1.Ubuntu内に作成したローカルリポジトリ内でindex.phpファイルをコピーしました。<br>
　【実行コマンド】<br>
　　*cp /etc/apache2/index.php index.php*<br>
2.[参考サイト1](https://techacademy.jp/magazine/6235) を参考にし、<br>
　index.phpファイルをローカルリポジトリにコミットしました。<br>
　【実行コマンド】<br>
　　*git add index.php*<br>
　　*git commit -m test*<br>
3.git statusコマンドで、ローカルリポジトリへのファイルの追加を確認しました。
　【実行コマンド】<br>
　　*git status*<br>
## ローカルリポジトリの変更をプッシュ
1.[参考サイト1](https://techacademy.jp/magazine/6235)を参考にし、<br>
　リモートリポジトリにGitHubのリポジトリを指定しました。<br>
　※下記コマンドのorigin 後部分は上記で確認したSSH接続方式のURLです。
【実行コマンド】<br>
　　*git remote add origin git@github.com:kanedakazutomo/test.git*<br>
2.ubuntu上のローカルリポジトリからの変更をGithubのリモートリポジトリへ<br>
　反映させるためにプッシュしようとしました。<br>
　【実行コマンド】<br>
　　*sudo git push -u origin master*<br>
　>>プッシュできませんでした。
　　エラー文をコピーしweb検索した結果、ローカルリポジトリとリモートリポジトリの<br>
　　sshの通信で必要な鍵交換方式による認証ができていないためだとわかりました。
## GitHubにSSH接続
1.キーワード検索「github ssh 設定」を実施し、見つけた[参考サイト2](http://monsat.hatenablog.com/entry/generating-ssh-keys-for-github)を<br>
　参考にし、GithubのSSH認証の公開鍵と秘密鍵を作成しました。<br>
　【実行コマンド】<br>
　　*ls ~/.ssh*<br>
　　*ssh-keygen -t rsa -C "kaneda-kazutomo@avnz.co.jp"*<br>
2.ローカルリポジトリの公開鍵をGithubに登録しました。
1.Teratermからubuntuにログインし、VM上に存在する公開鍵ファイルの中身をコピーしました。<br>
【実行コマンド】<br>
　　*locate id_rsa.pub*<br>
　　*cd /home/ubuntutest/.ssh/*<br>
　　*vi id_rsa.pub*<br>
　上記コマンド実行後、id_rsa.pubファイルの中身を全てコピーしました。<br>
2.GitHubで「SSH Keys」→「Add key」を選択し、上記コピー内容をKey項目に貼り付け、<br>
　公開鍵を登録しました。<br>
3.TeratermからubuntuにログインしGithubとローカルリポジトリのSSH接続を確認しました。<br>
【実行コマンド】<br>
　　*ssh -T git@github.com*<br>
　　　※接続が成功していると下記のような表示が出ます。
　　　=====================================<br>
　　　Hi kanedakazutomo! You've successfully authenticated, <br>
　　　but GitHub does not provide shell access.<br>
　　　=====================================<br>
## index.phpをmasterに登録
1.ubuntu上のローカルリポジトリからの変更をGithubのリモートリポジトリへ
　反映させるためにプッシュしました。
　【実行コマンド】
　　*sudo git push -u origin master*