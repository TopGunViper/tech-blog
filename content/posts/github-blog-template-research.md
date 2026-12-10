---
title: "GitHub 博客模板调研：从选型到落地 Hugo + PaperMod"
date: 2026-12-10T10:35:00+08:00
tags: ["GitHub", "Hugo", "博客"]
categories: ["技术随笔"]
summary: "一次关于 GitHub 技术博客模板的调研记录：对比 Hugo、Hexo、Astro、VitePress 之后，为什么最终选了 Hugo + PaperMod，以及整套站点是怎么搭起来的。"
cover:
  image: ""
---

这是一篇用来验证站点搭建效果的示例文章，内容来自一次真实的技术选型对话。

## 背景

想做一个长期写技术博客的地方，核心诉求只有一句话：**以后只管写文章，其他都别操心**。

具体拆开是几点：

- 免费托管，不需要自己维护服务器；
- 文章用 Markdown 写，纳入 Git 版本管理；
- 新写一篇文章只要 push 一下，网站自动更新；
- 主题好看、搜索快、手机端也能看。

GitHub Pages 天然满足前三点，剩下的问题就是：**选哪个静态站点生成器，配哪套模板**。

## 主流方案对比

调研了目前最主流的四个方案，各有各的适用面：

| 方案 | 优势 | 代价 | 适合谁 |
| --- | --- | --- | --- |
| **Hugo** | 构建秒级，几千篇文章也不卡；无需 Node.js，一个二进制文件搞定 | 模板语法有一定学习门槛 | 技术向、文章量大的博客 |
| **Hexo** | 中文生态最全，主题插件多，上手简单 | 文章上千后构建变慢；老主题在新版 Node 下易报错 | 中小型博客、中文用户 |
| **Astro** | 颜值高、默认零 JS、性能极好 | 需要一点前端基础，配置相对复杂 | 有前端功底的开发者 |
| **VitePress** | 写技术文档/笔记非常舒服，自带侧边栏和搜索 | 博客特有功能（归档、标签）需自己扩展 | 文档型内容，不是纯博客 |

结论很清晰：**写纯技术博客，Hugo 和 Hexo 是主场**；文档型内容选 VitePress；想折腾前端效果再上 Astro。

## 为什么最终选了 Hugo + PaperMod

在 Hugo 的主题里，`PaperMod` 是 Star 最高、维护最活跃的一个（13k+ Stars）。选它的理由：

1. **快**：Hugo 构建本身是秒级，PaperMod 又不依赖额外 JS 构建链；
2. **全**：搜索（Fuse.js，纯前端）、深色模式、自动目录、标签归档、阅读时长、RSS 都开箱即用；
3. **稳**：MIT 协议、持续维护、9200+ 开发者在用，不容易烂尾；
4. **省心**：配置集中在 `hugo.toml`，改几行就能上线。

部署则用 GitHub 官方的 Pages Actions 工作流：`push → 构建 → 发布`，全程无需服务器。

## 这套站点是怎么搭起来的

整个仓库的结构非常简单：

```text
tech-blog/
├── hugo.toml                  # 站点配置
├── themes/PaperMod/           # 主题（直接纳入仓库）
├── .github/workflows/deploy.yml  # 自动部署工作流
└── content/
    ├── posts/                 # 文章都放这里
    ├── about/                 # 关于页
    ├── archives/              # 归档页
    └── search/                # 搜索页
```

关键配置只有三处：

- `hugo.toml` 里的 `baseURL` 指向项目站点路径；
- `themes/PaperMod` 放主题文件；
- `deploy.yml` 在 push 到 `main` 时用 Hugo 构建，再把 `public/` 发布成 Pages 站点。

## 以后怎么发文章

这是整个方案最舒服的地方——**只需要三步**：

1. 在 `content/posts/` 下新建一个 `.md` 文件；
2. 写 frontmatter（标题、日期、标签）和正文；
3. `git add && git commit && git push`。

几分钟后新文章就出现在 https://topgunviper.github.io/tech-blog/ 上，不用碰主题、不用装 Hugo、不用管服务器。

> 如果你连 git 命令都不想敲，直接在 GitHub 网页上进仓库的 `content/posts/` 目录点 "Create new file"，写完提交，效果一样。

## 小结

技术博客的选型不必纠结太久。**Hugo + PaperMod + GitHub Pages** 是一套经过大量验证的组合：免费、快、稳定，而且真正做到了"只管写文章"。剩下的时间，应该花在写内容上，而不是折腾工具。
