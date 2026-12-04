# 本地工具门户

这是五个单文件 HTML 工具的统一静态入口，适合部署到 GitHub Pages、Cloudflare Pages、Netlify 等静态托管服务。

## 目录

- `index.html`：固定入口页
- `version.json`：版本检测文件
- `tools/`：五个工具的独立 HTML 文件
- `.github/workflows/deploy-pages.yml`：GitHub Pages 自动发布配置

## 更新工具

1. 替换 `tools/` 中对应的 HTML 文件。
2. 修改 `version.json` 中的 `version` 和 `releasedAt`。
3. 提交并推送到 Git 仓库。
4. 静态托管服务自动发布，用户打开固定网址后会看到更新提示。

每个工具仍然独立运行。工具里的草稿、记录和设置是否同步，取决于工具自身的存储方式；当前版本主要使用浏览器本地存储，不会自动跨用户同步。

## 发布到 GitHub Pages

在 GitHub 创建一个仓库后，在本目录执行：

```bash
git remote add origin https://github.com/你的用户名/你的仓库名.git
git commit -m "发布工具门户"
git push -u origin main
```

仓库的 **Settings → Pages** 中选择 **GitHub Actions**。之后固定入口通常是：

```text
https://你的用户名.github.io/你的仓库名/
```

以后只要替换 `tools/` 中的文件、递增 `version.json`，再提交并推送，GitHub Actions 就会自动重新发布。
