**言語：** [English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-Hant.md) | [日本語](README.ja.md)

# 夢夜の小窩（アーカイブ済み）

DreamNight の以前の個人ブログのソースです。履歴として保存しています。サイトはすでに置き換えられています。

- 現在の個人サイト：<https://www.dreamnight.net.cn/>
- 現在のブログ：<https://blog.dreamnight.net.cn/>
- 現在のブログのソース：[Blog-mizuki](https://github.com/dreamnight16/Blog-mizuki)

## サイトにあったもの

Astro で構築し、`dreamnight.net.cn` で公開していたサイトです。Markdown の記事、プロジェクト一覧、週次分析ページ、ComiRadar のイベント一覧、Vibe Coding 入門コースのページがありました。一部のページは次のプロジェクトが用意したローカルのデータスナップショットを読み込みます。

- [ComiRadar](https://github.com/dreamnight16/anime-con-radar) — `/anime-events` のイベントデータ
- [weekly-hotspot](https://github.com/dreamnight16/weekly-hotspot) — `/weekly` の週次分析
- [see-ai](https://github.com/dreamnight16/see-ai) — `/learn` のコース教材。現在のコースサイトは <https://learn.dreamnight.net.cn>

## 構成

| 部分 | 実装 |
| --- | --- |
| 静的サイト | Astro 4、React、Tailwind CSS |
| ナビゲーション | Swup によるページ遷移、Framer Motion |
| コンテンツ | Markdown の記事、YAML と Markdown のコンテンツコレクション、KaTeX、Shiki |
| 検索とコメント | Pagefind、Waline |
| ホスティング | Vercel |

## ローカル開発

リポジトリは Node.js のバージョンを固定していません。Astro 4 には Node.js 18.17.1 以上または 20.3 以上が必要です。pnpm をインストールして実行します。

```bash
pnpm install
pnpm dev
```

開発サーバーは `http://localhost:4321` で待ち受けます。

```bash
pnpm build
```

`pnpm build` は `astro check`、`astro build`、`pagefind --site dist` を順に実行します。このリポジトリは保守されていないため、ビルド手順は元の設定を示すもので、定期的な検証は行っていません。

## 補足

- `/learn` ページは、別にホストされているコースサイトへのリンクです。
- `src/content/` と `src/data/` のファイルは過去のスナップショットであり、更新されません。

## ライセンス

[MIT](./LICENSE)
