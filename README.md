# 零零后科技 — 官网前端

> **我们这一代人要用技术填平世间所有的饥饿与匮乏**

纯静态单页网站，无需构建工具。HTML / CSS / JS 全部内联在 `index.html` 中。

## 目录结构

```
genesis-front/
├── index.html              # 网站全部代码
├── 8097e13e...ab.png        # 图片资源
├── materials/
│   ├── effects/             # 视觉特效纹理
│   ├── masks/               # 遮罩贴图
│   └── wallhaven-*.jpg      # 背景图片
└── README.md
```

## CDN 依赖

- **Google Fonts** — Inter、Source Code Pro
- **KaTeX** v0.16.9 — 数学公式渲染

均通过 CDN 加载，部署环境需能访问外网。

---

## 部署到 Cloudflare Pages（推荐）

### 前置条件

- 一个 [Cloudflare](https://dash.cloudflare.com/) 帐号（免费即可）
- 代码已推送到 GitHub 或 GitLab 仓库

### 第一步：推送代码到 GitHub

如果还没有 Git 仓库：

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/<你的用户名>/genesis-front.git
git push -u origin main
```

### 第二步：在 Cloudflare 创建 Pages 项目

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)
2. 左侧导航栏点击 **Workers & Pages**
3. 点击 **Create** 按钮
4. 选择 **Pages** 标签页
5. 点击 **Connect to Git**

### 第三步：连接 GitHub 仓库

1. 首次使用会要求授权 Cloudflare 访问你的 GitHub，点击 **Authorize** 完成授权
2. 在仓库列表中找到并选择 `genesis-front`
3. 点击 **Begin setup**

### 第四步：配置构建设置

由于这是纯静态网站，**不需要任何构建步骤**，按如下填写：

| 配置项 | 填写内容 |
|--------|----------|
| **Project name** | `genesis-front`（或自定义，这将成为子域名的一部分） |
| **Production branch** | `main` |
| **Framework preset** | `None` |
| **Build command** | **留空**（不填任何内容） |
| **Build output directory** | `/`（或 `.`，表示项目根目录即为输出目录） |

> ⚠️ **关键点**：Build command 必须留空，Build output directory 必须是 `/` 或 `.`。因为没有打包步骤，Cloudflare 直接部署仓库根目录下的文件。

### 第五步：部署

1. 点击 **Save and Deploy**
2. 等待 Cloudflare 拉取代码并部署（通常 30 秒内完成）
3. 部署成功后会得到一个访问地址：`https://genesis-front.pages.dev`

### 第六步（可选）：绑定自定义域名

1. 进入 Pages 项目 → **Custom domains** 标签
2. 点击 **Set up a custom domain**
3. 输入你的域名，例如 `www.00make.com`
4. Cloudflare 会自动提示你添加 CNAME 记录：

   ```
   类型: CNAME
   名称: www（或 @）
   内容: genesis-front.pages.dev
   ```

5. 如果域名已经在 Cloudflare 管理，DNS 记录会自动添加
6. SSL 证书自动签发，无需手动配置

### 后续更新

每次向 `main` 分支推送代码，Cloudflare Pages 会**自动触发重新部署**：

```bash
git add .
git commit -m "Update content"
git push
```

推送后约 30 秒内新版本自动上线。在 Cloudflare Dashboard 可以查看每次部署的状态和日志。

### PR 预览（Preview Deployments）

向仓库提交 Pull Request 时，Cloudflare 会自动为该 PR 生成一个**独立的预览链接**（例如 `https://<hash>.genesis-front.pages.dev`），方便在合并前预览效果。

---

## 其他部署方式（简要）

| 方式 | 命令 / 步骤 |
|------|-------------|
| **本地预览** | 双击 `index.html` 或 `npx -y serve .` |
| **GitHub Pages** | Settings → Pages → 选择 `main` 分支 → `/ (root)` |
| **Vercel** | `npx -y vercel` 一键部署 |
| **Nginx** | 上传文件，`root` 指向项目目录，`index index.html` |

## License

© 零零后（北京）科技有限公司
