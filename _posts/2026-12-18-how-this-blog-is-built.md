---
layout: post
title: "这个博客是怎么搭的"
date: 2026-12-18 09:30:00 +0800
description: "一个干净、轻量的个人博客：Jekyll + GitHub Pages + 自定义域名。"
tags: [技术, 博客]
---

这个博客使用 Jekyll 构建，托管在 GitHub Pages 上，域名指向 `reelrank.top`。

它有几个特点：

- 纯静态页面，加载快，没有多余的依赖
- 不加载第三方字体和统计脚本
- 适配手机和电脑，支持深浅色主题
- 用 Markdown 写文章，提交到 GitHub 后自动发布

## 写一篇新文章

在 `_posts/` 目录下新建一个 Markdown 文件，文件名格式是：

```text
YYYY-MM-DD-title.md
```

文件开头写上：

```yaml
---
layout: post
title: "文章标题"
date: 2026-12-18 20:00:00 +0800
description: "文章摘要"
tags: [随笔]
---
```

然后写正文，提交、推送，剩下的交给 GitHub Pages。
