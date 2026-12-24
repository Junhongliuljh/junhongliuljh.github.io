# Junhong's Blog

记录关于大模型、Agent、具身智能的研究与思考。

[阅读博客](https://junhongliuljh.github.io/junhong-liu.github.io/) · [写新文章](https://github.com/Junhongliuljh/junhong-liu.github.io/new/main/_posts) · [文章目录](_posts/) · [RSS](https://junhongliuljh.github.io/junhong-liu.github.io/feed.xml)

## 发布一篇文章

1. 点击上方「写新文章」，编辑器会直接打开在 `_posts` 目录中。
2. 用 `YYYY-MM-DD-short-title.md` 命名文件，例如 `2026-12-24-my-first-note.md`。日期用实际发布日期，文件名中的英文短语会成为文章网址的一部分。
3. 复制下面的模板，保留开头和结尾的 `---`，替换标题、摘要、标签和正文。
4. 点击 **Commit changes**，提交到 `main`。GitHub Pages 会自动更新首页、文章页和订阅源。可以在 [Actions](https://github.com/Junhongliuljh/junhong-liu.github.io/actions) 查看进度。

~~~markdown
---
layout: post
title: "文章标题"
description: "用一两句话概括这篇文章要回答的问题。"
tags: [LLM, Transformer]
---

从一个具体的问题开始。

## 核心思路

在这里用 Markdown 写正文。

## 参考资料

- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
~~~

## 写作提示

- **插图**　把图片放在 `assets/images/` 目录下，用 `![示意图]({{ '/assets/images/example.png' | relative_url }})` 引用，链接会自动包含项目路径。
- **公式**　在文章头部添加 `math: true`，独立公式可用两行 `$$` 包围。公式渲染仅在开启的文章中加载 MathJax。
- **草稿**　在文章头部添加 `published: false` 可将草稿从网站隐藏。仓库是公开的，提交的源文件和历史记录仍然可见。
- **修改已有文章**　从 [文章目录](_posts/) 打开原文件，点击铅笔图标修改。保持文件名不变可以保留原链接。

[网站配置](_config.yml) · [首页](index.html) · [页面布局](_layouts/default.html)
