# Alex's Blogs

我的个人博客，记录技术、文艺与生活随笔。

站点：[alex-wayne-zj.github.io](https://alex-wayne-zj.github.io/)

> Style inspired by luolei.org. Redesigned by myself.

## 本地运行

使用 Node.js 22，与 GitHub Actions 保持一致。

```sh
npm ci
npm run docs:dev
```

构建并预览：

```sh
npm run docs:build
npm run docs:preview
```

构建产物在 `docs/.vitepress/dist/`。

## 写文章

每篇文章放在 `docs/<文章目录>/index.md`，封面和其他图片放在同一目录。例如：

```text
docs/
  my-new-post/
    index.md
    cover.jpg
```

文章开头填写 frontmatter：

```yaml
---
title: 文章标题
date: 2026-10-14
cover: "cover.jpg"
tags:
  - 随笔
description: "文章简介"
---
```

首页自动读取文章信息，按日期倒序展示，支持标签筛选和分页，无需手动维护文章列表。封面使用 `cover.png`、`cover.jpeg`、`cover.jpg` 或 `cover.webp`，构建时自动生成卡片缩略图。

`hide: true` 会从首页列表和站内搜索中隐藏文章，但文章仍会被构建，不能用于保存私密内容。`search: false` 仅关闭该页的站内搜索索引。

## 站点维护

- `docs/.vitepress/config.mts`：站点配置、图标、社交链接和统计。
- `docs/.vitepress/theme/`：首页卡片、文章布局、标签筛选等主题组件。
- `docs/.vitepress/search.ts`：本地搜索与中文分词。
- `docs/.vitepress/seo.ts`：页面描述、canonical 和分享预览信息；sitemap 在站点配置中生成。
- `docs/public/`：直接复制到站点根目录的静态文件，包括 `robots.txt` 和图标。

`robots.txt` 为主要 AI 爬虫设置禁止规则，并保留普通搜索引擎抓取。规则依赖爬虫遵守，不是强制访问控制。

iPhone 添加到主屏幕使用 `docs/public/apple-touch-icon.png`（180×180），由现有 `logo.ico` 生成，通过站点配置中的 `apple-touch-icon` 引用。

## 部署

推送到 `main` 后，GitHub Actions 会安装依赖、构建站点并部署到 GitHub Pages，也可以手动触发。工作流配置在 [deploy.yml](.github/workflows/deploy.yml)。
