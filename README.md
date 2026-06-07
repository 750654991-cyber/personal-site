# Personal Site

个人信息网站，当前是纯静态 HTML，可以直接部署到 Cloudflare Pages。

## 本地预览

直接用浏览器打开 `index.html` 即可；如果想模拟线上路径，可以在项目根目录运行：

```sh
python3 -m http.server 8788
```

然后访问 `http://localhost:8788`。

## Cloudflare Pages 部署

推荐使用 GitHub 仓库连接 Cloudflare Pages：

1. 把本仓库推送到 GitHub。
2. 在 Cloudflare Dashboard 进入 `Workers & Pages`。
3. 选择 `Create application` -> `Pages` -> `Import an existing Git repository`。
4. 选择这个仓库，并使用以下构建设置：

| 配置项 | 值 |
| --- | --- |
| Production branch | `main` |
| Build command | `exit 0` |
| Build output directory | `/` 或 `.` |

这是纯静态站点，不需要安装依赖，也不需要构建步骤。部署后，Cloudflare 会提供一个 `*.pages.dev` 域名；以后推送到 `main` 分支会自动更新线上网站。

## 页面

- `/`：个人主页
- `/resume`：网页版简历
- `/cv`：跳转到网页版简历
- `/404.html`：页面未找到时显示
