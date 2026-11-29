# 月影的技术笔记

基于 Hugo + PaperMod 的静态技术博客。零外部依赖：不加载 Google Fonts、不引 CDN、CSS 合并为单文件。

## 本地运行

Hugo 需要使用 **extended** 版本（PaperMod 依赖 SCSS 编译）。

```bash
# 本机已经装好，路径：
export PATH="/d/Development_Workspace/_tools/hugo:$PATH"

cd D:/Development_Workspace/yueying-blog

# 预览（含草稿）
hugo server -D

# 构建
hugo --minify --gc
```

打开 http://localhost:1313

## 写一篇新文章

```bash
hugo new content content/posts/2026-12-01-my-post.md
```

文件命名为 `YYYY-MM-DD-slug.md`，URL 就会是 `/posts/2026-12-01-my-post/`。

Front matter 模板：

```yaml
---
title: "文章标题"
date: 2026-12-01T21:00:00+08:00
draft: false
tags: ["标签1", "标签2"]
categories: ["分类"]
summary: "显示在首页卡片上的两行摘要"
ShowToc: true
TocOpen: false
---
```

`draft: true` 的文章不会出现在正式构建里，只有 `hugo server -D` 能看到。

## 目录结构

```
content/
  posts/          # 文章
  about.md        # 关于页
  archives.md     # 归档页（layout: archives）
assets/css/extended/custom.css   # 自定义样式（中文排版都在这）
static/           # 头像、favicon
themes/PaperMod/  # 主题，不要改
hugo.yaml         # 站点配置
```

## 部署

见 `DEPLOY.md`。
