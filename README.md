# 星夜潜行 · 博客源码

这是 https://lpfc.github.io/ 的 Hexo 源码（`hexo` 分支）。

- 主题：**Butterfly 5.7.3**（npm 安装，配置在 `_config.butterfly.yml`）
- 站点配置：`_config.yml`（标题、作者、url、本地搜索等）
- 文章：`source/_posts/`
- 独立页面：`source/about/`、`source/categories/`、`source/tags/`
- 图片：`source/img/`（首页封面 `cover.jpg`、头像 `avatar.jpg`）
- 评论：Giscus（GitHub Discussions），配置在 `_config.butterfly.yml` 的 `giscus:` 段
- 旧主题存档：`themes/cyanstyle/`（已不用，留着备查）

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

### 方式一：本地一键发布（现在就能用，不需要改仓库设置）

```powershell
# 在 hexo-src 目录里执行（..\publish.ps1 就是仓库根目录那个）
powershell -ExecutionPolicy Bypass -File ..\publish.ps1 -Message "post: 文章标题"
```

脚本会：构建 → 同步到 `_published-site`（main 分支工作区）→ commit → push。
推完等 1~2 分钟，GitHub Pages 自动构建，刷新 https://lpfc.github.io/ 就能看到。

> GitHub 直连有时会断，脚本会自动探测本地代理（7897/7890/10809/1080）再推。

### 方式二：GitHub Actions 自动部署（需要一次设置）

1. 仓库 Settings → Pages → Build and deployment → Source 选 **GitHub Actions**
2. 之后 `git push origin hexo`，Actions 会自动构建部署

⚠️ 不要用 workflow 里的 `GITHUB_TOKEN` 直接推 main 来触发 Pages 构建——GitHub
官方文档说明这种提交不会触发 Pages build。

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
