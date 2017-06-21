# 課題内容
⑤で構築したmasterブランチから、sample001という名前でブランチを切る<br>
ブランチにあるindex.phpの内容に<br>
echo "aaa"<br>
という追記をして保存する<br>
併せて元のindex.phpと同じ内容で、index2.phpというファイルを追加する
# 作業内容
## ブランチを切る
1.TeratermからVMにログインし、[参考サイト1](https://techacademy.jp/magazine/6235) を参考にし、<br>
　ローカルリポジトリにbranchを作成しました。<br>
　【実行コマンド】<br>
　　*git branch sample001*<br>
　　*git branch*<br>
2.git checkoutコマンドで目的のブランチに切り替えました。<br>
　【実行コマンド】<br>
　　*git checkout sample001*<br>
3.git cloneコマンドでmasterのクローンをローカルリポジトリに落としました。<br>
　※cloneコマンドを用いないと予定していない変更を加えてしまうことがあるので、<br>
　　気をつける必要があります。<br>
　【実行コマンド】<br>
　　*git clone git@github.com:kanedakazutomo/test.git*<br>
## ブランチ編集
1.必要な編集作業を行った後、git add、git commitコマンドで<br>
　ローカルリポジトリに変更をコミットしました。<br>
　【実行コマンド】<br>
　　*git clone git@github.com:kanedakazutomo/test.git*<br>
　　*git clone git@github.com:kanedakazutomo/test.git*<br>
　　*git clone git@github.com:kanedakazutomo/test.git*<br>
　　*git clone git@github.com:kanedakazutomo/test.git*<br>
　　*git clone git@github.com:kanedakazutomo/test.git*<br>
2.ubuntu上のローカルリポジトリからの変更をGithubのリモートリポジトリへ<br>
　反映させるためにプッシュしました。<br>
