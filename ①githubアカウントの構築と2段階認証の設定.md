# 課題内容
このプロジェクトが参照できるようにするため、会社のメールアカウントを使って<br>
githubにアカウントを作成する<br>
作成したアカウントは2段階認証を設定してセキュリティレベルを上げる<br>
Winauthを使用して2段階目の認証の設定を行う<br>
併せて、質疑用に用意したslackにアクセスできるよう、設定をする<br>
メールアドレスを佐藤に送付し、招待を受けておく事<br>
# 作業内容
## githubアカウントの構築
1.[参考サイト1](https://techacademy.jp/magazine/6235) を参考にgithubにアカウントを作成しました。<br>
## 2段階認証の設定
1.キーワード検索「winauth 使い方」を実施し、見つけた[参考サイト2](http://dev.classmethod.jp/cloud/aws/winauth/) を参考にWinAuth-3.5.1を<br>
　ダウンロードしました。<br><br>
2.Windowsスタートメニューから「winauth」でプログラム検索を実施し、「WinAuth-3.5.1.zip」<br>
　内の「WinAuth.exe」を実行しました。<br><br>
3.Winauth.exe実行画面から、[参考サイト2](http://dev.classmethod.jp/cloud/aws/winauth/)を参考に操作を進め、6桁のワンタイム<br>
　パスワードを獲得しました。<br>
　※ただし、「Add」ボタン押下後には「google」ではなく「Authenticator」を選択しました。<br><br>
4.キーワード検索「github 二段階認証」を実施し、見つけた[参考サイト3](http://qiita.com/katsukii/items/9773e9cfea7d929fcf9c) を参考にGithubでの設定<br>
　を進めました。<br><br>
5.Githubセキュリティ設定画面でTwo-factor authenticationをonに編集し「Set up using an app」<br>
　を選択しました。<br><br>
6.「Set up using an app」選択後画面で、上記で獲得した6桁のワンタイムパスワードを入力し<br>
　設定を完了しました。<br>
　※ワンタイムパスワードは時間で変化するため、最新のものを使う必要があります。<br><br>
7.Githubセキュリティ設定画面でTwo-factor authenticationのstatusがonであること<br>
　を確認しました。<br><br>
![二段階認証確認画面](https://user-images.githubusercontent.com/29188699/27412055-fbb61490-572c-11e7-9e16-88a82519b6a3.png)
## slackへのアクセス
1.キーワード検索「slack」を実施し、手順に従いアカウントを作成しました。<br><br>
2.メールアドレスを佐藤さんに送付し、招待メールを受けログインを実施しました。<br><br>
招待メール
![6.20招待メール画像](https://user-images.githubusercontent.com/29188699/27412225-2c186808-572e-11e7-82ba-c25ea8a4a7e7.png)