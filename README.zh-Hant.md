**語言：** [English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-Hant.md) | [日本語](README.ja.md)

# 夢夜の小窩（已歸檔）

DreamNight 早期個人部落格的原始碼，僅作歷史紀錄保存。網站已經替換為：

- 現在的個人網站：<https://www.dreamnight.net.cn/>
- 現在的部落格：<https://blog.dreamnight.net.cn/>
- 現在的部落格原始碼：[Blog-mizuki](https://github.com/dreamnight16/Blog-mizuki)

## 網站原本包含什麼

網站以 Astro 建置，曾發布於 `dreamnight.net.cn`。內容包含 Markdown 文章、專案列表、每週分析頁、ComiRadar 活動頁與 Vibe Coding 入門課程頁面。部分頁面讀取相關專案提供的本機資料快照：

- [ComiRadar](https://github.com/dreamnight16/anime-con-radar) — `/anime-events` 的活動資料
- [weekly-hotspot](https://github.com/dreamnight16/weekly-hotspot) — `/weekly` 的每週分析
- [see-ai](https://github.com/dreamnight16/see-ai) — `/learn` 的課程教材；目前的課程網站是 <https://learn.dreamnight.net.cn>

## 技術堆疊

| 部分 | 實作 |
| --- | --- |
| 靜態網站 | Astro 4、React、Tailwind CSS |
| 導覽 | Swup 頁面轉場、Framer Motion |
| 內容 | Markdown 文章、YAML 與 Markdown 內容集合、KaTeX、Shiki |
| 搜尋與留言 | Pagefind、Waline |
| 主機代管 | Vercel |

## 本機開發

儲存庫沒有固定 Node.js 版本；Astro 4 需要 Node.js 18.17.1+ 或 20.3+。安裝 pnpm 後執行：

```bash
pnpm install
pnpm dev
```

開發伺服器監聽 `http://localhost:4321`。

```bash
pnpm build
```

`pnpm build` 依序執行 `astro check`、`astro build` 與 `pagefind --site dist`。本儲存庫不再維護，這些指令描述的是原始設定，未定期驗證。

## 說明

- `/learn` 頁面連結到獨立部署的課程網站。
- `src/content/` 與 `src/data/` 下的檔案是歷史快照，不再更新。

## 授權

[MIT](./LICENSE)
