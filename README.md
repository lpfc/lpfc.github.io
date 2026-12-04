# 星夜潜行 · 博客源码

这是 https://lpfc.github.io/ 的 Hexo 源码（`hexo` 分支）。

- 主题：cyanstyle（原版主题，本地已适配 Hexo 8）
- 站点配置：`_config.yml`（标题、作者、url 等）
- 主题配置：`themes/cyanstyle/_config.yml`（菜单、侧栏组件）
- 文章：`source/_posts/`
- 独立页面：`source/about/index.md`

## 本地怎么写

```powershell
# 1. 进源码目录
cd hexo-src

# 2. 新建文章（会在 source/_posts 生成 md）
.\node_modules\.bin\hexo.cmd new "文章标题"

# 3. 本地预览（http://127.0.0.1:4000）
.\node_modules\.bin\hexo.cmd server

# 4. 只构建不预览
.\node_modules\.bin\hexo.cmd generate
```

## 怎么发布

推送到 GitHub 的 `hexo` 分支即可，GitHub Actions 会自动构建并发布到 `main` 分支：

```powershell
git add -A
git commit -m "post: 文章标题"
git push origin hexo
```

Actions 跑完（约 1 分钟），刷新 https://lpfc.github.io/ 就能看到。

## 文章格式

```markdown
---
title: 标题
date: 2026-12-04 09:30:00
categories:
  - 随笔
tags:
  - 标签
---

正文……

<!-- more -->

（这行之后的内容只在点进文章后显示，列表页只显示摘要）
```

图片放 `source/images/`，引用写 `/images/xxx.png`。
