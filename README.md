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

## 怎么写（两种方式）

### 方式一：网页后台（推荐，不用开终端）

打开 **https://lpfc.github.io/admin/**

第一次要登录一次：
1. 点「**使用访问令牌登录**」
2. 按提示去 GitHub 生成一个 token（页面里有直达链接，权限已经预选好）
3. 粘回来自动登录——之后这台浏览器会记住

然后就是浏览器里新建文章、拖图上传、点 Publish。提交到 `hexo` 分支后，Actions 自动构建部署，1~2 分钟上线。

### 方式二：本地写

```powershell
cd hexo-src
.\node_modules\.bin\hexo.cmd new "文章标题"    # 新建文章
.\node_modules\.bin\hexo.cmd server            # 本地预览 http://127.0.0.1:4000
powershell -ExecutionPolicy Bypass -File ..\publish.ps1 -Message "post: 标题"   # 发布
```

`publish.ps1` 会：本地构建检查 → 提交 → 推送 → Actions 自动部署。

## 部署链路

- 源码：`hexo` 分支
- 构建：GitHub Actions（`.github/workflows/deploy.yml`，push 到 hexo 触发）
- 发布：Pages artifact（Settings → Pages → Source = **GitHub Actions**）
- `main` 分支是早期产物备份，已经不再被服务，可以不管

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

图片放 `source/img/`，引用写 `/img/xxx.png`；网页后台上传的图会自动进 `source/img/uploads/`。
