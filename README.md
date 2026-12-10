# tech-blog

用 Hugo + PaperMod 搭建的技术博客，托管在 GitHub Pages。

线上地址：<https://topgunviper.github.io/tech-blog/>

## 发新文章

在 `content/posts/` 下新建一个 Markdown 文件，例如 `my-new-post.md`：

```markdown
---
title: "文章标题"
date: 2026-12-10T12:00:00+08:00
tags: ["标签1", "标签2"]
categories: ["分类"]
summary: "一句话摘要"
---

正文从这里开始。
```

然后提交推送：

```bash
git add content/posts/my-new-post.md
git commit -m "新增文章：文章标题"
git push
```

GitHub Actions 会自动构建并发布，几分钟后文章即可在线上看到。本地不需要安装 Hugo。

也可以直接在 GitHub 网页上进 `content/posts/` 目录点 "Add file" → "Create new file"，写完提交即可。

## 改站点配置

- 站点标题、作者、菜单、社交链接：`hugo.toml`
- 主题样式：`themes/PaperMod/`（当前为 v8.0）
- 部署流程：`.github/workflows/deploy.yml`

## 本地预览（可选）

需要本地装 Hugo（extended 版本）：

```bash
hugo server -D
```

打开 <http://localhost:1313/tech-blog/> 即可预览。
