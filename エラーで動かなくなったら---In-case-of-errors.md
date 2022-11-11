easy-notion-blog がエラーで動かなくなってしまい、自分で解決できないときは下記の方法でエラーログを確認し、 Issue を作成してエラーログを添付してください。

If some errors are raised and you can't fix them yourself, you can create a GitHub issue with the error logs to get help.

エラーログは問題解決のために必要不可欠です。

Note that error logs are necessary to find out the bugs.

## エラーログの確認方法 / How to check the error logs

### ブラウザのコンソール（フロント側のログ） / Browser's console for the front-end logs

まずはブラウザの開発者ツールから、コンソールを開きます。

Open the console in the developer tools in the browser menu.

赤文字でエラーログが表示されていたら、それらをコピーして Issue に添付してください。

Copy the error logs, they may be colored red, and paste them to an issue.

## Vercel のログ（サーバー側のログ） / Vercel's logs for server-side

ブラウザのコンソールでエラーログが見つからない場合、サーバー側でエラーが起きている可能性が高いです。

If you can't find the error logs in the browser console, you may find them on server-side. 

Vercel のダッシュボードから easy-notion-blog のプロジェクトを開き、Deployments > 一番上のビルドを選択します。

Open your easy-notion-blog's project in Vercel's dashboard, go to "Deployments" and select the first build.

![スクリーンショット_2022-08-17_8_43_46](https://user-images.githubusercontent.com/1063435/185003949-3f42622b-cd99-47d6-bb8c-79bfd7960ad7.png)

画面を下までスクロールして、エラーログがあるか確認します。ビルドで失敗している場合は、エラーログが赤く表示されています。

Scroll down and check the error logs. Error logs are colored red if building was failed. 

![スクリーンショット 2022-08-17 8 46 30](https://user-images.githubusercontent.com/1063435/185004081-1f7434b8-a8a6-4cf3-943e-5c2477d499e9.png)

もしエラーログがなければ Functions タブに移動します。

If you can't find the error logs, go to "Functions" tab.

![スクリーンショット_2022-07-14_13_08_40](https://user-images.githubusercontent.com/1063435/185004198-68399e91-a501-4aab-90ae-47f7664381a7.png)

上記のタブを開いたまま、別のタブでブログを開き、 500 Internal Server Error などエラーになるページに移動します。

With keeping the tab, open another tab and go to the page that errors are showing such as "500 Internal Server Error".

Functions タブの画面に戻るとエラーログが表示されているはずです。

You can check the error logs in the keeping tab.