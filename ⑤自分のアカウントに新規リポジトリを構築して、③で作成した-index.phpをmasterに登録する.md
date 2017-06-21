# 課題内容
自身アカウントに新規のpublicリポジトリを作成し<br>
masterブランチに、③で作成したindex.phpを登録する
# 作業内容
## 新規リポジトリの構築
・[参考サイト1](https://techacademy.jp/magazine/6235) を参考にGitHubに新規リポジトリを構築<br>
　※「Initialize this repository with a README」にチェックを入れず、作成<br>
　　作成後URL項目をSSH接続方式にし、URLを確認しておく<br>
　　(GitHubで二重認証設定しているとhttpsではリポジトリごとの<br>
　　 アクセストークンを生成する必要がある)<br>
・VMのUbuntuにapt-get install gitでgitをインストール<br>
・上記サイトを参考にUbuntu内に新規ディレクトリを作成、<br>
　Gitリポジトリに変換しローカルリポジトリとする<br>
## GitHubにSSH接続
・[参考サイト2](http://monsat.hatenablog.com/entry/generating-ssh-keys-for-github) <br>
　を参考にSSH認証の公開鍵と秘密鍵を作成<br>
・/home/ubuntutest/.ssh/内でid_rsa.pubの中身を全てコピー<br>
・GitHubで「SSH Keys」→「Add key」を選択し、上記コピー内容をKey項目に貼り付け、<br>
　公開鍵を登録<br>
・ssh -T git@github.comで接続を確認
## index.phpをローカルリポジトリにコミット
・ローカルリポジトリ内でcp /etc/apache2/index.php index.phpによりファイルをコピー<br>
・[参考サイト1](https://techacademy.jp/magazine/6235) を参考に、<br>
　ローカルリポジトリにgit add、git commitコマンドによりコミット<br>
・git statusでファイルの追加を確認
## index.phpをmasterに登録
・ローカルリポジトリでgit remote add origin git@github.com:kanedakazutomo/test.gitにより<br>
　リモートリポジトリにGitHubのリポジトリを指定<br>
　(origin 後部分が上記で確認したSSH接続方式のURL) <br>
・ローカルリポジトリの変更をsudo git push -u origin masterで<br>
　リモートリポジトリへ反映させるためにプッシュ<br>
　＞リモートリポジトリへpushできないという問題が発生したが、<br>
　　エラーメッセージでのWeb検索により原因を把握<br>
　　その後、改善策をキーワード検索「github ssh 設定」により発見し解決