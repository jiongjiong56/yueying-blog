# 上线步骤

目标：`https://yueying.tech` 能打开，零成本、零备案、`git push` 自动部署。

---

## 第 0 步：确认三个账号（10 分钟）

| 账号 | 用途 | 备注 |
|---|---|---|
| GitHub | 存源码，触发自动构建 | 已有就跳过 |
| Cloudflare | 托管站点 + 接管 DNS | 免费注册 |
| 阿里云 | 域名 `yueying.tech` 的注册商 | 已有 |

不需要买服务器，也不需要备案——站点托管在 Cloudflare 的全球节点，不在中国大陆，不触发备案义务。

---

## 第 1 步：推到 GitHub（10 分钟）

在 GitHub 新建一个仓库，名字随意，比如 `yueying-blog`，**不要**勾选 README / .gitignore（本地已经有了）。

然后在本地执行：

```bash
cd D:/Development_Workspace/yueying-blog

git init
git add .
git commit -m "init: 月影的技术笔记"

# 换成你自己的仓库地址
git remote add origin https://github.com/<你的用户名>/yueying-blog.git
git branch -M main
git push -u origin main
```

公开或私有都可以。私有仓库 Cloudflare Pages 也能连（需要授权）。

---

## 第 2 步：Cloudflare Pages 接仓库（10 分钟）

1. 登录 Cloudflare → 左侧 **Workers & Pages** → **Create** → **Pages** → **Connect to Git**
2. 授权 GitHub，选中刚才那个仓库 → **Begin setup**
3. 填写构建配置，**这三项必须一字不差**：

| 字段 | 值 |
|---|---|
| Framework preset | `Hugo` |
| Build command | `hugo --minify --gc` |
| Build output directory | `public` |

4. 展开 **Environment variables (advanced)**，加一条：

| 变量名 | 值 |
|---|---|
| `HUGO_VERSION` | `0.170.1` |

> **这一步最容易漏。** Cloudflare 默认的 Hugo 版本比较旧，而 PaperMod 要求 ≥ 0.158，版本不够会直接构建失败，报错通常是 `can't find layout` 或 `_partials` 相关。

5. 点 **Save and Deploy**，等 1–2 分钟。

部署完会给你一个 `xxx.pages.dev` 的地址。**先点开它**，检查首页、文章页、归档页是否正常。如果这里就是 404 或样式丢失，先别急着绑域名，回头查看构建日志。

---

## 第 3 步：把 yueying.tech 接过来（10 分钟 + 等待生效）

### 3.1 先删掉旧的解析记录

登录阿里云 → 域名控制台 → `yueying.tech` → 解析设置。

**删掉这两条 A 记录**（`@` 和 `www` 都指向 `101.132.171.101` 的那两条）。

原因：那个 IP 是阿里云大陆机房，域名指过去就必须备案。不删掉，切换期间会出现「有时打得开有时打不开」的诡异状态。

### 3.2 在 Cloudflare 添加站点

1. Cloudflare 首页 → **Add a site** → 输入 `yueying.tech` → 选 **Free** 套餐
2. Cloudflare 会扫描现有 DNS，扫到的记录可以保留或删掉（A 记录已在上一步删了，这里应该是空的）
3. 记下它给你的**两个 nameserver 地址**，形如 `xxx.ns.cloudflare.com`

### 3.3 在阿里云改 NS

阿里云 → 域名控制台 → `yueying.tech` → **DNS 修改** → 改成 Cloudflare 给的那两个地址。

- 域名仍然在阿里云续费，改的只是「谁来解析」
- 生效时间一般 10 分钟到 2 小时，最长 24 小时
- Cloudflare 会发邮件通知「站点已激活」

### 3.4 绑定自定义域

Cloudflare → Workers & Pages → 你的项目 → **Custom domains** → **Set up a custom domain** → 输入 `yueying.tech` → 确认。

再把 `www.yueying.tech` 也加一次（Cloudflare 会自动建 CNAME）。

HTTPS 证书自动签发，几分钟内生效，不用管。

---

## 第 4 步：改一处配置

`hugo.yaml` 第一行的 `baseURL` 已经是 `https://yueying.tech/`，如果最终域名不同，改这一行再 push 一次即可。

```yaml
baseURL: "https://yueying.tech/"
```

> 如果 `baseURL` 和实际访问域名不一致，表现是：页面能打开，但 CSS 全部 404、样式全丢。看到「白底黑字无排版」，先查这里。

---

## 第 5 步：之后每次更新

```bash
cd D:/Development_Workspace/yueying-blog

# 1. 新建文章
hugo new content content/posts/2026-12-01-new-post.md

# 2. 本地预览
hugo server -D

# 3. 写完发布
git add .
git commit -m "post: 新文章标题"
git push
```

push 之后 Cloudflare 自动构建，约 1 分钟上线。

---

## 常见故障对照

| 现象 | 原因 | 处理 |
|---|---|---|
| 构建失败，日志提到 `_partials` / `layout not found` | Hugo 版本低于主题要求 | 检查 `HUGO_VERSION` 环境变量是否设为 `0.170.1` |
| 站点能开但完全没有样式 | `baseURL` 与实际域名不符 | 改 `hugo.yaml` 的 `baseURL` 后重新部署 |
| 文章不出现 | front matter 里 `draft: true` | 改成 `false` |
| 中文摘要被截断成乱码 | 未开启中文分词 | 确认 `hugo.yaml` 里 `hasCJKLanguage: true` |
| 域名打不开 | NS 还没生效 | `nslookup yueying.tech` 看返回的 NS 是不是 Cloudflare |
| 打开是阿里云的页面 | 旧的 A 记录没删 | 回第 3.1 步 |

---

## 不需要做的事

- ❌ **不用备案**。Cloudflare 节点在境外，域名也不是指向大陆服务器。
- ❌ **不用买服务器**。静态站点没有进程要跑。
- ❌ **不用管证书**。Cloudflare 自动续。
- ❌ **不用配 CI**。Pages 自带构建。

那台阿里云轻量（`101.132.171.101`）留着跑 Docker / ES / Qdrant 练习更合适，别再往上放网页。
