**Language:** [English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-Hant.md) | [日本語](README.ja.md)

# DreamNight's Blog (archived)

Source of DreamNight's earlier personal blog, kept for historical reference. The site has since been replaced:

- Current personal site: <https://www.dreamnight.net.cn/>
- Current blog: <https://blog.dreamnight.net.cn/>
- Current blog source: [Blog-mizuki](https://github.com/dreamnight16/Blog-mizuki)

## What the site contained

The site was built with Astro and published at `dreamnight.net.cn`. It included Markdown posts, a project list, weekly analysis pages, a ComiRadar event listing, and a Vibe Coding course page. Some pages read local snapshots from related projects:

- [ComiRadar](https://github.com/dreamnight16/anime-con-radar) — event data at `/anime-events`
- [weekly-hotspot](https://github.com/dreamnight16/weekly-hotspot) — weekly analyses at `/weekly`
- [see-ai](https://github.com/dreamnight16/see-ai) — the course material behind `/learn`; the current course site is <https://learn.dreamnight.net.cn>

## Stack

| Component | Implementation |
| --- | --- |
| Static site | Astro 4, React, Tailwind CSS |
| Navigation | Swup page transitions, Framer Motion |
| Content | Markdown posts, YAML and Markdown content collections, KaTeX, Shiki |
| Search and comments | Pagefind, Waline |
| Hosting | Vercel |

## Local development

The repository does not pin a Node.js version; Astro 4 requires Node.js 18.17.1+ or 20.3+. Install pnpm and run:

```bash
pnpm install
pnpm dev
```

The dev server listens on `http://localhost:4321`.

```bash
pnpm build
```

`pnpm build` runs `astro check`, `astro build`, and `pagefind --site dist`. The archive is not maintained; these commands describe the original setup and are not regularly verified.

## Notes

- The `/learn` page links to the separately hosted course site.
- Files under `src/content/` and `src/data/` are a historical snapshot and are not updated.

## License

[MIT](./LICENSE)
