# passingby000.github.io

个人博客源码，使用 [Hugo](https://gohugo.io/) + [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 构建，GitHub Actions 自动部署到 GitHub Pages。

在线地址：https://passingby000.github.io/

## 目录

- `hugo.yaml`：站点配置
- `content/`：文章与页面（Markdown）
- `themes/PaperMod/`：主题（MIT 许可，取自 master 分支 commit 8915664，2026-12-19）
- `.github/workflows/hugo.yaml`：自动构建并部署

## 本地预览

需要 Hugo extended 0.172.4 或兼容版本：

```powershell
hugo server -D
```

打开 http://localhost:1313/ 查看。

## 写新文章

在 `content/posts/` 下新建 Markdown 文件，写好头部的标题和日期，提交并推送到 `main` 分支，GitHub Actions 会自动上线。
