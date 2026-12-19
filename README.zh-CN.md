**语言：** [English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-Hant.md) | [日本語](README.ja.md)

# 梦夜の小窝（已归档）

梦夜十六早期个人博客的源码，仅作历史记录保留。站点已经替换为：

- 现在的个人站：<https://www.dreamnight.net.cn/>
- 现在的博客：<https://blog.dreamnight.net.cn/>
- 现在的博客源码：[Blog-mizuki](https://github.com/dreamnight16/Blog-mizuki)

## 站点原来包含什么

站点用 Astro 构建，曾发布在 `dreamnight.net.cn`。内容包括 Markdown 文章、项目列表、每周分析页、ComiRadar 演出页和 Vibe Coding 入门课页面。部分页面读取相关项目的本地数据快照：

- [ComiRadar](https://github.com/dreamnight16/anime-con-radar) — `/anime-events` 的演出数据
- [weekly-hotspot](https://github.com/dreamnight16/weekly-hotspot) — `/weekly` 的每周分析
- [see-ai](https://github.com/dreamnight16/see-ai) — `/learn` 的课程资料；现在的课程站点是 <https://learn.dreamnight.net.cn>

## 技术栈

| 部分 | 实现 |
| --- | --- |
| 静态站点 | Astro 4、React、Tailwind CSS |
| 导航 | Swup 页面过渡、Framer Motion |
| 内容 | Markdown 文章、YAML 与 Markdown 内容集合、KaTeX、Shiki |
| 搜索与评论 | Pagefind、Waline |
| 托管 | Vercel |

## 本地开发

仓库没有锁定 Node.js 版本；Astro 4 需要 Node.js 18.17.1+ 或 20.3+。安装 pnpm 后执行：

```bash
pnpm install
pnpm dev
```

开发服务器监听 `http://localhost:4321`。

```bash
pnpm build
```

`pnpm build` 依次运行 `astro check`、`astro build` 和 `pagefind --site dist`。本仓库不再维护，这些命令描述的是原配置，未定期验证。

## 说明

- `/learn` 页面指向独立部署的课程站点。
- `src/content/` 和 `src/data/` 下的文件是历史快照，不再更新。

## 许可

[MIT](./LICENSE)
