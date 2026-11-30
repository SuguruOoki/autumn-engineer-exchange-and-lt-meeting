# 竹プロさんの思考をトレースしたNumbersシステムを作りたい

ナンバーズカンファレンス2026の5分LT。941のTシャツとコミュニティの作例を起点に、名前から数字のデザインを作るNumber Studioの候補づくりと描画を紹介します。本編9枚、参考資料1枚です。

## 編集・プレビュー

リポジトリのルートから実行します。Node.js 22.22以降が必要です。

```sh
cd numbers-conference-2026
PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1 npm ci
npm run dev
```

[編集プレビュー](http://localhost:3030/1)を開きます。本文と発表者ノートは `slides.md`、レイアウトとアニメーションは `style.css` にあります。

## 発表する

`numbers-conference-2026/` でビルドし、ローカルで開きます。

```sh
npm run build
python3 -m http.server --bind 127.0.0.1 --directory dist 3031
```

- [投影用スライド](http://127.0.0.1:3031/#/1)をブラウザで開きます。
- [発表者ビュー](http://127.0.0.1:3031/#/presenter/1)を別ウィンドウで開くと、発表者ノートと次のスライドが見られます。
- 矢印キーの `→` と `←` で進む、戻る操作ができます。発表者ノートの `[click]` がアニメーションを進める合図です。
