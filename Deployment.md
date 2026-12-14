# 部署指南：构建模式、静态托管、主题定制与诚实边界

> **最重要的一节是“选构建模式”。** 这个项目的 `npm run build` 继承自托管应用平台：默认产物会注入平台遥测与 `{{占位符}}`，不能原样当公开网站发出去；推荐先了解 A/B/C 三种形态，再选静态托管或离线单包。

本页以 [DEPLOYMENT.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/DEPLOYMENT.zh-CN.md)、[CUSTOMIZATION.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/CUSTOMIZATION.zh-CN.md)、[THIRD-PARTY-NOTICES.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/THIRD-PARTY-NOTICES.zh-CN.md)、`scripts/build.sh`、`scripts/strip-platform-telemetry.mjs`、`vite.config.ts`、`index.html` 等文件为准。快照为提交 `82a6506`；**编写 Wiki 时未实际构建或部署**，以下“实测”均为转述仓库文档记录。

**本页目录**

- [环境要求](#环境要求)
- [构建模式 A / B / C（先读）](#构建模式-a--b--c先读)
- [组装可部署目录](#组装可部署目录)
- [托管到静态主机](#托管到静态主机)
- [GitHub Pages 与离线/文件协议](#github-pages-与离线文件协议)
- [子路径部署（含代码与文档不一致的警告）](#子路径部署含代码与文档不一致的警告)
- [环境变量与配置速查](#环境变量与配置速查)
- [自定义主题、字体、底图与品牌](#自定义主题字体底图与品牌)
- [静态托管上的已知控制台噪音](#静态托管上的已知控制台噪音)
- [排错表](#排错表)
- [上线前检查清单](#上线前检查清单)
- [哪些是实测、哪些未验证](#哪些是实测哪些未验证)

---

## 环境要求

| 要求 | 版本 / 说明 | 依据 |
|---|---|---|
| Node.js | **20+**；部署教程记录实测 **22.23.4**（Vite 8 需要较新 Node）。`package.json` 未声明 `engines` | README、DEPLOYMENT |
| npm | **10+**；实测 10.9.9 | 同上 |
| Bash | 任意；`npm run build` = `bash scripts/build.sh`，`test:gate` = `bash scripts/test-gate.sh`。Windows 请用 Git Bash / WSL | 同上 |
| 磁盘 | 约 1.5 GB（依赖 + 构建产物） | DEPLOYMENT |
| 网络 | 安装依赖、运行时地图瓦片、Google Fonts、部分 Wikimedia 图片 | 文档与源码 |

安装与锁文件修复（`EINTEGRITY`）已在[快速开始](Getting-Started)说明：当前 `package-lock.json` 的 812 条 `resolved` 全部指向 `https://registry.npmjs.org`，`.npmrc` 也指向它。若你在原平台重新生成锁文件，参考部署教程 §1.1 的 Python 替换脚本修主机名（不要动版本与 integrity）。

---

## 构建模式 A / B / C（先读）

上游 Vite preset（`@lark-apaas/coding-preset-vite-react`）支持三种形态完全不同的产物，**它们不可互换**。部署教程称这是全文最重要的一节。

| 模式 | 命令 | 代码分割 | 平台遥测 | 适用 |
|---|---|---|---|---|
| **A. 平台默认** | `npm run build` | 有（文档表格记 107 个 JS chunk） | **会注入 4 个脚本与占位符** | 公开托管**别直接用** |
| **B. Standalone** | `MIAODA_BUILD_TARGET=standalone npm run build` | **无**，单个约 7.3 MB IIFE | 不注入 | `file://` 双击、离线 U 盘副本 |
| **C. 干净 Web 构建**（推荐公开网站） | `MIAODA_FONTS_MIRROR_OFF=1 npm run build` 然后 `node scripts/strip-platform-telemetry.mjs` | 保留（§4.3 记“当前 109 个 JS chunk”；文档另有 107 的说法，见下） | 被剥离脚本移除 | 任意静态网站托管 |

### 模式 A：平台默认（不要不处理就公开）

```bash
npm run build
```

部署教程记录：代码分割正确，但 `index.html` 会被注入四个平台脚本：

1. 外链性能 SDK（`sf3-scmcdn-cn.feishucdn.com`）；
2. Slardar APM 引导（`lf3-short.ibytedapm.com`）；
3. Tea / LogAnalytics 采集（`lf3-cdn-tos.bytescm.com`）；
4. `viewContext` 块（`window.appId = "{{appId}}"` 之类占位符）。

并在静态 HTML 中留下 `{{appName}}`、`{{appDescription}}`、`{{appAvatar}}`——平台在服务端渲染时替换；静态托管不处理的话浏览器标签页会真的显示 `{{appName}}`。**要么走模式 C 的剥离，要么向用户披露遥测；别悄悄把访客数据发给字节的分析端点。**

> **当前 `vite.config.ts` 的补充：** 它用 `define` 把客户端常量 `process.env.MIAODA_BUILD_TARGET` 默认设为 `'standalone'`（除非外部已设该环境变量）。这只影响 `AppContainer` 是否渲染“妙搭生成”水印，不改变真实打包目标。因此 `npm run build` 水印会被隐藏，但默认模式仍可能注入遥测/占位符——不要因为看不到水印就以为产物干净。

### 模式 B：standalone 单包

```bash
MIAODA_BUILD_TARGET=standalone npm run build
```

文档记录实测：退出码 0；产物 HTML **不含**任何平台主机；代价是故意关掉代码分割，生成**单个 7,308,509 字节的 `index.js`**（IIFE），没有别的 JS 资源，以便 `file://` 直接打开（ES module 在 opaque origin 下会被 CORS 拦）。

- 适合：离线副本、U 盘演示、需要单文件分发的场合。
- 不适合：公开网站。22 个中文正文分片、四个视图 chunk、首屏预算全部内联进一个 7.3 MB 下载里，懒加载与首屏门禁不再适用。
- 即使离线打开，**地图仍需联网**：Esri 瓦片没有打进产物。

### 模式 C：干净 Web 构建（推荐）

```bash
MIAODA_FONTS_MIRROR_OFF=1 npm run build
node scripts/strip-platform-telemetry.mjs
```

部署教程记录的处理输出：

```
[strip-telemetry] 已回填 6 处平台占位符（appName / appDescription / appAvatar）
[strip-telemetry] 已移除 4 个平台脚本
[strip-telemetry] 7602 → 5309 字节（-2293）
[strip-telemetry] ✓ 复核通过：产物中已无平台遥测主机
```

剥离脚本实际做三件事，缺一不可（对照当前 `scripts/strip-platform-telemetry.mjs`）：

1. 删除匹配平台遥测/上下文特征的 `<script>` 块（`sf3-scmcdn-cn.feishucdn.com`、`ibytedapm.com`、`bytescm.com`、`LogAnalyticsObject`、`slardarScript`、`window.appId`、`window.tenantId`），保留 `application/ld+json` 结构化数据；
2. 回填 `{{appName}}` / `{{appDescription}}` / `{{appAvatar}}` 为本项目真实值（当前写死为「全球历史全景 · 人类文明时间地图」等；fork 改名时记得同步修改脚本里的映射）；
3. 把三处平台字体镜像 `https://miaoda.feishu.cn/fonts` 改写成 Google Fonts 官方源，并补 `fonts.gstatic.com` 的 preconnect。

处理后 `index.html` 引用的外部主机只剩 `fonts.googleapis.com`、`fonts.gstatic.com`（字体）与 `schema.org`（JSON-LD 标识符，不发网络请求）。脚本幂等：跑两次安全，第二次报告“产物已是干净的”；若仍残留 `feishucdn.com`、`ibytedapm.com`、`bytescm.com`、`miaoda.feishu.cn` 会以 exit 2 退出并警告。

**关于字体镜像环境变量：** 部署教程明确记录 `MIAODA_FONTS_MIRROR_OFF=1` 实测**并不会移除**那三条 `<link>`（两条 preconnect、一条 stylesheet）——保留它只为将来平台修好后自然衔接，真正生效的是 strip 脚本里的改写。如果你的网络访问不了 Google Fonts，请自托管字体（见本文“自定义主题、字体”与 CUSTOMIZATION §4）。文档在第三方声明里也建议独立部署带该变量构建；当前事实是：它可以带着，但别依赖它单独解决镜像问题。

**关于 chunk 数：** DEPLOYMENT 同一篇文档的概览表与第五节写“107 个 JS chunk”，§4.3 写“当前 109 个 JS chunk”；CHANGELOG 1.0.0 的实测表写 107，未发布条目写 109。这可能是不同时间点或不同设备/代码状态下的测量；本 Wiki 未构建，无法裁决。请以自己构建后实际 `assets/` 里的文件数为准，不要把 107 或 109 当成硬性断言。

---

## 组装可部署目录

`build.sh` 按平台 CDN 约定把 HTML 与资源分到不同文件夹；普通静态托管必须合并。部署教程给的命令：

```bash
mkdir -p site
cp -R dist/output/.          site/
cp -R dist/output_resource/assets  site/assets
```

得到的结构（文档记录）：

```
site/
├── index.html
├── favicon.svg
├── icons.svg
├── routes.json
└── assets/          # JS chunks + CSS（可能还有 size-report.txt 等产物文件）
```

- 文档记录总量约 **26 MB（未压缩）**；开启 gzip/brotli 后传输量小得多，且正文分片按需加载。注意该记录文字仍写“261 万字”，实际中文正文净量约 81 万汉字（810,738）；26 MB 是当时测量值，本 Wiki 未重新称重。
- `index.html` 用**绝对路径 `/assets/...`** 引用资源；站点放子路径会失效，见下文。
- `build.sh` 还可能生成 `dist/output_static/`（来自 `shared/static/`，排除代码文件）与 `dist/output_capabilities/`（来自 `shared/capabilities/`）。当前仓库这两个目录都只是 README 占位，没有实际业务静态资源；若你 fork 后放入真实内容，按平台说明决定是否随站点分发。
- 若你只跑底层 `npx vite build` 而未走 `build.sh`，产物在 `dist/client/`（build.sh 不会留下它）；门禁 `bundle-gzip-gate.test.ts` 在两个目录中选较新的一个，`bundle-gate.test.ts` 和 `build-artifact.test.ts` 则只认 `dist/output_resource/assets`。正式流程请用 `npm run build` / `npm run test:gate`。

---

## 托管到静态主机

把 `site/` 上传到任意静态托管即可：Nginx、Apache、Caddy、S3+CloudFront、Cloudflare Pages、Netlify、Vercel、GitHub Pages，或开启静态网站功能的对象存储。文档列出的两个**硬要求**：

1. **未知路由回落到 `index.html`（SPA fallback）**：应用使用客户端路由。虽然当前主界面只有根页与 404，`BrowserRouter` 仍需要主机把未知路径交给 HTML。
2. **开启 gzip 或 brotli**：正文分片等文本资源压缩率很高；否则首次/切视图加载会明显更慢。

### Nginx 示例（来自部署教程）

```nginx
server {
    listen 80;
    server_name history.example.com;
    root /var/www/human-history-atlas;
    index index.html;

    gzip on;
    gzip_types text/css application/javascript application/json image/svg+xml;
    gzip_min_length 1024;

    location /assets/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

- 资源文件名带内容哈希，所以 `/assets/` 设长期 `immutable` 缓存是安全的。
- **唯独 `index.html` 不能 `immutable` 缓存**：每次部署后正是它指向新的哈希文件；若被长期缓存，用户会加载旧 HTML 引用已不存在的 chunk，触发分片加载失败自愈/报错。
- HTTPS、HTTP/2 等属于常规主机配置，文档示例未展开。

### 本地冒烟测试

```bash
cd site && python3 -m http.server 8901
# 打开 http://127.0.0.1:8901/
```

文档记录实测：应用完整渲染——时间轴、时代目录计数（10 / 80 / 173 / 246 / 108 / 70 / 76）、四个视图按钮、主题切换器、语言切换器都在。`python3 -m http.server` **没有 SPA fallback**，所以深链会 404；这是测试服务器局限，不是构建问题，从根路径进去导航正常。

---

## GitHub Pages 与离线/文件协议

### GitHub Pages（文档给出的注意事项）

DEPLOYMENT §6.3 专门说明：

- Pages 默认从子路径 `/<repo>/` 提供服务，这会让产物里绝对的 `/assets/` 引用失效。两条路：
  - 绑定**自定义域名**（从站点根提供服务，最省事），或
  - 带 base path 重新构建，见“子路径部署”。
- Pages 没有 SPA fallback；需要加一个内容等同 `index.html` 的 `404.html`（例如拷贝 `site/index.html` 为 `site/404.html`），这样未知路径加载应用而不是 Pages 默认 404 页。

> 仓库**没有**为 Pages 提供现成的 GitHub Actions 工作流（`.github/` 只有 issue 与 PR 模板）。上述是文档指导的手工做法，不是已验证的自动化流水线。默认项目站点是子路径部署，请先读下一节的代码风险。

### 离线 / `file://`

1. 用**模式 B**（`MIAODA_BUILD_TARGET=standalone npm run build`）构建；
2. 按上一节合并出 `site/`；
3. 直接双击/打开 `site/index.html`，不需要服务器；
4. 接受约 7.3 MB 单 JS 包、没有懒加载的代价；
5. **地图仍需联网**，Esri/CARTO 瓦片与外部图片不在包内；字体若仍指向 Google Fonts 也需联网或自托管。

另外当前 `HomePage.tsx` 注释说明：部署环境 CDN 对静态资源做 302 重定向，浏览器禁止注册重定向后的 service worker，因此项目**没有启用离线缓存/PWA**；不要指望访问过一次后离线打开。

---

## 子路径部署（含代码与文档不一致的警告）

部署教程 §7 给的做法是在 `https://example.com/history/` 这种子路径部署：

```bash
CLIENT_BASE_PATH=/history MIAODA_FONTS_MIRROR_OFF=1 npm run build
node scripts/strip-platform-telemetry.mjs
```

并说明：`scripts/build.sh` 把 `MIAODA_APP_ID` 映射成 `CLIENT_BASE_PATH=/app/<id>`；**“直接设 `CLIENT_BASE_PATH` 会覆盖它”**。上传前先确认产出的 `index.html` 引用的是 `/history/assets/...`，并让主机的前缀处理保持一致。

> **⚠ 重要：当前 `scripts/build.sh` 与这段说明不一致（本 Wiki 静态阅读发现，未实际构建验证）。**
>
> `scripts/build.sh` 当前包含：
>
> ```bash
> export CLIENT_BASE_PATH="${MIAODA_APP_ID:+/app/$MIAODA_APP_ID}"
> ```
>
> 这是一条**无条件覆盖导出**：如果只按文档设置 `CLIENT_BASE_PATH=/history` 而没有设置 `MIAODA_APP_ID`，该表达式会展开为空字符串，直接设置的值会被清空；只有设置 `MIAODA_APP_ID` 时才会得到 `/app/<id>`。按代码字面，文档 §7 的命令无法得到 `/history` 的 base path。可能的处理方式（均需自行核对当前代码与产物，本 Wiki 未代改、未验证）：
>
> - 设置 `MIAODA_APP_ID`，让脚本生成 `/app/<id>` 的 base，并确认这就是你实际托管路径 / 网关前缀；
> - 或在你的 fork 中把 `build.sh` 改为优先保留已有的 `CLIENT_BASE_PATH`（例如仅当它为空时才由 `MIAODA_APP_ID` 推导）；
> - 或按你们自己的构建流程显式配置 Vite base 与 `CLIENT_BASE_PATH`，然后检查 `dist/output/index.html` 中引用的资源前缀是否为期望值，再上传。
>
> 在任何子路径（含默认 GitHub Pages 项目站点）上线前，**务必先检查构建产物里的 `/assets/...` 前缀**，不要只凭命令照抄。路由 basename 读取的是 `process.env.CLIENT_BASE_PATH`，所以 HTML 资源前缀与 React Router basename 必须一致。

---

## 环境变量与配置速查

| 变量 | 设置位置 | 默认值 / 行为 | 用途与注意 |
|---|---|---|---|
| `MIAODA_BUILD_TARGET` | 构建命令 | 未设时 `vite.config.ts` 把客户端常量默认为 `standalone`（隐藏水印） | 设为 `standalone` 时真实产物变成单包离线模式；模式 B 专用 |
| `MIAODA_FONTS_MIRROR_OFF` | 构建命令 | 未设 | 意图关闭平台字体镜像；**实测文档记录它单独不生效**，仍需 strip 脚本改写；带上无害 |
| `CLIENT_BASE_PATH` | `build.sh` 导出 / `index.tsx` 读取 | 空（则 `"/"`） | 站点子路径；但当前 `build.sh` 会按 `MIAODA_APP_ID` 覆盖它，见上节警告 |
| `MIAODA_APP_ID` | 平台/构建命令 | 未设 | `build.sh` 映射为 `CLIENT_BASE_PATH=/app/$MIAODA_APP_ID` |
| `MIAODA_RESOURCE_CDN_PREFIX` | 平台/构建命令 | 未设→`ASSETS_CDN_PATH="/"` | assets 的 CDN 前缀（交给 preset） |
| `MIAODA_STATIC_CDN_PREFIX` | 平台/构建命令 | 未设→空 | 导出为 `STATIC_ASSETS_BASE_URL` |
| `NODE_ENV` | 构建命令 | 构建脚本默认 `production` | 常规构建环境变量 |
| `CLIENT_DEV_PORT` | `scripts/dev.mjs` 读取 | `8001` | 开发端口；仅在 `npm run dev` 生效 |
| `LOG_DIR` | `scripts/dev.mjs` 读取 | `logs` | 开发日志目录（`client.std.log`） |
| `SKIP_GIT_HOOKS` | git 提交环境 | 未设 | 设为 `1` 让 pre-commit 直接跳过（不推荐常规使用） |

- 应用代码里没有要求 API key、数据库 URL 或账号凭据。Esri 公开瓦片端点在当前源码中直接使用；商业/高流量公开部署前应自行向 Esri 核实许可，或换底图。
- `.gitignore` 忽略 `.env.local`；仓库没有 `VITE_*` 应用环境变量清单或 `.env.example`。不要凭空假设存在某个必需变量。
- `vite.config.ts` 别名 `@` → `src`、`@shared` → `shared`；`index.html` 里是页面标题、描述、Open Graph、Twitter Card、JSON-LD（`WebApplication` + `CollectionPage`，`numberOfItems: 763`）与 Google Fonts `<link>`；`public/favicon.svg`、`public/icons.svg` 会被原样复制。当前 `index.html` 已把过时的 747 节点修正为 763，并移除了此前虚构的 `aggregateRating` 与不存在的 `twitter:site`。

---

## 自定义主题、字体、底图与品牌

完整教程见仓库 [CUSTOMIZATION.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/CUSTOMIZATION.zh-CN.md)；这里列要点与当前源码位置差异。

### 改五套主题 / 加第六套

- **当前源码位置：** 五套主题的 CSS 变量块在 `src/tailwind-theme.css`，选择器为 `html[data-theme="museum"]`、`ink`、`parchment`、`xuanzhi`、`bamboo`（由 `src/index.css` `@import`）。文档教程说在 `src/index.css`，照当前代码改实际文件即可。
- 调色：改对应变量块。加第六套：复制一块、给新 key、更新 `src/components/ThemeSwitcher.tsx` 的 `THEMES` 与 `THEME_EN`（以及 `en-US.ts` / `zh-CN.ts` 中 `theme.*` 文案），持久化键 `app-theme` 的校验也会接受新 id。
- **必须守住的约束：** 细线、焦点环、顶栏边框在每套主题下都达到 **WCAG 3:1**；半透明色要先与实际背景 alpha 合成再算比值。可用 `scripts/measure-theme-contrast.mjs` 从直接 vite 构建的 `dist/client/assets` 提取复算（先 `npx vite build`，不要先跑会删 `dist/client` 的 `build.sh`；脚本为开发工具，非 npm script）。
- **2px 形状语言：** `postcss-radius-normalize.cjs` 在构建期把 >2px 非圆形圆角改写为 2px；圆形语义值、`var(--radius-*)`、`calc(...)` 等豁免。想放宽需改插件——那是改产品身份，不是修 bug。

### 字体与自托管

- 当前 `index.html` 直连 Google Fonts 的 ZCOOL XiaoWei、Noto Sans SC、Noto Serif SC。字体以 OFL 1.1 发布但托管在 Google；加载会把访客 IP 发给 Google，对隐私/GDPR 或网络可达性有要求时自托管。
- 教程步骤：下载三个字族 WOFF2 → 放进 `public/fonts/` → 把 `index.html` 的 Google Fonts `<link>` 换成 `src/index.css` 或当前 `src/tailwind-theme.css` 中的本地 `@font-face`（并核对 `--font-*` 变量仍指向这些字族）→ 构建时带 `MIAODA_FONTS_MIRROR_OFF=1`（文档建议；但当前实测它不移除镜像 link，所以自托管后请检查产物 HTML 与 strip 脚本行为）。Noto CJK 很大，考虑按实际用字子集化。
- 平台镜像 `miaoda.feishu.cn/fonts` 公网可达，但独立部署一般不希望保留平台依赖；模式 C 的 strip 脚本会改写回 Google 官方源。

### 改地图底图

- 底图配置当前在 `src/pages/HomePage/MapView.tsx` 的 `BASEMAPS`：`satellite` 使用 Esri World Imagery URL 与署名串；另有 `dark`（CARTO dark_all，署名 “© OpenStreetMap contributors © CARTO”）。卫星模式下还加载 Esri 的 `World_Boundaries_and_Places` 参考注记层。`src/pages/HomePage/components/HistoryProjector.tsx` 也引用了 `arcgisonline`，换底图时**两处都检查**。
- 替换 URL 模板时同步更新署名串；**署名是法律/条款要求，不是客气**。换任何底图都要保留两条回归约束：地图容器 `isolation: isolate`、放映机弹层 `createPortal` 到 `document.body`。Esri 条款、CARTO/OSM 瓦片政策与自建瓦片各有要求，详见[许可与局限](Licensing-and-Limitations)。

### 换成另一座图谱（品牌与内容）

CUSTOMIZATION §7 的路线：

1. 替换 `src/data/history.ts` 与正文分片里的内容（以及实际存放节点的 `phase*.ts` 源头）；
2. 重新定义 `ERAS`、`CIVILIZATIONS`、`CATEGORIES`——其余筛选挂在三根轴上；
3. 更新 `index.html`：标题、描述、关键词、Open Graph、Twitter、JSON-LD（若重构 `strip-platform-telemetry.mjs` 的占位符回填，也同步那里的标题文案）；
4. 换 `public/favicon.svg`（注意 `index.html` 目前还内联了 data URI 图标，inject 的 favicon 有两处需一起改）；
5. 更新 `src/i18n/` 词典与 `ThemeSwitcher` 里的名称；
6. 如果“博物馆”隐喻不再合适，改主题名与文案。

四个视图、放映机、关联图、性能门禁与主题无关；任何**有年代、有分类、有坐标**的内容库都能用。别忘了 `LICENSE` / `LICENSE-CONTENT` 与第三方素材声明要随你的衍生版本保留与更新。

---

## 静态托管上的已知控制台噪音

即使摘掉遥测，普通静态主机控制台仍会出现以下错误。部署文档把它们列为**已知、非致命**（验证时实际观察确认功能正常）：

| 报错 | 原因 | 影响 |
|---|---|---|
| `Failed to init time offset: SyntaxError: Unexpected token '<'` | 平台 toolkit 请求服务器时间接口，静态主机返回 `index.html` | 无，回落本地时钟 |
| `Error fetching published app info` | 同上，取平台应用元信息 | 无 |
| `Log export failed: 501` | `@lark-apaas/client-toolkit-lite` 的 `logger` 发 POST 上报，静态主机拒绝 POST | 无，日志本就是尽力而为 |

要彻底消除需修改 toolkit 依赖本身，超出仓库范围。提交 bug 时请先对照此表，排除这些已知噪音再描述新问题。

---

## 排错表

| 症状 | 原因 | 处置 |
|---|---|---|
| 安装报 `EINTEGRITY` | 锁文件钉在不可达/不同步 registry | 见部署教程 §1.1；当前仓库锁文件已修复 |
| `bash: scripts/build.sh: cannot execute` 或找不到 bash | Windows 没有 Bash | 用 Git Bash / WSL；或临时直接 `npx vite build`（注意不含 build.sh 的完整分目录/资产整理步骤） |
| 标签页显示 `{{appName}}` | 使用模式 A 且未跑剥离脚本 | 构建后跑 `node scripts/strip-platform-telemetry.mjs` |
| 白屏，`/assets/*` 全 404 | HTML 与资源没合并到同一站点目录 | 按“组装可部署目录”合并；检查 `dist/output/index.html` 与站点路径 |
| 根路径正常、深链 404 | 没配 SPA fallback | 主机加 `try_files ... /index.html`；GitHub Pages 加 `404.html` |
| 放子目录后全 404 | 绝对 base path `/assets/` | 见“子路径部署”；**先核对 `build.sh` 对 `CLIENT_BASE_PATH` 的覆盖行为与产物 HTML** |
| 字体回落成系统衬线/无衬线默认 | Google Fonts 被墙或无法访问 | 自托管字体；只设 `MIAODA_FONTS_MIRROR_OFF=1` 不够（它不移除镜像 link） |
| 右下角出现“妙搭生成”水印 | 没走本仓库的 `vite.config.ts` | 使用本仓库配置即可：`define` 把客户端 build target 设为 `standalone`，`AppContainer` 据此不渲染水印（注意这不代表清理了遥测，见模式 A） |
| 地图瓦片空白 | 无网络、Esri/CARTO 不可达或被拦截 | 地图需联网，见第三方声明 |
| `test:gate` 报找不到产物 | 直接跑门禁而没构建，或目录不是预期布局 | 用 `npm run test:gate`（会先构建）或先 `npm run build` |
| 只有一个约 7 MB 的 `index.js` | 用了 standalone 模式 | 公开网站请改用模式 C；离线单包才用模式 B |
| 产物只有 `dist/client/`，没有 `dist/output/` | 只跑了 `npx vite build` 而非 `npm run build` | 用 `bash scripts/build.sh` 生成平台约定的分目录产物，或知悉门禁/部署差异 |
| 英文正文仍有中文 | 长文只译了 15/763 | 正常回退并显示提示卡；不是部署故障 |
| 控制台出现时间偏移/发布信息/日志上报错误 | 平台 toolkit 在静态主机请求不存在接口 | 见“已知控制台噪音”，非致命 |

---

## 上线前检查清单

改自[部署教程第十节](https://github.com/lxy0714/human-history-atlas/blob/main/docs/DEPLOYMENT.zh-CN.md)：

- [ ] `npm install` 退出码 0
- [ ] `npm test` 通过（文档旧基线 154；当前测试源静态为 171 个，以实际输出为准）
- [ ] `npm run lint` 通过（部署文档原清单未列，PR 清单有）
- [ ] `npm run build` 退出码 0
- [ ] `npm run test:gate` → 17 个门禁通过
- [ ] 跑过 `node scripts/strip-platform-telemetry.mjs`，输出含“✓ 复核通过”
- [ ] `index.html` 的 `<title>` 是真实文字，不是 `{{appName}}`
- [ ] `index.html` 中不含 `ibytedapm` / `bytescm` / `feishucdn` 主机（以及 `miaoda.feishu.cn` 字体镜像，除非你有意使用）
- [ ] HTML 与 `assets/` 已合并到同一个部署目录
- [ ] SPA fallback 已配置（Pages 用 `404.html`）
- [ ] gzip 或 brotli 已开启
- [ ] `index.html` 未被 `immutable` 长期缓存；`/assets/` 哈希资源可以长期缓存
- [ ] 若子路径部署：已实际检查产物中资源前缀与 `CLIENT_BASE_PATH` / Router basename 一致
- [ ] 已阅读第三方素材声明与许可（Esri、CARTO/OSM、Wikimedia、Google Fonts、npm 依赖），公开/商用前核对现行条款
- [ ] 在目标浏览器与 390px/1280px 实际打开验证过（尤其地图联网、字体、切换英文）

---

## 哪些是实测、哪些未验证

仓库近期提交说明是 `docs: sync coverage and deployment claims with what was actually measured`，各文档记录了作者在 2026-11-21 前后跑出的结果。本 Wiki **没有重跑**；下表把“文档记录的实测”与“仍有疑问/本快照未能确认”分开，部署前请自行在目标环境验证。

| 声明 | 状态（来自文档记录 / 本 Wiki 静态核对） | 备注 |
|---|---|---|
| `npm install`（修复后的锁文件）退出码 0 | 文档记录实测 | 本 Wiki 未运行；核对了 812 条 resolved 主机当前均指向 registry.npmjs.org |
| `npm test` 154 通过 / 16 文件、`test:gate` 17 通过 / 4 文件 | 文档记录为 1.0.0 时实测 | 当前测试源静态为 19 文件 / 171 用例单测 + 4 文件 / 17 用例门禁；CHANGELOG 未发布记录 171；未运行确认通过数 |
| `npm run build` 退出码 0 | 文档记录实测 | 分别有模式 A/B/C 的构建记录 |
| standalone：单文件 7,308,509 字节 IIFE，无平台主机 | 文档记录实测 | 仅 1.0.0 时数据；当前源码增加了关系/主题等改动，大小可能变化；本 Wiki 未构建称重 |
| 模式 C：移除 4 脚本、回填 6 占位符、`7602→5309` 字节、保留代码分割 | 文档记录实测（脚本输出） | JS chunk 数有 107 与 109 两种记录，请以实际构建为准 |
| 剥离脚本幂等、exit 2 残留校验、JSON-LD 保留 | 当前源码逻辑可见 | 本 Wiki 未运行；`node scripts/strip-platform-telemetry.mjs` 会修改 `dist/output/index.html` |
| `MIAODA_FONTS_MIRROR_OFF=1` 单独不生效 | 文档记录实测，脚本注释一致 | 需要 strip 脚本改写镜像 |
| 静态部署冒烟：应用完整渲染、时代计数 10/80/173/246/108/70/76 正确 | 文档记录实测 | 用 `python3 -m http.server` 根路径；不代表 GitHub Pages/子路径/其他主机测过 |
| GitHub Pages 自定义域名或 base 重建、加 `404.html` | 文档指导，**未记录实际在 Pages 上部署验证** | 默认项目站点子路径与 `build.sh` 的 `CLIENT_BASE_PATH` 行为冲突，务必先检查产物 |
| 子路径命令 `CLIENT_BASE_PATH=/history ... npm run build` | 文档 §7 声明；**当前 `build.sh` 静态阅读显示会被覆盖清空** | 未实测；高风险，详见专节 |
| 控制台三条报错非致命 | 文档记录在验证过程中实际观察确认 | 本 Wiki 未在静态主机运行验证 |
| 主题对比度 WCAG 3:1、顶栏下边框 3.21 | 文档记录实测（alpha 合成算法）；有测量脚本 | 本 Wiki 未重新计算 |
| 四大主视图英文态“零中文”（只剩 `史`） | 文档记录浏览器 DOM 实测（2026-11-21） | 专题子应用/详情长文/移动 Tab 未逐个实测 |
| 171 单测 + 17 门禁“全部通过” | CHANGELOG/README 记录；静态用例数与当前源码相符 | 本 Wiki 未运行，不能替作者保证在当前环境通过 |
| 文档称约 26 MB 未压缩产物体积 | 文档记录实测，但同段仍写“261 万字” | 语料净量已更正为约 81 万汉字；体积数字需按当前构建重新测量 |

**未实测 / 待确认清单：** 子路径部署实际命令是否有效、GitHub Pages 真实上线效果、其他 CDN/对象存储的 SPA fallback 与缓存配置、离线 `file://` 在当前版本上的实际表现、字体/瓦片在不同地区网络下的可用性、`build.sh` 与文档的其他漂移。请把本表当作风险清单，而不是部署保证。
