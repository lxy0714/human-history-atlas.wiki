# 架构与仓库结构：把一座历史图谱编译成静态文件

> **没有后端，内容是带类型的 TypeScript；首屏只取索引，正文按分片懒加载；性能、数据完整性与形状语言由测试和构建插件强制。** 本页说明技术栈、目录、路由与数据流、构建/测试工具链、关键脚本，以及[架构说明](https://github.com/lxy0714/human-history-atlas/blob/main/docs/ARCHITECTURE.zh-CN.md)里那些“为什么这样设计”的取舍。

事实快照：提交 `82a6506`。以下版本、脚本与文件均从当前 `package.json`、配置和源码读出；编写 Wiki 时**未安装依赖、未运行构建或测试**。

**本页目录**

- [系统形态一图流](#系统形态一图流)
- [技术栈](#技术栈)
- [仓库与源码布局](#仓库与源码布局)
- [入口、路由与视图装配](#入口路由与视图装配)
- [数据层与加载策略](#数据层与加载策略)
- [一次阅读的数据流](#一次阅读的数据流)
- [国际化架构](#国际化架构)
- [主题、样式与形状语言](#主题样式与形状语言)
- [构建流水线与配置](#构建流水线与配置)
- [测试与门禁工具链](#测试与门禁工具链)
- [关键脚本清单](#关键脚本清单)
- [不许回归的不变量与根因](#不许回归的不变量与根因)
- [为什么这样设计：取舍与代价](#为什么这样设计取舍与代价)
- [架构层面的文档漂移](#架构层面的文档漂移)

---

## 系统形态一图流

```
静态托管（任意 CDN / 对象存储 / Nginx / GitHub Pages …）
└── index.html + assets/（带哈希的 JS/CSS）
        │
        ├── 首屏：精确 23 个文件（22 JS + 1 CSS）
        │     入口 index + React 运行时 + 时间轴 TimelineView
        │     + history-index（轻量索引）+ relations / DetailPanel 等共享块
        │
        └── 懒加载 chunk（按需，不预取）
              视图：MapView / ListView / SpecialHall / HistoryProjector
              专题馆子应用：关系图谱、测验、文明图鉴（含 ECharts）……
              正文：22 个中文分片（+ 已登记的英文分片）
        │
        ▼
带类型的 TypeScript 数据层（src/data/）
  history.ts / phase*.ts（源头）
  history-index.ts（生成的首屏索引）
  relations.ts（类型化关系 + 运行期统计）
  bodies/shards/*.ts（生成的正文分片）
        │
        ▼
静态主机只负责发文件；没有服务器、数据库、API 或账号
```

**没有后端**是影响最深远的架构选择：内容是 TypeScript → 编译成 JS chunk → 当静态文件取用。部署极简、内容有版本、每个 commit 自洽；代价是编辑门槛（要会 git）、仓库大、改内容要重新构建。

---

## 技术栈

来自当前 `package.json`（版本号为声明范围；实际安装版本以 `package-lock.json` 为准）：

| 领域 | 依赖 / 工具 | 声明版本 | 在项目中的角色 |
|---|---|---|---|
| 界面 | `react`、`react-dom` | `^19.2.4` | 组件与状态；入口用 `createRoot` + `StrictMode` |
| 路由 | `react-router-dom` | `^7.13.2` | `BrowserRouter` + `Routes`；根页与 404 |
| 语言 / 类型 | `typescript` | `~5.9` | schema 即编辑契约；`tsc -p tsconfig.app.json` |
| 构建 | `vite` | `^8` | 开发服务器与生产打包；底层 preset 封装 |
| 样式 | `tailwindcss` `^4.2.2`、`@tailwindcss/typography` `^0.5.19`、`tw-animate-css` | — | 工具类、长文 `prose`、动画工具类 |
| 无障碍基元 | `@radix-ui/react-*`（dialog、dropdown-menu、tabs、tooltip、scroll-area 等二十余个包） | 多个 `^1/^2` | 菜单、弹层、Tabs 等的可访问行为 |
| shadcn/ui | `src/components/ui/`（57 个文件） | 源码内置 | 基础组件；`components.json` 配置 new-york 风格、CSS variables、lucide 图标 |
| 地图 | `leaflet` `^1.9.4`、`@types/leaflet` | — | 卫星/暗色底图、标记、同坐标聚合 |
| 图表 | `echarts` `~5.6.0`、`echarts-for-react` `~3.0.2` | — | 专题馆的重型可视化（懒加载） |
| 动画 | `framer-motion` | `^12.38.0` | 视图转场等；刻意排除在放映机事件流纯派生路径之外 |
| 图标 | `lucide-react` | `0.577.0` | 全站图标；不用 emoji |
| 主题/存储辅助 | `next-themes` `^0.4.6`、`crypto-js`、`sonner`、`cmdk`、`recharts` 等 | — | 依赖清单包含较多平台模板常用库；并非每个都在核心路径使用（如 `next-themes` 当前仅见于 `RelationGraphModal.tsx`） |
| 测试 | `vitest` `^5.0.5`、`@vitest/ui` | — | `npm test` 与 `npm run test:gate` |
| Lint | `eslint` `^9`、`concurrently` `^9`、`@lark-apaas/coding-presets-react` | — | `npm run lint` |
| 平台工具链 | `@lark-apaas/client-toolkit-lite` `^1.1.44`、`@lark-apaas/coding-preset-vite-react` `^1.0.33` | — | `AppContainer`、`scopedStorage`、`logger`、Vite preset；开源部署需注意遥测与字体镜像（见部署页） |

**直接依赖数量（本快照静态清点）：** `dependencies` 56 个 + `devDependencies` 9 个 = **65 个**。`package.json` 的 `name` 为 `miaoda-vite-react-app`、`version` 为 `0.1.0`、`private: true`、无 `engines` 字段。类型配置：`tsconfig.json` 引用 `tsconfig.app.json`（继承 preset，`@/*` → `src/*`，`@shared/*` → `shared/*`）与 `tsconfig.node.json`（strict、`erasableSyntaxOnly` 等）；ESLint 预设忽略 `dist`、`source_package`、`**/components/ui/**`。

---

## 仓库与源码布局

### 顶层

```
human-history-atlas/
├── src/                     # 应用源码（核心）
├── scripts/                 # 构建、分片生成、剥离遥测、进度统计、诊断/验证脚本
├── docs/                    # 双语文档（中英各一套 + 第三方声明等）
├── public/                  # favicon.svg、icons.svg（被原样拷贝进产物）
├── shared/                  # capabilities/ 与 static/ 占位（目前各只有 README.md）
├── .githooks/pre-commit     # 调 npm run precommit（lint）
├── .github/                 # ISSUE_TEMPLATE（bug / factual-correction / translation）+ PR 模板
├── gen-relations.ts         # Phase 12 类型化关系批量整理脚本（作者辅助，不在 npm scripts）
├── index.html               # HTML 入口、meta/OG、JSON-LD、Google Fonts link
├── package.json / package-lock.json / .npmrc
├── vite.config.ts / vitest.config.ts / vitest.gate.config.ts
├── tsconfig*.json / eslint.config.mjs
├── postcss.config.cjs / postcss-radius-normalize.cjs
├── components.json / index.html / LICENSE / LICENSE-CONTENT
├── README.md / README.zh-CN.md / CHANGELOG.md / CHANGELOG.zh-CN.md
```

`.github/` 里**没有** CI workflow 文件（只有 issue 模板与 PR 模板）；门禁通过 `npm run test:gate`、README/贡献指南与本地 git 钩子执行，不能假定 GitHub 上会自动跑 Actions。

### `src/` 结构

```
src/
├── index.tsx                 # 挂载：StrictMode + BrowserRouter(basename=CLIENT_BASE_PATH) + AppContainer + ErrorBoundary
├── app.tsx                   # 路由：Layout 下 index=HomePage，通配 *=NotFoundPage
├── index.css                 # 引入 tailwind、toolkit 样式、leaflet、tailwind-theme.css、typography.css；全局样式
├── tailwind-theme.css        # 五套主题 CSS 变量（html[data-theme=...]）、字体变量、字阶等
├── typography.css            # @tailwindcss/typography 的 prose 变量
├── pages/
│   ├── HomePage/             # 主应用：视图、详情、放映机、专题馆
│   │   ├── HomePage.tsx      # I18nProvider、useHistoryStore、懒加载视图、错误边界、Loading、TimeSlider、BottomTabBar
│   │   ├── Header.tsx        # 视图切换、搜索（含全文）、随机探索、语言/主题切换、放映机入口
│   │   ├── Sidebar.tsx       # 时代目录、文明/分类筛选
│   │   ├── TimelineView.tsx  # 时间轴（竖向 / 泳道、缩放、密度、聚集）
│   │   ├── MapView.tsx       # Leaflet 地图（Esri 卫星/CARTO 深色、标记、簇、帝国层、路线）
│   │   ├── ListView.tsx      # 百科卡片网格
│   │   ├── SpecialHall.tsx   # 27 个专题入口 + SPECIAL_TOPICS + 懒加载分发
│   │   ├── DetailPanel.tsx   # 共享详情面板（正文、关系、收藏、竖排、配图、双语回退）
│   │   ├── SwimLaneView.tsx / TimeSlider.tsx / ComparePanel.tsx / BottomTabBar.tsx / LoadingScreen.tsx ...
│   │   ├── useHistoryStore.ts / useKeyboardShortcuts.ts / lazyModules.ts / cluster-utils.ts
│   │   ├── components/       # HistoryProjector、ProjectorControls、EmpireLayer、RoutePanel、LayerControlPanel 等
│   │   ├── detail/           # DetailImage、DetailRelations、DetailExtendedReads、DetailRelatedPaths
│   │   └── specials/         # 30+ 专题组件 + atlas/ 子目录
│   ├── ExamplePage/          # 平台模板残留的示例页（未在路由使用）
│   └── NotFoundPage/
├── components/               # Layout、LanguageSwitcher、ThemeSwitcher、ViewErrorBoundary、ViewSkeleton
│   └── ui/                   # shadcn/ui 基础件（57 个文件）
├── data/                     # 内容与数据层（93 个文件，约 4.88 MB）
│   ├── history.ts / phase*.ts / history-index.ts / history-constants.ts
│   ├── relations.ts / key-points.ts / wikimedia-images.ts / history-loader.ts / shard maps ...
│   ├── bodies/{prehistoric,...,modern}.ts   # 7 个时代聚合正文（生成）
│   ├── bodies/shards/*.ts                   # 22 个中文正文分片
│   ├── bodies/en/shards/*.ts                # 2 个英文正文分片 + en-shard-body-map.ts
│   ├── i18n/en-node-meta.ts                 # 763 条英文元数据 overlay
│   ├── specials.ts / empires.ts / city-history.ts / daily-life.ts / glossary.ts / quiz*.ts ...
│   └── *.test.ts                            # 数据完整性与门禁测试
├── i18n/                     # index.tsx(Provider/useI18n/t/ln/nt/ns/ny)、zh-CN.ts、en-US.ts、year-display.ts、format-year.ts、text.ts、types.ts
├── lib/                      # safeLocalStorage / safeScopedStorage、theme-menu、markdown-render、ruler、civ-patterns、festival、useFavorites 等
├── hooks/                    # use-mobile、useEnterAnimation、useGlobalErrorHandler、useThemeMode
├── utils/                    # lazy.ts、chunk-recovery*.ts、size-gate.ts、echarts-setup.ts、use-performance.ts + __tests__
└── __tests__/                # 9 个跨领域测试文件（含 2 个门禁文件：bundle-gzip-gate、css-radius-guard）
```

目录规模（本快照静态清点）：`src/data` 93 个文件（其中 `bodies/` 聚合 7、`shards/` 22、`en/shards/` 2、`i18n/` 3、`specials/` 1）；`src/pages/HomePage/specials` 含 34 个顶层文件 + `atlas/` 10 个；`src/components/ui` 57 个。`src/data/history.ts` 本身约 8,400 行，`history-index.ts` 约 740 KB 文本；`history.ts` 通过大量 `phase*.ts` 汇总节点，而不是所有 763 个对象都手写在同一个数组里。

---

## 入口、路由与视图装配

1. **`src/index.tsx`**：
   - `createRoot(document.getElementById("root")!)`；
   - `BrowserRouter basename={process.env.CLIENT_BASE_PATH || "/"}`——子路径部署时靠它；
   - 包在 `AppContainer`（`@lark-apaas/client-toolkit-lite`）里，外层 `react-error-boundary` 的 `ErrorBoundary` 调 `ErrorRender`；
   - 引入 `./index.css`。
2. **`src/app.tsx`**：
   - 调用 `useGlobalErrorHandler()`；
   - `<Routes>`：`<Route element={<Layout />}>` 下 `index` → `HomePage`，`path="*"` → `NotFoundPage`。
3. **`src/pages/HomePage/HomePage.tsx`**：
   - 外层 `I18nProvider`；
   - `useHistoryStore()` 管全局状态；`useKeyboardShortcuts(store)` 注册键盘快捷键；
   - 用 `lazyWithRetry` 声明 `TimelineView`、`MapView`、`ListView`、`SpecialHall`、`HistoryProjector`、`DetailPanel` 懒加载；
   - 根据 `viewMode`（`timeline | map | list | special`）在 `ViewErrorBoundary` + `Suspense` 里渲染对应视图；`HistoryProjector` 在 `projectorOpen` 时另行挂载；
   - `TimeSlider`、`BottomTabBar`（移动端）、`DetailPanel`、加载屏、时代介绍卡、错误提示条都在这一层；
   - **`viewMode` 不是 URL 路由**，而是状态（并持久化到本地存储），所以页面本身只有 `/` 与 404 两条路由，深链主要依赖 SPA fallback。
4. **惰性加载**：视图与专题模块使用 `lazyWithRetry`（`src/utils/lazy.ts`），重试耗尽包装成 `ChunkLoadError`，由错误边界与 `ChunkLoadErrorView` 处理。`lazyModules.ts` 列出专题馆约 30 个懒加载入口，包括 ECharts 图表与关系图等重模块。

---

## 数据层与加载策略

### 三个数据层

| 层 | 文件 | 加载时机 | 内容 |
|---|---|---|---|
| **索引** | `src/data/history-index.ts`（**生成**） | 首屏 | `id`、标题、年份、年份显示串、文明、分类、时代、坐标、摘要、关联 id、`hasBody`、`shardKey`；`description` 被置空 |
| **完整节点** | `src/data/history.ts`（及 `phase*.ts`） | 按需/工具与测试使用；不在首屏全量打包 | 以上全部加完整 `description` 等 |
| **正文** | `src/data/bodies/shards/*.ts` | 打开节点或全文搜索时 | 长文，按节点 id 索引；英文正文在 `bodies/en/shards/` |

**生成链：** `history.ts` / `phase*.ts` → 源数据 `ALL_HISTORY_NODES` → `scripts/generate-body-shards.mts` → `history-index.ts` + `bodies/shards/*.ts` + `shard-body-map.ts` + `era-shard-map.ts`。`history-index.ts` 文件头写明“自动生成，不要手动编辑”。`history-index.ts` 同时导出精选子集 `HISTORY_NODES_INDEX` 与全量 `ALL_HISTORY_NODES_INDEX`（计数陷阱见[数据与时间线](Data-and-Timeline)）。

### 加载与缓存（`src/data/history-loader.ts`）

- `loadHistoryIndex()` 动态取索引，带 **15 秒超时**（`LOAD_TIMEOUT_MS = 15000`）与重试（`MAX_RETRIES = 2`）；失败会记录 `getIndexLoadError()`，`useHistoryStore` 暴露 `loadError` 给 `HomePage` 显示“历史数据加载失败 / 重试”提示条。
- `loadNodeBody(nodeId)`：按节点的 `shardKey` 查 `SHARD_BODY_IMPORTS[shardKey]()` 动态 import 对应分片并缓存 `BODY_MAP`；打开一个节点只取它所在的分片。
- `loadNodeBodyBilingual(nodeId, lang)`：中文源 + 英文 overlay；英文分片未登记/未命中/加载失败时返回 `{ text: 中文, lang: 'zh-CN', isFallback: true }`；`DetailPanel` 根据 `isFallback` 渲染提示卡。
- `loadAllBodies()` / `isFullTextReady()`：仅在用户开启全文搜索时加载全部正文分片；`useHistoryStore` 的 `enableFullTextSearch()` 驱动。
- `getBody(nodeId)`、`loadEraBody(eraId)`、`reloadEraBody`、`reloadHistoryIndex`、`findNodeIndexById`、`getRandomNodeIdFromIndex` 等辅助接口；`loadHistoryData` / `getHistoryData` 等兼容旧调用名。
- 英文分片自身也有重试/超时与错误缓存，失败时回退中文，不让用户看空白。

### 首屏预算

- 文档口径：干净加载 **23 个文件（22 个 JS + 1 个 CSS）**；当前门禁用 22 个文件前缀 + CSS 合计来计算首屏 gzip。
- 当前 `FIRST_SCREEN_PREFIXES`（22 个）：`index-`、`rolldown-runtime-`、`radix-`、`createLucideIcon-`、`toolkit-`、`TimelineView-`、`EmptyState-`、`map-pin-`、`layers-`、`star-`、`history-index-`、`civil-badge-`、`DetailPanel-`、`useAchievements-`、`arrow-right-`、`circle-check-`、`useGraphPanZoom-`、`sparkles-`、`tag-`、`relations-`、`markdown-render-`、`key-points-`；再加 CSS。
- 文档记录的优化：移除 `MapView`、`ListView`、`SpecialHall`、`empires` 等非首屏 chunk 预取后，首屏传输减少 **10.63%**。架构页还提到 `HistoryProjector` 属于重 chunk；当前门禁测试里显式禁止混入首屏前缀名单的是 `MapView-`、`ListView-`、`SpecialHall-`、`empires-` 四个。
- 正文分片按 `era + civilization` 切分，过大的按年份递归二分；文档常写“29 个”，当前实际 **22 个**。`medieval-china-a` 已贴近软上限。

### 关联数据

- `relations.ts` 中的类型化 `RELATIONS` 是双向存储的；`getNodeAssociations(nodeId)` 合并 typed + related + 反向引用 + `ID_LEGACY_MAP`，保证每个目标只出现一次；`RELATION_STATS` 在模块加载时由真实数据计算（当前 1,374 有向 typed 条目 / 664 typed 对 / 2,048 related 对 / 316 重叠 / 2,396 并集）。
- 页面与组件不得硬编码关系统计数字，相关测试会扫描 `pages/`。

---

## 一次阅读的数据流

以“打开应用 → 选中一个节点 → 切到英文”为例（静态阅读源码得到的链路，不是实际运行日志）：

1. `index.html` 启动 `/src/index.tsx`（生产为带哈希的入口 chunk）；`AppContainer` 内 `App` → `Layout` → `HomePage`。
2. `HomePage` 用 `I18nProvider` 提供语言上下文；`useHistoryStore` 调 `loadHistoryIndex()`，首屏并行加载索引 chunk、`relations`、`DetailPanel`、`TimelineView` 等。
3. 恢复本地状态：语言 `app-lang`、主题 `app-theme`、视图 `history-view-mode`、筛选/时间范围/阅读位置/收藏/密度/缩放等；初次无状态时 `timeRange = [500, 1500]`、`currentEra = ERAS[3]`。
4. `useHistoryStore` 的 `filteredNodes` 由 `allNodes`（`ALL_HISTORY_NODES_INDEX`）按 `timeRange`、`selectedCivilizations`、`selectedCategories` 过滤；搜索有独立的 `searchResults` 或过滤逻辑（中英双语 haystack；全文搜索时先 `loadAllBodies`）。
5. `TimelineView` 等视图读 `store.filteredNodes` 渲染卡片/标记；点击调 `store.openDetail(node)`。
6. `DetailPanel` 打开：先显示索引里的标题/摘要/标签/位置/关联（`getNodeAssociations`）；正文用 `loadNodeBodyBilingual(nodeId, lang)` 触发对应 shard 的动态 import，展示加载态；完成后用 `markdown-render.tsx` 渲染。
7. 用户切到 English：`I18nProvider` 设 `lang='en-US'`，设置 `documentElement.lang='en'`，动态 import `en-US.ts` 与 `en-node-meta.ts`；`nt()/ns()/ny()/ln()` 换用英文；若当前节点正文未译，调用返回中文 `isFallback: true`，`DetailPanel` 显示提示卡。
8. 主题切换：`ThemeSwitcher` 直接 `document.documentElement.setAttribute('data-theme', themeId)` 并写入 `safeScopedStorage`；CSS 变量随之切换；纯展示层，不触发数据重载。

`useHistoryStore` 还负责自动播放、时间滑块、当前时代氛围、收藏、密度、缩放、随机探索、阅读位置持久化、`fullTextSearch` 等，是主应用唯一的大状态 hook，没有引入 Redux/Zustand 等额外状态库。

---

## 国际化架构

```
src/i18n/
├── index.tsx        Provider / useI18n / t(key, fallback) / ln / nt / ns / ny；按需加载英文词典与节点元数据
├── zh-CN.ts         中文界面词典 `zhCN`（事实源；另导出一个简单的路径查找 `t`）
├── en-US.ts         英文界面词典（动态 import）
├── year-display.ts  预存中文 yearDisplay → 英文（763/763 零回退）
├── format-year.ts   formatYear / yearsAgo 等按语言格式化数值年份
├── text.ts          bilingualHaystack / smartTrim 等文本工具
└── types.ts         语言与词典类型
```

- **`t(key, fallback)` 永远带中文 fallback**，键缺失回退中文，不渲染裸键；`i18n-keys.test.ts` 静态扫描所有 `t('...', ...)` 字面量键是否在 `enUS` 中存在，另有动态 `timeline.eraShort_${id}` 七时代键检查。
- **按需加载**：`loadDict('en-US')` 动态 import `en-US.ts`；`loadNodeMeta('en-US')` 动态 import `data/i18n/en-node-meta.ts`；中文会话 `lang === 'zh-CN'` 时直接不加载。因此翻译 overlay 的增长不增加中文首屏字节。
- **`ln(entry, fallback)`**：按当前语言挑选 `nameEn`/`descriptionEn` 等，缺失回退中文；`nt(node)` / `ns(node)` 按节点 id 查 `EN_NODE_META`，非节点对象（没有匹配 id）原样返回。
- **年份**：`formatYear` / `formatYearBilingual` 与 `localizeYearDisplay` 分工——数值年份按语言格式化为 BCE/CE + 千分位 + 万/百万缩写；预存的中文 `yearDisplay` 串用确定性转换（因节点只有 `year` 没有结束年，朝代/区间无法重算），有测试锁定 763 个节点零回退。
- **HTML 语言属性**：当前 `src/i18n/index.tsx` 有 effect 设置 `document.documentElement.lang = lang === 'zh-CN' ? 'zh-CN' : 'en'`。CHANGELOG 未发布条目仍把它列为未修，属于文档未同步（见下）。
- **双语常量两份**：`history-constants.ts` 与生成 `history-index.ts` 各有一份 `CIVILIZATIONS`/`CATEGORIES`/`ERAS`；`constants-parity.test.ts` 锁定键集合、`nameEn`、`descriptionEn` 完全一致。曾经前者缺 `nameEn` 导致英文态显示中文而所有静态检查全绿——这正是加测试的原因。

---

## 主题、样式与形状语言

- **主题令牌当前位于 `src/tailwind-theme.css`**（由 `src/index.css` `@import`）：`html[data-theme="museum"]`、`[data-theme="ink"]`、`[data-theme="parchment"]`、`[data-theme="xuanzhi"]`、`[data-theme="bamboo"]` 五块 CSS 变量；文档的自定义教程写 `src/index.css`，以当前源码为准。
- **字体变量**在 `tailwind-theme.css` 的 `:root`：`--font-sans: 'Noto Sans SC', ...`、`--font-display: 'ZCOOL XiaoWei', 'Noto Serif SC', ...`、`--font-serif: 'Noto Serif SC', ...`；`index.html` 从 Google Fonts 加载对应字族。
- **2px 形状语言**：`postcss.config.cjs` 只挂一个插件 `./postcss-radius-normalize.cjs`。它作用于全部 CSS（包括 Leaflet 等第三方 CSS），将大多数 >2px 的非圆形像素圆角改为 2px，保留 `!important`；豁免圆形语义值（`50%`、`999px`、`9999px`、`3.40282e38px`）、`var(--radius-*)`、`calc(...)`、继承/初始值等。`src/__tests__/css-radius-guard.test.ts` 在 gate 套件里检查构建产物 CSS。
- **主题切换器**：`src/components/ThemeSwitcher.tsx` 定义五套主题列表与英文映射；`getCurrentThemeId()` 从 `safeScopedStorage.getItem('app-theme')` 读取并校验，默认 `museum`；`applyTheme()` 设置 `documentElement` 的 `data-theme` 并写回存储；菜单用 `createPortal` 定位、`role="menu"`、方向键循环、Home/End、Escape；面板定位逻辑抽到 `src/lib/theme-menu.ts` 并有测试。文档说主题通过 `next-themes` 持久化；当前切换器实际没 import `next-themes`（该库只在 `RelationGraphModal.tsx` 出现），且已用 `data-theme` 实现——以源码为准。
- **长文排版**：`src/typography.css` 用 `@plugin "@tailwindcss/typography"` 把 `--tw-prose-*` 映射到主题变量，使五套主题下正文颜色随主题变化。
- **无 emoji**：图标统一 lucide-react；圆角、热区 padding 与图标大小分离。

---

## 构建流水线与配置

### `vite.config.ts`

```ts
export default defineConfig({
  define: {
    'process.env.MIAODA_BUILD_TARGET': JSON.stringify(
      process.env.MIAODA_BUILD_TARGET ?? 'standalone',
    ),
  },
  resolve: {
    alias: {
      '@': path.resolve(__dirname, 'src'),
      '@shared': path.resolve(__dirname, 'shared'),
    },
  },
})
```

- `define` 只把**客户端常量** `process.env.MIAODA_BUILD_TARGET` 默认设为 `'standalone'`，让 `AppContainer` 不渲染平台「妙搭生成」水印；**这不会改变真实的打包目标**，代码分割仍保留（文档记录 109 个 chunk；部署教程另一处写 107，见部署页）。
- 真正切换打包目标/单包 IIFE 靠外部环境变量 `MIAODA_BUILD_TARGET=standalone npm run build`。
- 别名 `@`、`@shared` 同时写在 `tsconfig`。

### `scripts/build.sh`

1. `set -e`；根据 `MIAODA_APP_ID` 等导出 `CLIENT_BASE_PATH`、`ASSETS_CDN_PATH`、`STATIC_ASSETS_BASE_URL`、`NODE_ENV`；清理 `dist/`。
2. `npx vite build --outDir "$ROOT/dist/client" --emptyOutDir` → `dist/client/`。
3. `cp -R public/. dist/output/`，再复制 `dist/client` 顶层 `*.html` 与 `routes.json` 到 `dist/output/`（先拷 public 再拷 HTML，确保构建产物覆盖同名文件）。
4. `dist/client/assets` → `dist/output_resource/assets/`。
5. `shared/static/`（排除 `.ts/.tsx/.js/.jsx`）→ `dist/output_static/`（若有）。
6. `shared/capabilities/` → `dist/output_capabilities/`（若有）。
7. 删除 `dist/client/`。

### `scripts/test-gate.sh`

```bash
set -e
bash scripts/build.sh
npx vitest run --config vitest.gate.config.ts
```

即 `npm run test:gate` **本身会先构建**再跑 4 个门禁文件；与文档“先 build 再 gate”的说明不矛盾（分开跑会多构建一次）。

### 平台遥测剥离与字体改写

`scripts/strip-platform-telemetry.mjs` 默认处理 `dist/output/index.html`（也可传路径）：删除匹配平台遥测特征（`sf3-scmcdn-cn.feishucdn.com`、`ibytedapm.com`、`bytescm.com`、`LogAnalyticsObject`、`slardarScript`、`window.appId`、`window.tenantId`）的非 JSON-LD `<script>`；回填 `{{appName}}` / `{{appDescription}}` / `{{appAvatar}}`；把 `https://miaoda.feishu.cn/fonts` 改写回 Google Fonts 官方源并补 `fonts.gstatic.com` preconnect；幂等；最后复核若仍残留 `feishucdn.com`、`ibytedapm.com`、`bytescm.com`、`miaoda.feishu.cn` 则以 exit 2 退出。详见[部署指南](Deployment)。

---

## 测试与门禁工具链

### 两套 Vitest 配置（互斥覆盖全部测试）

- `vitest.config.ts`（`npm test`）：`environment: 'node'`、`globals: true`；包含 `src/**/*.test.ts(x)`，**排除** 4 个产物门禁文件：`src/data/bundle-gate.test.ts`、`src/data/build-artifact.test.ts`、`src/__tests__/css-radius-guard.test.ts`、`src/__tests__/bundle-gzip-gate.test.ts`。别名把 `crypto-js/sha1` 指到带 `.js` 后缀文件，规避 node 环境 ESM 解析问题。
- `vitest.gate.config.ts`（`npm run test:gate`）：只包含上述 4 个门禁文件，读取真实 `dist/` 产物。

### 当前测试版图（按文件静态清点，不表示运行结果）

| 测试文件 | 用例数（静态） | 覆盖主题 |
|---|---:|---|
| `src/__tests__/bundle-gzip-gate.test.ts`（gate） | 5 | gzip 体积阈值、首屏名单禁止项、NEAR 断言、size-report |
| `src/__tests__/css-radius-guard.test.ts`（gate） | 2 | 构建产物 CSS 的 border-radius 守卫 |
| `src/data/build-artifact.test.ts`（gate） | 3 | 产物存在、无未解析 `@/` 裸模块说明符、chunk 分割 |
| `src/data/bundle-gate.test.ts`（gate） | 7 | history-index 体积、DetailPanel/入口 raw 上限、七时代分片存在、无 >400KB history 大包等 |
| `src/__tests__/constants-parity.test.ts` | 6 | `history-constants` 与生成索引的文明/分类/时代/`nameEn`/`descriptionEn` 一致；23 个英文名 |
| `src/__tests__/i18n.test.ts` | 17 | 词典查找、年份双语格式、文明/分类/时代中英名、已译节点 titleEn/summaryEn 与无中文残留等 |
| `src/__tests__/i18n-keys.test.ts` | 3 | 英文词典键完整性、所有 `t()` 字面量键存在、7 个 eraShort 动态键 |
| `src/__tests__/year-display.test.ts` | 8 | 全量 763 节点英文年份零回退、默认中文口径、格式、区间等 |
| `src/__tests__/relation-stats.test.ts` | 7 | `RELATION_STATS` 容斥恒等与独立重算一致；禁止页面写死关系统计字面量 |
| `src/__tests__/theme-menu.test.ts` | 10 | 主题面板视口定位/翻转/夹取、循环索引等 |
| `src/__tests__/import-guard.test.ts` | 11 | 导入边界/首屏依赖守卫（见文件） |
| `src/data/relations.test.ts` | 10 | typed 关系零自环、双向对称、零悬空、总数 >1000；`getRelatedNodeIds`、`findShortestPath` |
| `src/data/association-consistency.test.ts` | 8 | 关联输出零孤立/零悬空/零自环/零重复/双向对称、`hasAssociation` 一致、统计输出 |
| `src/data/history-loader.test.ts` | 5 | 加载器基础行为 |
| `src/data/history-slices.test.ts` | 10 | 总节点 763、各时代 10/80/173/246/108/70/76、正文覆盖、shardKey 对应、抽样正文一致等 |
| `src/data/specials.test.ts` | 17 | 干支/生肖等专题数据算法（1911 辛亥、2024 甲辰等） |
| `src/data/final-stats.test.ts` / `stats-real.test.ts` | 1 + 1 | 输出统计与基本断言（隔离/悬空/自环等/节点数 >700） |
| `src/lib/markdown-render.test.ts` | 15 | Markdown 渲染 |
| `src/pages/HomePage/map-clusters.test.ts` | 7 | 同坐标/阈值内聚集、主色、空输入、无坐标过滤 |
| `src/pages/HomePage/utils.test.ts` | 9 | 年份/时间范围等工具 |
| `src/utils/__tests__/chunk-recovery.test.ts` | 14 | 自动重载时间窗口/防死循环、chunk 错误识别 |
| `src/utils/__tests__/size-gate.test.ts` | 12 | `classifySize` / `headroom` 边界与非法入参 |

**合计（静态）：** 23 个测试文件 = **19 个单测文件 / 171 个 `it/test` 用例** + **4 个门禁文件 / 17 个用例**；未见 `.skip`/`xit` 标记。CHANGELOG `[未发布]` 记录“测试从 154 增至 171”，与此吻合。README、贡献指南、部署教程、PR 模板仍写 154（16 文件），是 1.0.0 的旧记录。

### 覆盖与未覆盖

- **覆盖：** 数据计数/正文覆盖/关联一致性、i18n 键与年份、常量一致性、加载器与分片恢复、主题菜单、部分工具与 Markdown、专题数据算法，以及构建产物后的 gzip 预算、圆角、chunk 分割与别名解析。
- **不覆盖：** 视觉回归、真实浏览器布局与交互全量（所以贡献指南要求人眼实看 1280/390、两套主题、两种语言、真实点击放映机退出）、历史事实准确性、所有专题馆子应用的英文 DOM、全站移动端热区普查、离线/部署环境端到端。切勿把“测试全绿”当成“全站每个角落都验证过”。

---

## 关键脚本清单

| 脚本 | 作用 | 是否在 package scripts / 构建链 |
|---|---|---|
| `scripts/build.sh` | `npm run build` 的生产构建与产物拆分 | ✅ `build`；`test-gate.sh` 也会调用 |
| `scripts/dev.mjs` | 开发启动器：`npx vite --port 8001 --host 0.0.0.0`、日志时间戳、清理子进程 | ✅ `dev` |
| `scripts/test-gate.sh` | 先 build 再跑门禁 Vitest | ✅ `test:gate` |
| `scripts/setup-git-hooks.mjs` | 把 `core.hooksPath` 指到 `.githooks`（仅在 git 仓库内，失败静默） | ✅ `prepare` |
| `scripts/generate-body-shards.mts` | 核心数据生成器：分配 `shardKey`，清空并重建 `bodies/shards/*.ts`，生成 `history-index.ts`、`shard-body-map.ts`、`era-shard-map.ts`；含分片大小/覆盖日志 | ❌ 文档用 `npx tsx scripts/generate-body-shards.mts` 调用；生成产物入库 |
| `scripts/generate-history-slices.mts` | 另一份“索引层 + 按 era 正文层”生成脚本（早期/辅助；不是文档当前推荐的主生成器） | ❌ 手动 `npx tsx` 工具；勿与主生成器混用而不看 diff |
| `scripts/strip-platform-telemetry.mjs` | 清理平台遥测/占位符/字体镜像，独立部署推荐步骤 | ❌ 手动在 `npm run build` 后跑；详见部署页 |
| `scripts/translation-progress.ts` | 统计标题/摘要/正文翻译进度；文档称输出 JSON 到 `tmp/translation-progress.json`（写入 `tmp/`，被 gitignore） | ❌ 手动 `npx tsx scripts/translation-progress.ts` |
| `scripts/measure-theme-contrast.mjs` | 从 `dist/client/assets` 的 CSS 提取五主题变量，按 WCAG 计算对比度（alpha 合成） | ❌ 开发验证工具（注意 build.sh 会删除 `dist/client`，需在直接 vite build 后运行） |
| `gen-relations.ts` | **顶层** Phase 12 关系批量整理辅助脚本：从 `history`、`relations` 导入，用 `addRel` 校验节点存在后收集新关系、去重、查悬空，最后把生成的关系字面量写入 `./tmp/new-relations.txt`（`tmp/` 被忽略）。它不直接修改 `relations.ts`，也不在 `package.json` 脚本或构建流水线中 | ❌ 作者一次性/批次整理辅助；运行需 tsx，会写 `tmp/` |
| `scripts/final-merge.mjs`、`replace-pages.mjs`、`relation-overlap.mjs`、`verify-*.mjs`、`diag-*.mjs` | 开发期一次性脚本：合并去重节点、验证关联、对比度/面板对齐/主题切换器验证、诊断按钮/命中/圆角等。很多直接读源码或依赖特定运行环境，可能改动源文件或启动诊断浏览器 | ❌ 历史/诊断工具，非 npm scripts；不要当作日常构建/测试的一部分盲目运行 |

> **友情提醒：** `final-merge.mjs`、`replace-pages.mjs`、`verify-*`、`diag-*` 等明显是一次性开发脚本，仓库保留它们主要是历史/参考价值；本 Wiki 没有运行它们。

---

## 不许回归的不变量与根因

以下来自[架构说明第七节](https://github.com/lxy0714/human-history-atlas/blob/main/docs/ARCHITECTURE.zh-CN.md)与 [ABOUT](https://github.com/lxy0714/human-history-atlas/blob/main/docs/ABOUT.zh-CN.md)；每条都曾是真实 bug 的根因修复，贡献者很容易“顺手改回去”：

1. **地图容器必须保留 `isolation: isolate`。**
   - 症状：历史放映机的每个控件（包括退出按钮）都点不动。
   - 根因：地图容器原本 `z-index: auto`，不建立层叠上下文；Leaflet 的 `map-pane`（`z-index: 400`）逃出容器，画在放映机控制条（`z-index: 10`）之上。
   - 修法：给容器加 `isolation: isolate` 建立能关住 Leaflet z-index 的层叠上下文；抬高控制条 z-index 只是补丁，下一个 Leaflet 图层还会逃出来。当前 `HistoryProjector.tsx` 的地图容器与底部控制条都可见 `isolation: 'isolate'`。
2. **放映机弹层必须保留 `createPortal` 到 `document.body`。**
   - 症状：放映机打开后 **2–4 秒**内点不动。
   - 根因：祖先 `motion.div` 写了 `transform`，成为 `position: fixed` 的包含块，全屏弹层相对它而非视口定位，动画稳定前命中区域是错的。
   - 修法：`createPortal(..., document.body)` 脱离带 transform 的祖先；当前 `HistoryProjector.tsx` 仍用 `createPortal`。
3. **放映机事件流与年份读数保持纯派生自 `currentYear`。**
   - 该路径刻意不放 `AnimatePresence`（离场动画会在时长内保留旧子节点，重置后旧事件残留）；把一切派生自单一状态值，让这类 bug 在结构上不可能发生。注意 `HistoryProjector.tsx` 其他 UI 区域仍可能使用 `AnimatePresence`，但事件流/游标路径不使用。
4. **首屏文件数与禁用 chunk。**
   - 23 个文件（22 JS + 1 CSS），重视图不进首屏；由测试断言。正确手工数法：先切回时间轴，再 reload，然后立即数，避免之前打开地图留下的会话预取干扰。
5. **数据完整性。**
   - 零孤立节点、零悬空关联、零自环、零重复 id（规范化口径）；开发期找出并修掉 76 个孤立节点，测试防止回归。
6. **热区 ≥44×44，图标不放大。**
   - 靠 padding 扩大热区，视觉密度保持；放映机控件 1x 按钮 64×44、文明 combobox 144×44。贡献指南要求“动了放映机：打开、播放、拖动、重置，确认真实点击退出按钮立刻响应”；程序化 `.click()` 会绕过命中判定，曾在人类点不到的弹层上“通过”。
7. **分片加载失败不无限刷新。**
   - 30 秒内只自动 reload 一次，二次失败展示手动重试说明（146×44 按钮）；`shouldAutoReload` / `isChunkLoadError` 有单测。

---

## 为什么这样设计：取舍与代价

- **内容即代码**：换来可评审 diff、类型检查过的关联、静态自洽产物与免费归档；代价是无编辑界面、贡献门槛、仓库体积与重建成本。作者认为对一个历史项目，这个交换是对的；对有几千名随手编辑者的 wiki 则不对。
- **门禁胜过意图**：开发过程中反复出现“报告说修好了、实测没变；门禁通过其实在静默跳过；build 号偏高 2”。应对不是更相信声称，而是把每条属性变成机械可校验的：产物缺失时门禁失败、精确断言首屏 23 文件、数据不变量测试、放映机事件流纯派生。
- **性能是带测试的功能**：先量首屏传输，再移除预取（−10.63%），正文分片按需，gzip 预算有 WARN/FAIL 并写报告；没有测试强制的预算只是愿望。
- **不静默失败**：`t` 带中文 fallback、英文正文回退有可见提示、分片加载失败有明确 UI、构建产物缺失门禁失败。
- **单页静态、无后端**：可托管在任意静态主机、fork、归档，无需迁移/导出/API key；代价是无法做账号、同步、评论、协作编辑。
- **选择与放弃**：不引入新状态管理库、数据库后端、框架重写；现有工具（React、Vite、TypeScript、Radix、Tailwind、Leaflet、ECharts、Vitest）足够，且每加依赖都影响体积预算。

这些判断的直接收益可见于[功能与设计](Features-and-Design)的工程特点与本节不变量；部署形态见[部署指南](Deployment)。

---

## 架构层面的文档漂移

| 项 | 文档写法 | 当前快照 | 说明 |
|---|---|---|---|
| 中文分片 | 29 个（README、ARCHITECTURE 等） | 22 个文件 / 22 个映射 | 翻译进度页更正表也写 22 |
| 单元测试 | 154 个、16 文件（README、ARCHITECTURE、CONTRIBUTING、DEPLOYMENT、PR 模板） | 静态清点 19 文件 / 171 用例；CHANGELOG 未发布记录 171 | 门禁 17 / 4 文件一致 |
| gzip 阈值表 | ARCHITECTURE 只列 history-index、主 index、CSS、首屏合计 4 项 | 测试现有 7 项（另含 DetailPanel、relations、medieval-china-a） | 预算只增不减精神一致 |
| 首屏禁用 chunk | 文档提到 4 个或含 HistoryProjector 的 5 个 | 测试显式禁止前缀 `MapView-`/`ListView-`/`SpecialHall-`/`empires-`；固定首屏名单 22 前缀 | 以防回流为目标 |
| 主题令牌位置 | CUSTOMIZATION 说 `src/index.css` | 实际在 `src/tailwind-theme.css`（经 index.css 引入） | 改主题看实际文件 |
| 主题持久化 | ARCHITECTURE 说通过 `next-themes` 与 `safeScopedStorage` | `ThemeSwitcher` 手动 `data-theme` + `safeScopedStorage`；`next-themes` 仅见 `RelationGraphModal` | 不影响五主题功能 |
| `html lang` | CHANGELOG 未发布/ABOUT 说仍未修 | `src/i18n/index.tsx` 已同步 `documentElement.lang`；TRANSLATION-STATUS 记为已修 | 以代码与较新翻译进度为准，未浏览器复测 |
| 生成器与 `nameEn` | 文档说重跑生成器即可同步索引 | `history.ts` 旧 `CATEGORIES` 无 `nameEn`，重跑可能丢生成索引字段（未运行验证） | 重新生成后检查 diff 与测试 |
| 子路径 `CLIENT_BASE_PATH` | DEPLOYMENT 第七节称直接设 `CLIENT_BASE_PATH` 会覆盖映射 | `scripts/build.sh` 第 13 行无条件 `export CLIENT_BASE_PATH="${MIAODA_APP_ID:+/app/$MIAODA_APP_ID}"`，未设 `MIAODA_APP_ID` 时会清空直接设置的值 | 详见[部署指南](Deployment)的子路径风险提示 |
| chunk 数 | DEPLOYMENT 表格/第五节记 107，§4.3 与 CHANGELOG 记 109 | 未构建，无法复核 | 以实际构建为准 |
