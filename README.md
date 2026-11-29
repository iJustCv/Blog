# Choooppy

Choooppy 的个人博客。

- 博客地址：https://blog.choooppy.com
- 副标题：To be continue
- 作者：Choooppy

## 本地开发

```powershell
pnpm install
pnpm dev
```

## 构建

```powershell
pnpm build
pnpm preview
```

## 博客文章

Markdown 和 MDX 文件放在 `src/content/posts/`。

每篇文章使用以下 Front Matter：

```yaml
---
title: 文章标题
published: 2026-11-29
updated: 2026-11-29
description: 文章摘要
tags:
  - 博客
draft: false
pin: 0
toc: true
lang: zh
abbrlink: article-slug
---
```

创建文章：

```powershell
pnpm new-post technology/article-title
```
