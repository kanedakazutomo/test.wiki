# 課題内容
⑤で構築したmasterブランチから、sample001という名前でブランチを切る<br>
ブランチにあるindex.phpの内容に<br>
echo "aaa"<br>
という追記をして保存する<br>
併せて元のindex.phpと同じ内容で、index2.phpというファイルを追加する
# 作業内容
## ブランチを切る
1.TeratermからVMにログインし、[参考サイト1](https://techacademy.jp/magazine/6235) を参考にし、<br>
　ローカルリポジトリにbranchを作成しました。<br><br>
　【実行コマンド】<br>
　　*git branch sample001*<br>
　　*git branch*<br><br>
2.git checkoutコマンドで目的のブランチに切り替えました。<br><br>
　【実行コマンド】<br>
　　*git checkout sample001*<br><br>
3.git cloneコマンドで目的のクローンをローカルリポジトリに落としました。<br>
　※cloneコマンドを用いないと予定していない変更を加えてしまうことがあるので、<br>
　　気をつける必要があります。<br><br>
　【実行コマンド】<br>
　　*git clone git@github.com:kanedakazutomo/test.git*<br>
## ブランチ編集
1.必要な編集作業を行った後、git add、git commitコマンドで<br>
　ローカルリポジトリに変更をコミットしました。<br><br>
　【実行コマンド】<br>
　　*cp index.php index2.php*<br>
　　*vi index.php*<br>
　　*git add index.php*<br>
　　*git add index2.php*<br>
　　*git commit -m branch*<br>
　　*git push -u origin sample001*<br><br>
2.ubuntu上のローカルリポジトリからの変更をGithubのリモートリポジトリへ<br>
　反映させるためにプッシュしました。<br><br>
　【実行コマンド】<br>
　　*git push -u origin sample001*<br>