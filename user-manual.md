# Academic Homepage 使用手册

这个仓库是你的学术主页源码仓库，线上地址是：

```text
https://elysiafollower.github.io/Academic/
```

它不是主博客 `ElysiaFollower.github.io` 仓库的一部分，而是一个独立的 GitHub Pages project site。GitHub Pages 当前配置是从 `main` 分支根目录发布；你 push 到 `main` 后，GitHub 会自动用 Jekyll 构建并部署。

## 1. 这个仓库的技术路线

技术栈：

- GitHub Pages project site
- Jekyll 静态站生成器
- AcademicPages / Minimal Mistakes 风格模板
- Markdown + YAML front matter 写内容
- Liquid 模板组织页面和列表

关键配置：

```yaml
url: https://ElysiaFollower.github.io
baseurl: "/Academic"
repository: "ElysiaFollower/Academic"
```

`baseurl: "/Academic"` 很重要。因为这是挂在 `https://elysiafollower.github.io/Academic/` 下的 project site，不是根站点。如果删错或改错，CSS、图片、页面链接很容易 404。

## 2. 日常应该改哪些文件

### 首页正文

改：

```text
_pages/about.md
```

这个文件控制首页主体内容。它的 front matter 里有：

```yaml
permalink: /
title: "Jianming Luo"
author_profile: true
```

意思是：这个页面是 Academic 站点的首页，也就是线上：

```text
https://elysiafollower.github.io/Academic/
```

### 个人信息、头像、链接

改：

```text
_config.yml
```

重点区域：

- `title`
- `name`
- `description`
- `author.avatar`
- `author.bio`
- `author.location`
- `author.employer`
- `author.email`
- `author.github`
- `author.orcid`
- `author.openreview`
- 其他社交或学术主页链接

头像文件放在：

```text
images/
```

然后在 `_config.yml` 里写文件名，例如：

```yaml
author:
  avatar: "person1.png"
```

### CV 页面

改：

```text
_pages/cv.md
```

线上路径是：

```text
https://elysiafollower.github.io/Academic/cv/
```

现在里面还有不少模板占位内容，可以直接替换成你的教育经历、研究经历、技能、奖项等。

### Publications 页面

页面入口：

```text
_pages/publications.html
```

单篇论文条目放在：

```text
_publications/
```

可以复制现有模板：

```text
_publications/2026-05-26-paper-template.md
```

每篇 publication 的核心字段在文件顶部 front matter：

```yaml
title: "[Paper Title]"
collection: publications
category: selected
permalink: /publication/paper-title
excerpt: "[One-sentence summary of the paper.]"
date: 2026-05-26
venue: "[Venue / arXiv / Under Review]"
paperurl: "#"
citation: "..."
```

注意：

- `collection: publications` 不要改。
- `permalink` 决定最终 URL。
- `category: selected` 会进入 `_config.yml` 里定义的 selected publication 分组。

### 顶部导航

改：

```text
_data/navigation.yml
```

当前是：

```yaml
main: []
```

所以顶部几乎没有导航链接。想显示 CV 和 Publications，可以改成：

```yaml
main:
  - title: "Publications"
    url: /publications/
  - title: "CV"
    url: /cv/
```

内部链接会自动拼上 `/Academic` 前缀，不需要写成 `/Academic/cv/`。

### 静态文件

PDF、简历、补充材料等可以放：

```text
files/
```

图片放：

```text
images/
```

页面里引用时优先用站点相对路径，避免硬编码本机路径。

## 3. 改完后怎么发布

正常流程：

```sh
git status
git add <changed-files>
git commit -m "Update academic homepage"
git push origin main
```

push 后不需要手动上传 HTML。GitHub Pages 会自动构建并部署。

线上更新通常需要几十秒到几分钟。GitHub Pages/CDN 也可能有短时间缓存，如果刚 push 后没看到变化，等一会儿再刷新。

## 4. 本地预览

### 方式 A：Ruby/Jekyll

安装依赖后：

```sh
bundle install
bundle exec jekyll serve
```

然后访问：

```text
http://127.0.0.1:4000/Academic/
```

如果本机缺 Bundler，可以先装对应版本：

```sh
gem install bundler:2.4.19
```

### 方式 B：Docker

仓库自带 Docker 配置：

```sh
docker compose up
```

然后访问：

```text
http://127.0.0.1:4000/Academic/
```

Docker 会用 `_config.yml,_config_docker.yml`，其中 `_config_docker.yml` 把本地 `url` 改成：

```yaml
url: "http://127.0.0.1:4000"
```

这样本地预览时资源路径会更合理。

## 5. 不要直接编辑的目录

不要把这些当源码改：

```text
_site/
_local/
.sass-cache/
```

它们是本地构建或缓存产物。真正要维护的是 `_pages/`、`_publications/`、`_config.yml`、`_data/`、`images/`、`files/` 等源码/内容文件。

当前本地有未跟踪目录：

```text
_local/
assets/pictures/
```

`_local/` 是本地构建产物，不应该 commit。`assets/pictures/` 是用户添加的图片资源，可以 commit；但如果图片没有被任何页面或配置引用，发布后只是变成可访问的静态文件，不会改变页面显示。

## 6. 常见问题

### 为什么 URL 里有 `/Academic/`？

因为这是普通仓库 `ElysiaFollower/Academic` 的 GitHub Pages project site。GitHub Pages 会把它挂到：

```text
https://elysiafollower.github.io/Academic/
```

这不是主博客 router 的子页面，而是 GitHub Pages 平台层面的 repo 路由。

### 我需要自己生成 HTML 吗？

通常不需要。这个仓库目前用 GitHub Pages 内置 Jekyll 构建。你改 Markdown/YAML 后 push，GitHub 会自动构建 HTML。

### 什么时候需要 GitHub Actions？

这个 Academic 小站暂时不需要。它是标准 Jekyll/AcademicPages 站点，当前机制足够简单。

如果以后要改成 Vite、Astro、Hexo、React/Vue static export，或者想完全控制构建环境，再迁移到 GitHub Actions 自定义构建。

### 为什么不要乱改 `baseurl`？

因为 project site 不在域名根路径，而在 `/Academic/`。如果 `baseurl` 配错，页面可能还在，但 CSS、JS、图片、内部链接会坏。

## 7. 最小维护心法

日常维护只记这几件事：

```text
改首页：_pages/about.md
改个人信息：_config.yml
改 CV：_pages/cv.md
改论文：_publications/
改导航：_data/navigation.yml
改完发布：commit + push origin main
不要手改：_site/ 和 _local/
```
