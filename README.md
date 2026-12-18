# こぼんさん会計台帳 試用版

寺院向け会計台帳をブラウザで試用できるプロモーション版です。Googleログインは不要で、檀家は最大5家族まで登録できます。

## データ保存

入力内容は利用者のブラウザ内のlocalStorageに保存されます。サーバーやGitHubへ会計データを送信しません。ブラウザのサイトデータを削除すると入力内容が消える可能性があります。

## 開発

```bash
npm install
npm run dev
npm run build
```

`main`へのプッシュでGitHub ActionsがGitHub Pagesへ自動デプロイします。
