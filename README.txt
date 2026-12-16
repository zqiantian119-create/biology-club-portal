生物部ポータル 試作版 v0.1

【ファイル】
- index.html : 画面構成
- style.css : デザイン
- app.js : 画面操作・試作データ保存

【重要：現在の制限】
この版はフロントエンドの試作です。出席・イベント等は localStorage に保存されるため、
登録した端末・ブラウザ内でしか見えません。別の部員のスマホとは共有されません。
管理者画面にも本物のログイン・権限管理はまだありません。
本番公開前に Firebase Authentication / Cloud Firestore とセキュリティルールを設定してください。
欠席理由は個人情報になり得るため、本番版では管理者だけが読めるように分離してください。

【スマホでの確認】
1. ZIPを展開し、3ファイルを同じフォルダに置く。
2. index.html をブラウザで開く。
3. 名前と学年を登録して動作を確認する。

【GitHub Pagesで公開する場合】
1. GitHubアカウントを作成し、新しいリポジトリを作成（Public）。
2. Add file → Upload files から3ファイルをアップロードして Commit。
3. Settings → Pages → Deploy from a branch → main / root を選択して Save。
4. 発行されたURLで表示を確認する。

注意：GitHub Pagesで公開しても、データ共有機能が自動で付くわけではありません。
Firebase接続とアクセス制御を完了するまでは、部員に本番利用させないでください。
