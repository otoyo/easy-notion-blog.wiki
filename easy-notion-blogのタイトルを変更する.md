## 事前準備

easy-notion-blog.git をフォークして自分のリポジトリを作っておきましょう。

リポジトリができたらローカルに clone しておきます。

## タイトルを変更する

`easy-notion-blog/src/components/document-head.tsx` をエディタで開きます。

`SITE_TITLE` を好みのタイトルに変更します。

```typescript
export const SITE_TITLE = 'easy-notion-blog'
```

ついでに `SITE_DESCRIPTION` も変更しておきましょう。

```typescript
export const SITE_DESCRIPTION =
  'Easy to start your blog. You can write on your Notion.'
```

`SITE_TITLE` と `SITE_DESCRIPTION` は Google 検索結果や Twitter でシェアされたときの情報に使われます。

## 動作確認

変更したらローカルサーバーを起動して動作確認します。

```sh
$ yarn dev
```

サーバーが起動したらブラウザで http://localhost:3000 にアクセスします。

タイトルが設定した通りになっていたら成功です。

変更を GitHub に push して Vercel にデプロイすれば反映されます。