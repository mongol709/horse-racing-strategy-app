# 競馬予想戦略アプリ

JRA中央競馬専用のWebアプリ初期版です。GitHub Pagesで公開し、iPhone Safariから利用する想定です。

## ファイル
- `index.html`：アプリ本体（レース登録、出走馬登録、端末内保存、JSONバックアップ）
- `manifest.webmanifest`：PWA設定
- `sw.js`：オフライン表示用キャッシュ

## GitHub Pages
1. GitHubで新しいPublicリポジトリを作成します（例：`horse-racing-strategy-app`）。
2. このフォルダ内の3ファイルをリポジトリ直下にアップロードします。
3. Settings → Pages → Deploy from a branch → `main` / `/(root)` を選択して保存します。
4. 公開URLは `https://ユーザー名.github.io/リポジトリ名/` です。

## 注意
登録データはブラウザのlocalStorageに保存されます。ブラウザのWebサイトデータ削除等で消える可能性があるため、定期的にJSONバックアップを作成してください。
