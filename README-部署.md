# mie · 羊村牧场 —— 独立 H5 部署说明

包内文件（共 4 个）：

- `index.html` 主站，单文件应用（内联样式/脚本）
- `music/yangyang-xinyuan.mp3`
- `music/xingguang.mp3`
- `admin.html` 留言墙后台（口令 356656）

## 特点

- 不依赖豆包容器：任何静态托管都能跑，微信/抖音内置浏览器也能直接打开。
- 二维码自动跟随当前域名：分享卡上的码按页面地址现生成，换域名不用重做码。
- 数据仍在 Supabase（`jwqbdrwnrnwxgvwthsua`），换前端不影响已有留言。

## 三种上线方式

1. **阿里云 OSS / 腾讯云 COS**（国内最快）
   新建 Bucket → 上传整个 `h5` 目录 → 开启静态网站托管 → 绑定域名 → 把「默认首页」设为 `index.html`。

2. **Vercel / Netlify / Cloudflare Pages**（免费、免备案域名）
   新建项目 → 直接拖入 `h5` 目录或连 Git 仓库 → 发布根目录选 `/` → 拿到 `xxx.vercel.app` 之类地址。

3. **自己的服务器**
   把 `h5` 目录传到站点根目录即可，Nginx 无需额外配置。

## 上线后要改的一处

后台 `admin.html` 里的 Supabase 地址与 anon key 已写死，与主站同一套，无需改。
若之后绑定自有域名，主站与后台都不用改代码，二维码会自动指向新域名。

## 传播建议

- 抖音主页/评论区只放这一个短链，别再放 doubao.link。
- 微信里发卡片图时，图上的码已指向当前域名。

---

## 当前线上（2026-12-09）

- 主站：GitHub Pages · `https://35665673.github.io/mie-yangcun/`
- 后台：`https://35665673.github.io/mie-yangcun/admin.html`（口令 `356656`）
- 仓库：`github.com/35665673/mie-yangcun`（公开库，Pages 从 `main` 根目录发布）
- 更新方式：本地改完 `h5/` 后执行 `GH_TOKEN=ghp_xxx ./deploy-github.sh`，或直接把文件拖到 GitHub 网页上传
- 已加 `.nojekyll`：GitHub 不再跑 Jekyll，静态文件原样发布
- 免费额度：公开库 Pages 不计构建次数、不限流量，仓库与 Pages 对公开库永久免费

旧站（Netlify `mie-yangcun.netlify.app`）保留作备份，额度用完后会自动暂停，不影响主站。

---

## 唯一版本规则（2026-12-09 定）

- 唯一地址：`https://35665673.github.io/mie-yangcun/`（后台 `/admin.html`，口令 `356656`）
- 页面里的 `SITE_URL` 写死为这个地址：分享卡二维码、复制链接、微信文案、抖音文案全部从它生成
- 其它入口一律做成跳转页，不再各留一份：
  - 豆包主站 `app_17kgwxz1nte` → 跳转
  - 豆包后台 `app_17kk38zqw1p` → 跳转
  - Netlify `mie-yangcun.netlify.app` → 跳转
- 所以以后只改 `h5/`，跑 `GH_TOKEN=ghp_xxx ./deploy-github.sh` 一次即可，不再需要发豆包版
- 改地址时只改两处：`h5/index.html` 的 `SITE_URL`、`doubao-redirect.html` / `doubao-admin-redirect.html` 里的 `TARGET`
