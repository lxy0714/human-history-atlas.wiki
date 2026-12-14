# 快速开始：把这座图谱跑在自己机器上

> **面向第一次上手的读者。** 本页只使用仓库 `package.json` 中真实存在的脚本与仓库文档记录的步骤；凡是文档没写死的（比如默认 URL），会明确说明依据。事实快照为提交 `82a6506`，编写 Wiki 时**未实际安装或运行项目**。

**本页目录**

- [前置条件](#前置条件)
- [获取代码与安装依赖](#获取代码与安装依赖)
- [npm 脚本速查](#npm-脚本速查)
- [启动开发服务器与默认访问地址](#启动开发服务器与默认访问地址)
- [首次体验路线](#首次体验路线)
- [构建静态产物](#构建静态产物)
- [常见问题与排错](#常见问题与排错)
- [接下来读什么](#接下来读什么)

---

## 前置条件

| 要求 | 版本 / 说明 | 依据 |
|---|---|---|
| **Node.js** | 文档要求 **20 或更新**；README 说开发用的是 Node 22；部署教程记录实测环境 **22.23.4**（Vite 8 需要较新的 Node） | README、DEPLOYMENT。**`package.json` 没有 `engines` 字段**，版本要求来自文档而非包声明 |
| **npm** | **10+**；部署教程实测 npm 10.9.9 | README、DEPLOYMENT |
| **Bash** | `npm run build` 执行 `bash scripts/build.sh`；`npm run test:gate` 执行 `bash scripts/test-gate.sh` | `package.json`。Windows 需 Git Bash / WSL，或直接调用底层 Vite/测试命令（见排错） |
| **磁盘** | 文档记录约 **1.5 GB**（`node_modules` 加构建产物） | DEPLOYMENT |
| **网络** | 首次 `npm install` 需访问 npm registry；应用运行时的地图瓦片、Google Fonts、部分 Wikimedia 图片需要联网 | `package.json`、`.npmrc`、DEPLOYMENT、第三方声明 |
| **Git** | 克隆仓库需要；可选——`prepare` 脚本检测到 `.git` 与 `.githooks/pre-commit` 时注册本地钩子，CI 或无 git 环境会静默跳过 | `scripts/setup-git-hooks.mjs` |

> **`package.json` 小知识：** 包名是平台遗留的 `miaoda-vite-react-app`，`"version": "0.1.0"`，`"private": true`，`"type": "module"`。真正对外的开源版本号记录在 [CHANGELOG.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/CHANGELOG.zh-CN.md)（最新已发布为 `1.0.0`，另有 `[未发布]` 段落）。不要把 `0.1.0` 当成产品版本。

---

## 获取代码与安装依赖

### 标准步骤（README 与部署教程一致）

```bash
git clone https://github.com/lxy0714/human-history-atlas.git
cd human-history-atlas
npm install
npm run dev
```

然后打开 dev server 打印出来的地址。

### 关于 `package-lock.json`（装不上先看）

部署教程记录了一段真实踩坑：工程源自托管应用平台，原始锁文件有 **812 条** `resolved` 指向两个公网不可用或与 npmjs 元数据不一致的主机（`registry.npmmirror.com` 766 条、`miaoda-release-npm-cache.feishu.cn` 46 条），会导致 `EINTEGRITY`，而且只改 `.npmrc` 修不好，因为锁文件里的绝对 URL 优先。

**当前仓库已修好：** 本 Wiki 静态核对当前 `package-lock.json`：812 条 `resolved` 全部指向 `https://registry.npmjs.org`；`.npmrc` 也是 `registry=https://registry.npmjs.org/`。文档说明当时只替换了主机名，**没有改动版本号与 integrity 哈希**。

如果将来在原平台重新生成锁文件导致同样报错，部署教程给出的修复思路是把 `resolved` 中那两个旧主机名改写回 `registry.npmjs.org`（完整 Python 脚本见[部署教程 1.1](https://github.com/lxy0714/human-history-atlas/blob/main/docs/DEPLOYMENT.zh-CN.md)）。掀桌方案 `rm package-lock.json && npm install` 会丢失版本钉定，不推荐。

### `npm install` 时发生了什么

- 安装 `dependencies`（56 个）与 `devDependencies`（9 个），共 65 个直接依赖；实际版本以锁文件为准。
- `prepare` 生命周期运行 `node scripts/setup-git-hooks.mjs`：若当前目录是 git 仓库且存在 `.githooks/pre-commit`，执行 `git config core.hooksPath .githooks`，并在非 git 环境静默跳过，不阻断安装。
- 钩子生效后，之后的 `git commit` 会跑 `npm run precommit`，即 `npm run lint`（类型检查 + ESLint）。不想用时可用 `SKIP_GIT_HOOKS=1 git commit ...` 或 `--no-verify` 临时绕过，但别用它绕过真正的检查。

---

## npm 脚本速查

以下逐项来自当前 `package.json` 的 `scripts`：

| 脚本 | 实际命令 | 作用与备注 |
|---|---|---|
| `npm run dev` | `node scripts/dev.mjs` | 启动开发服务器（详见下一节） |
| `npm run build` | `bash scripts/build.sh` | 生产构建，拆分输出到 `dist/` 多个目录；**需要 Bash** |
| `npm test` | `vitest run` | 按 `vitest.config.ts` 跑源码单测与数据完整性测试。当前源码静态清点为 19 个文件 / 171 个用例 |
| `npm run test:gate` | `bash scripts/test-gate.sh` | **脚本内部先执行 `bash scripts/build.sh`，再 `npx vitest run --config vitest.gate.config.ts`**；4 个门禁文件 / 17 个用例。不是只跑测试 |
| `npm run typecheck` | `tsc -p tsconfig.app.json` | TypeScript 类型检查（`src`） |
| `npm run lint` | `concurrently npm:typecheck npm:lint:eslint` | 并行跑类型检查与 ESLint |
| `npm run lint:eslint` | `eslint src` | ESLint；忽略 `dist`、`source_package`、`**/components/ui/**`（`eslint.config.mjs`） |
| `npm run precommit` | `npm run lint` | git pre-commit 钩子调用的入口 |
| `npm run prepare` | `node scripts/setup-git-hooks.mjs` | `npm install` 后自动运行，注册本地 git 钩子 |

> **关于测试数量：** README、贡献指南、部署教程与 PR 模板目前仍写“154 个单测、16 个文件”，这是 1.0.0 时的记录；CHANGELOG 的 `[未发布]` 条目说新增三套后从 154 增至 **171**。当前测试源文件静态清点为 **19 个单测文件（171 个 `it/test`）+ 4 个门禁文件（17 个）**，与未发布日志的 171 吻合。本 Wiki 未运行测试，实际通过数以你终端输出为准；看到 171 个单测并不奇怪。
>
> `test-gate.sh` 的文件头注释还写着“3 个文件”，实际 `vitest.gate.config.ts` 包含 4 个文件；以配置为准。

### 推荐的本地验证顺序（仓库文档口径）

```bash
npm run lint
npm test
npm run build
npm run test:gate
```

文档要求 PR 满足 `lint` 通过、`test` 通过且数量不下降、`build` 退出码 0、`test:gate` 17 个门禁通过。由于 `npm run test:gate` 自身会先构建，单独跑它也能重新生成产物；但首次排错时可按上面顺序拆开定位。

---

## 启动开发服务器与默认访问地址

```bash
npm run dev
```

README 的说法是：**“打开 dev server 打印出来的地址。”** 文档没有承诺一个固定的 URL。

从当前 `scripts/dev.mjs` 可以读到实际行为：

- 启动 `npx vite --port <CLIENT_DEV_PORT> --host 0.0.0.0`；
- `CLIENT_DEV_PORT` 环境变量缺省为 **`8001`**；`LOG_DIR` 缺省为 `logs`；
- 标准输出与错误会带时间戳写到终端，同时追加到 `logs/client.std.log`；
- 启动前会尝试按端口清理残留进程（脚本里用 `lsof`；在没有该命令的环境里这一步会被忽略，不影响它继续启动）；
- 收到 `SIGINT` / `SIGTERM` / `SIGHUP` 时清理子进程组。

因此：**源码默认端口是 8001，默认监听所有网卡（0.0.0.0）**。本地通常访问 `http://localhost:8001/`，但准确地址以终端打印为准；如果 8001 被占用或你想换端口，可设 `CLIENT_DEV_PORT`。默认绑定 0.0.0.0 意味着同一局域网设备也可能访问，请在不受信任网络中留意。

```bash
# 例：换开发端口（脚本读取的环境变量）
CLIENT_DEV_PORT=8123 npm run dev
# Windows PowerShell: $env:CLIENT_DEV_PORT=8123; npm run dev
```

> 上述环境变量来自 `scripts/dev.mjs`；README 只保证“打开打印的地址”。若端口或路径被你的环境改写，以实际输出为准。

---

## 首次体验路线

下面是给第一次打开应用的人的一条 10–20 分钟路线，结合了产品文档与当前源码默认行为；**本 Wiki 未实际点击验证**，若界面细节不同以应用为准。

1. **等加载屏结束，进入时间轴。** 默认视图为时间轴，节点按七个时代分组、沿竖向主脊展开。
2. **先把时间范围拉宽。** 当前源码 `useHistoryStore.ts` 的初始 `timeRange` 默认是 `[500, 1500]`（若本地存有阅读记录则恢复上次选择），所以干净首次打开时主视图先呈现中世纪附近的 **238 个节点**（源码静态清点），而不是全部 763 个。底部时间滑块的范围是公元前 300 万年到 2026 年；把两端拖开就能看到史前到现代的全部节点。
3. **点开一个节点读详情。** 卡片显示年份、文明徽章、标题与摘要；点击后打开共享详情面板。看正文、核心记忆点（若有）、关联节点；可试“竖排阅读”切换与收藏。
4. **切换视图。**
   - 顶栏切到**世界地图**：默认卫星底图需联网；拖拽缩放、点标记或同坐标簇；左侧/底部筛选仍然生效。
   - 切到**百科列表**：用顶栏搜索标题和摘要；点“全文”按钮可启用全文搜索（需先加载全部正文）。
   - 切到**专题馆**：从 27 张卡片中挑一个，例如“历史测验”“史学堂”“时间胶囊”“关系图谱”。
5. **试试筛选与快捷键。** 左侧目录按文明/分类筛选，按 `/` 聚焦搜索，按 `R` 随机探索，按 `Space` 播放/暂停，按 `Esc` 关闭详情或清空搜索；详情打开时 `←` / `→` 切换相邻节点。
6. **切换阅读环境。** 顶栏主题切换器试五套主题（博物馆/墨夜/羊皮纸/宣纸/竹简）；语言切换器切到 English——界面与标题摘要会变英文，而多数长文正文仍是中文并显示明确回退提示，这是当前已知状态，不是故障。
7. **打开历史放映机。** 从顶栏的放映机入口进入全屏演示，让年份游标从公元前 300 万年走到今天；测试播放/暂停、重置，再退出回普通视图。
8. **想验证部署形态**，再读[部署指南](Deployment)；本地开发服务器能跑不代表静态托管的 `/assets/` 路径与遥测剥离已经配好。

> **小提示：** 视图模式、主题、语言、收藏、时间范围、时间轴位置等会写入当前浏览器存储；如果界面“看起来和第一次不一样”，可能是上次的阅读状态被恢复了。需要干净开局可用无痕窗口或清理该站点存储。隐私模式禁用存储时，`safeScopedStorage` 会降级为内存存储。

---

## 构建静态产物

```bash
npm run build
```

它在 POSIX shell 中执行 `bash scripts/build.sh`，当前脚本步骤为：

1. `npx vite build --outDir dist/client --emptyOutDir`；
2. 把 `public/*` 与构建出的 `*.html`、`routes.json` 复制到 `dist/output/`；
3. 把 `dist/client/assets` 复制到 `dist/output_resource/assets/`；
4. 若存在 `shared/static/`，把非代码文件复制到 `dist/output_static/`（当前仓库里只有 README 占位）；
5. 若存在 `shared/capabilities/`，复制到 `dist/output_capabilities/`（当前也只有 README 占位）；
6. 删除中间目录 `dist/client/`。

构建拆成多个目录是平台 CDN 约定，**不是**直接能上传的单一站点目录：普通静态托管需要把 `dist/output/` 与 `dist/output_resource/assets/` 合并成 `site/`，并且通常还要先跑 `node scripts/strip-platform-telemetry.mjs` 清理平台注入脚本与占位符。具体命令、三种构建模式的选择、子路径与 GitHub Pages 的做法，全部在 **[Deployment](Deployment)**。

---

## 常见问题与排错

| 症状 | 可能原因 | 处置 |
|---|---|---|
| `npm run build` 报 Bash 或 `scripts/build.sh: cannot execute` | Windows PowerShell / cmd 不能直接执行 `.sh` | 用 Git Bash、WSL，或直接跑底层 Vite 命令（排错表给的是 `npx vite build`；但要注意这不等于完整 `build.sh` 的分目录产物，仅适合临时开发检查） |
| `npm install` 报 `EINTEGRITY` | 锁文件被重新生成到不可达或不同步的 registry | 本仓库当前锁文件已修复；若你重新生成过，按部署教程 1.1 把 `resolved` 改回 `registry.npmjs.org` |
| 构建后标签页显示 `{{appName}}` | 平台占位符未被服务端回填 | 先 `npm run build`，再跑 `node scripts/strip-platform-telemetry.mjs` |
| 静态打开白屏、`/assets/*` 全 404 | HTML 与 assets 分在不同目录，未合并 | 按[部署指南](Deployment)合并 `dist/output/` 与 `assets/`；子路径部署还要检查 base path |
| 根路径正常、深链 404 | 静态主机没有 SPA fallback | 配 `try_files ... /index.html` 或 `404.html`；`python -m http.server` 只适合根路径冒烟测试 |
| 字体回退成系统衬线 | Google Fonts 访问不了 | 自托管字体或走可访问网络；注意文档实测 `MIAODA_FONTS_MIRROR_OFF=1` 并不会移除平台镜像链接，需 strip 脚本改写 |
| 地图瓦片空白 | 无网络、Esri 不可达或被拦截 | 地图需联网，仓库不含离线瓦片包 |
| `test:gate` 报找不到产物 | 直接跑了 `vitest --config vitest.gate.config.ts` 而没构建 | 用 `npm run test:gate`（会先构建）或先 `npm run build` |
| 切英文后正文仍是中文 | 只有 15/763 节点有英文长文 | 这是文档写明的回退行为，并会显示提示卡；不是 bug。欢迎贡献翻译 |
| 首次打开只看到约 238 个节点 | 默认时间范围 `[500,1500]` 只覆盖中世纪附近 | 拖宽底部时间滑块，或恢复本地阅读状态到全部年代 |
| 控制台有 `Failed to init time offset` 等报错 | 平台 toolkit 在静态主机上请求不存在的接口 | 部署文档确认这三类报错非致命，不影响功能；详见部署页“控制台噪音” |
| 测试数量不是 154 | README 等文档停留在 1.0.0 的 154；当前源码已有 171 个单测用例 | 以实际输出为准；贡献要求数量不下降（≥154），当前静态清点为 171 + 17 门禁 |
| `npm install` 没注册 git 钩子 | 不在 git 仓库根、没有 `.git`，或 git 不可用 | 脚本会静默跳过；可手动检查 `git config core.hooksPath`。钩子只跑 lint，不代替测试与构建门禁 |

更完整的部署排错（含 Nginx、GitHub Pages、子路径、standalone）见 **[Deployment](Deployment)** 与原始[部署教程](https://github.com/lxy0714/human-history-atlas/blob/main/docs/DEPLOYMENT.zh-CN.md)。

---

## 接下来读什么

- 想理解四种视图怎么用 → **[Four-Ways-to-Explore](Four-Ways-to-Explore)**
- 想改内容、加节点、翻译正文 → **[Data-and-Timeline](Data-and-Timeline)** 与 **[Development-and-Contributing](Development-and-Contributing)**
- 想知道内部怎么加载、为何有这些门禁 → **[Architecture](Architecture)**
- 想部署上线或做自己的版本 → **[Deployment](Deployment)**
- 对“能不能商用/怎么署名/哪些不能信”有疑问 → **[Licensing-and-Limitations](Licensing-and-Limitations)** 与 **[FAQ](FAQ)**
