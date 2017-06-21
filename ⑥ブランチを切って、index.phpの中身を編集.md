# 課題内容
⑤で構築したmasterブランチから、sample001という名前でブランチを切る<br>
ブランチにあるindex.phpの内容に<br>
echo "aaa"<br>
という追記をして保存する<br>
併せて元のindex.phpと同じ内容で、index2.phpというファイルを追加する
# 作業内容
## ブランチを切る
・参考サイト<https://techacademy.jp/magazine/6235> を参考に<br>
　git branch ブランチ名 コマンドでbranch作成<br>
・git checkout ブランチ名 で目的のブランチに切り替え<br>
・git clone 元のリポジトリURL でクローン作成<br>
　※cloneコマンドを用いないと予定していない変更を加えてしまうことがあるので、気をつける
## ブランチ編集
・必要な編集作業を行った後、git add、git commitコマンドで変更を保存<br>
・git push -u origin ブランチ名 でプッシュ

