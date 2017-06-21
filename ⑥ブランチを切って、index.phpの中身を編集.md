# 課題内容
⑤で構築したmasterブランチから、sample001という名前でブランチを切る<br>
ブランチにあるindex.phpの内容に<br>
echo "aaa"<br>
という追記をして保存する<br>
併せて元のindex.phpと同じ内容で、index2.phpというファイルを追加する
# 作業内容
## ブランチを切る
1.[参考サイト1](https://techacademy.jp/magazine/6235) を参考にし、<br>
　TeratermからVMにログインし、ローカルリポジトリにbranchを作成しました。<br>
2.git checkoutコマンドで目的のブランチに切り替え、<br>
3.git cloneコマンドでmasterのクローンをローカルリポジトリに落としました。<br>
　※cloneコマンドを用いないと予定していない変更を加えてしまうことがあるので、<br>
　　気をつける必要があります。<br>

## ブランチ編集
・必要な編集作業を行った後、git add、git commitコマンドで変更を保存<br>
・git push -u origin ブランチ名 でプッシュ

