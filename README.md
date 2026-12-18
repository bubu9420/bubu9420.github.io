# reelrank.top 个人博客

一个干净、轻量的个人博客，使用 Jekyll + GitHub Pages 构建，绑定自定义域名 `reelrank.top`。

## 修改站点信息

编辑 `_config.yml`：

```yaml
title: Bubu 的博客
description: 记录技术、生活与思考的个人博客
author: bubu
```

## 写新文章

在 `_posts/` 下新建 `YYYY-MM-DD-slug.md`，例如 `2026-12-20-my-day.md`：

```yaml
---
layout: post
title: "文章标题"
date: 2026-12-20 20:00:00 +0800
description: "文章摘要，会显示在列表页"
tags: [随笔]
---
```

然后 `git add`、`git commit`、`git push`，GitHub Pages 会自动重新构建发布。

## 本地预览

安装 Ruby 和 Bundler 后可以本地运行 Jekyll，但当前配置不依赖第三方 gems，直接推送到 GitHub 即可构建。

## 目录结构

```text
_layouts/       页面模板
_posts/         Markdown 文章
assets/         CSS、JS、图标
index.html      首页
archive.html    归档页
about.md        关于页
CNAME           自定义域名
_config.yml     站点配置
```
