The way to change the appearance is edit the CSS under `src/styles/` directory.  
ブログの見た目を変えるには `src/styles/` ディレクトリ以下にある CSS ファイルを編集します。

As an example, let's change the font size of the post's title in the post index page.  
例として、ここでは記事一覧ページの記事タイトルのフォントサイズを変更してみましょう。

Open `src/styles/blog-parts.module.css` in your editor and find `.postTitle a` section.  
エディタで `ssrc/styles/blog-parts.module.css` を開き `.postTitle a` セクションを探します。

```css
.postTitle a {
  font-size: 1.2rem;
  color: inherit;
}
```

Change `1.2rem` to `2.4rem` of `font-size`.  
`font-size` で `1.2rem` となっているのを `2.4rem` に変更します。

```css
.postTitle a {
  font-size: 2.4rem;
  color: inherit;
}
```

After then, save the file and start the local server.  
ファイルを保存し、ローカルサーバーを起動します。

```bash
yarn dev
```

Open http://localhost:3000/blog in the browser.  
ブラウザで http://localhost:3000/blog を開きます。

You can see the bigger title than previous.  
前よりタイトルが大きくなっているのがわかるはずです。

<img src="https://user-images.githubusercontent.com/1063435/201460533-62a8ff03-0c9d-4bc5-8433-190aa11e423b.png" width="600">

Try changing the CSS and enjoy the customize. :wink:  
CSS をいろいろ変えてみてカスタマイズを楽しんでください。 :wink:

## For more information さらに詳しい情報

If you want to know about the page layouts, read [[Page layouts|Page-layouts-ページレイアウト]] in this wiki.  
ページレイアウトについて知りたかったら、wiki 内の [[ページレイアウト|Page-layouts-ページレイアウト]] を参照してください。

`src/styles/blog-parts.module.css` that we edited at this time relates to `src/components/blog-parts.tsx`.  
今回編集した `src/styles/blog-parts.module.css` は `src/components/blog-parts.tsx` に関連しています。

Both CSS files and component files have same filename, so you can learn where links to somewhere.  
CSS ファイルとコンポーネントファイルは同じ名前になっているので、コードを読んでどこがどこに対応しているか学習してみてください。