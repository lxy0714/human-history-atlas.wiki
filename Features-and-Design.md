# 功能与设计：博物馆式的阅读环境

> **设计目标不是“把资料堆上网”，而是让 763 个节点、七个时代、十个文明的同时性变得可见。** 风格上它模仿博物馆展签与线装书，工程上它把性能、双语回退和数据完整性当作产品功能来做。

本页综合 [PRODUCT.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/PRODUCT.zh-CN.md)、[ABOUT.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/ABOUT.zh-CN.md)、[SOURCES-AND-INSPIRATION.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/SOURCES-AND-INSPIRATION.zh-CN.md)、[TRANSLATION-STATUS.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/TRANSLATION-STATUS.zh-CN.md)、[CHANGELOG.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/CHANGELOG.zh-CN.md) 与当前源码。事实快照为提交 `82a6506`；本 Wiki 没有实际运行或测试项目。

**本页目录**

- [产品定位与设计原则](#产品定位与设计原则)
- [博物馆风格：从展签、线装书到卫星考古](#博物馆风格从展签线装书到卫星考古)
- [五套主题与字体排印](#五套主题与字体排印)
- [双语支持与完成度](#双语支持与完成度)
- [主要功能特性](#主要功能特性)
- [工程特点：把性能与正确性焊进测试](#工程特点把性能与正确性焊进测试)
- [可访问性与响应式](#可访问性与响应式)
- [内容与代码的许可边界](#内容与代码的许可边界)

---

## 产品定位与设计原则

### 它要解决什么

主流历史阅读方式——教科书给章节、百科给条目、视频给叙事——都擅长深度，都不擅长**同时性**。它们很难让你一眼看出：秦统一中国那年地球上还在发生什么？玛雅崩溃是在诺曼征服之前还是之后？哪些文明同一时刻处于巅峰？

项目的回答是：让同一批内容拥有四种读法，并让节点间的关联成为**带类型、可遍历、可测试的一等数据**，而不是事后补的装饰。

### 五条产品原则

来自[产品介绍](https://github.com/lxy0714/human-history-atlas/blob/main/docs/PRODUCT.zh-CN.md)：

1. **结构先于细节**：每个视图都为揭示一种关系而存在，不只是展示记录。
2. **不静默失败**：缺译文、分片加载失败、构建产物读不到，每一种都要显形并被处理。
3. **性能是带测试的功能**：不被强制的首屏预算只是愿望；本项目的门禁会让测试失败。
4. **对来源诚实**：内容库明说是 AI 辅助写作、可能有错；隐藏来源比没用更糟。
5. **够得着**：44px 热区、键盘可导航菜单、实测对比度、移动底部 Tab；无障碍要验过而不是声称。

### 它刻意不做的事

| 不做 | 原因 |
|---|---|
| 可编辑 wiki | 没有编辑界面、账号、修订历史；内容即代码，靠 PR 评审 |
| CMS | 没有数据库、后台；部署极简、内容有版本 |
| 权威参考书 | AI 辅助写作，未经同行评议，可能有错 |
| 课程平台 | 有学习路径，但没有评分、班级、进度锁 |

---

## 博物馆风格：从展签、线装书到卫星考古

[来源与灵感](https://github.com/lxy0714/human-history-atlas/blob/main/docs/SOURCES-AND-INSPIRATION.zh-CN.md)把视觉与交互语言的出处讲得很具体：

| 灵感来源 | 落在产品里的样子 |
|---|---|
| **博物馆展柜与展签** | 默认主题是深色木质展柜配暖金细线；节点卡片像展签：方角（2px）、细线、密集小字、左对齐 |
| **线装书** | 中文内容的竖排阅读模式从右至左、从上到下，配衬线中文字体，是真正的版式模式；竹简主题延伸了墨写竹简的配色 |
| **宣纸与墨** | 宣纸（素白长读）与墨夜（OLED 黑金）来自纸墨传统；羊皮纸是西方对应物——阅读环境不同，所以有五套主题 |
| **卫星考古** | 底图选 Esri World Imagery 而非政区图：现代国界对多数历史节点是时代错置，河流、海岸、山口、沙漠才是长期约束 |
| **时间轴工具与大战略游戏** | 文明泳道与历史放映机欠了平行时间轴图表和时代推进界面的债：看着时间流动，是感受尺度的一种有效方式 |

### 被工程强制的“形状语言”

- **2px 圆角规则**：`postcss-radius-normalize.cjs` 作为 PostCSS 插件（在 `postcss.config.cjs` 注册），会在构建期把几乎所有大于 2px 的非圆形 `border-radius` 改写成 2px。只有圆形/胶囊语义值（`50%`、`999px`、`9999px` 等）、`var(--radius-*)`、`calc(...)`、继承值等豁免。组件里写 `rounded-lg` 活不过构建——这是刻意的，防止展签式的方角身份悄悄跑偏。
- **没有 emoji**：全站 emoji 是刻意清除的；图标统一用 `lucide-react`。贡献指南明确把“重新引入 emoji”列为会被快速拒绝的改动。
- **高密度字号**：正文 13px、标签 10px 是参考型界面的刻意选择，不是博客式的宽松排版；改字号需要重新检查移动端版式。
- **热区与图标分离**：热区扩大到 ≥44×44 靠 padding，不是放大图标本身；视觉密度保持不变。

> **当前源码位置提示：** 仓库的[自行修改教程](https://github.com/lxy0714/human-history-atlas/blob/main/docs/CUSTOMIZATION.zh-CN.md)写主题令牌在 `src/index.css`；当前快照里五套主题的变量块实际位于 `src/tailwind-theme.css`（由 `src/index.css` `@import`），选择器是 `html[data-theme="museum|ink|parchment|xuanzhi|bamboo"]`。改主题时以当前源码为准。

---

## 五套主题与字体排印

### 五套主题，五种阅读环境

不是换配色，而是五套刻意设计的阅读语境；每套都做过对比度实测。主题切换器在顶栏，选择会通过 `safeScopedStorage` 持久化（当前 `ThemeSwitcher.tsx` 用 `app-theme` 键，并写入 `html[data-theme]`）。

| Key | 名称 | 性格 / 适用 |
|---|---|---|
| `museum` | **博物馆**（默认） | 深色木质展柜、暖金；夜间阅读、展览感 |
| `ink` | **墨夜** | 纯黑 OLED、黑金高对比；夜晚、OLED 屏 |
| `parchment` | **羊皮纸** | 暖调陈纸；长文阅读、日光下护眼 |
| `xuanzhi` | **宣纸** | 素白宣纸；最干净的长读，接近印刷 |
| `bamboo` | **竹简** | 青墨绿汉简质感；古典中式审美 |

**对比度是量出来的：** 文档记录五套主题的细线、焦点环与顶栏边框全部达到 **WCAG 3:1**，计算时半透明颜色先与实际背景做 alpha 合成，再算相对亮度比值；顶栏下边框文档记录实测 3.21。仓库提供 `scripts/measure-theme-contrast.mjs` 从构建产物 CSS 中提取主题变量复算（脚本读取 `dist/client/assets`，属于开发验证工具，非 npm 脚本）。

### 字体与字阶

字体在 `index.html` 里从 Google Fonts 加载：

```html
<link href="https://fonts.googleapis.com/css2?family=ZCOOL+XiaoWei&family=Noto+Sans+SC:wght@400;500;700&family=Noto+Serif+SC:wght@400;600;700&display=swap" rel="stylesheet" />
```

当前源码的字体变量大致为：

```css
--font-sans: 'Noto Sans SC', 'PingFang SC', 'Microsoft YaHei', -apple-system, ... sans-serif;
--font-display: 'ZCOOL XiaoWei', 'Noto Serif SC', 'Songti SC', 'STSong', serif;
--font-serif: 'Noto Serif SC', 'Songti SC', 'Source Han Serif SC', Georgia, ... serif;
```

- **站酷小薇（ZCOOL XiaoWei）**：标题 / 展示字
- **Noto Sans SC**：正文无衬线
- **Noto Serif SC**：衬线、长文与竖排古籍

三个字族均以 SIL Open Font License 1.1 发布；但**字体托管在 Google Fonts**，加载会把访客 IP 发给 Google，对隐私或中国大陆访问有影响时应自托管（见[部署指南](Deployment)与[许可与局限](Licensing-and-Limitations)）。Noto CJK 字族体积大，自托管要考虑子集化或接受数 MB 负载。

---

## 双语支持与完成度

这是项目最值得说清楚、也最容易看花眼的部分。**结论先行：界面、标题、摘要、年份与分类标签已全量双语；长文正文远远没有。**

### 当前覆盖（以较新的 README 与翻译进度页为准）

最近实测日期（文档记录）：**2026-11-21**。

| 层 | 中文 | 英文 | 说明 |
|---|---|---|---|
| 界面词典 `src/i18n/en-US.ts` | 完整 | **文档记 580 键 / 59 组，零缺失** | 测试锁定所有 `t()` 字面量键存在；本快照对文件求值清点为 59 组、578 个叶子条目（含 1 个函数），见下方口径说明 |
| 四大主视图可见文案 | 完整 | **时间轴 / 地图 / 列表 / 专题馆均“零中文”** | 浏览器实测可见文本节点，只余顶栏 logo `史`（有意保留）；此测量不等于全站每个角落 |
| 节点标题 + 摘要 | 763 | **763 / 763，100%** | `src/data/i18n/en-node-meta.ts`；测试与索引一一对应，中文残留 0 |
| 年份显示串 | 763 | **763 / 763，零回退** | `src/i18n/year-display.ts` 把数据里预存的中文 `yearDisplay` 转英文，确定性串转换 |
| 时代 / 分类 / 文明名称 | 7 + 6 + 10 | **23 / 23** | 两份常量 `history-constants.ts` 与生成的 `history-index.ts` 都带 `nameEn`，测试锁定一致 |
| 时代简介 | 7 | **7 / 7** | `descriptionEn` |
| 帝国名 + 首都名 | 37 + 33 | **37 / 37 + 33 / 33** | 文档记录 |
| 专题馆卡片标题 + 简介 | 27 | **27 / 27** | `SPECIAL_TOPICS` 的 `titleEn` / `descriptionEn` |
| **长文正文** | 763 节点，约 **810,738 汉字** | **15 / 763 节点（7,649 英文词），约 2.0%** | `prehistoric-others` 10 节点 4,257 词；`ancient-others` 5 节点 3,392 词；其余 748 节点回退中文并显示提示 |

**尚未逐个做英文态 DOM 实测的范围：** 专题馆内部 27 个子应用、详情面板的长文区、移动端底部 Tab。

**剩余工作量的诚实上界：** 当前源码中 `src` 下共有 137 个 `.tsx`，其中 82 个仍含中文字符（本 Wiki 静态清点，与翻译进度页一致）。含中文不等于未翻译——其中部分是代码注释、传给 `t()` 的中文 fallback 字面量（这是正确且必需的）或数据；但它是剩余界面清扫工作的上限。

### 回退机制：不静默失败

- **界面文案**：`t(key, fallback)` 永远带中文 fallback；键缺失时显示中文，而不是 `common.filter` 这种裸键。
- **分类/文明/时代标签**：`ln(entry, fallback)` 英文态优先取 `nameEn`，缺失回退中文名。
- **节点元数据**：`nt(node)` / `ns(node)` 按节点 id 查 `EN_NODE_META`；没有匹配 id 的非节点对象（成就、学习路径、词条等）原样返回自身标题/摘要。这套设计让全站批量接线安全，不会把非节点对象错译。
- **节点正文**：`loadNodeBodyBilingual(nodeId, lang)` 返回带 `isFallback` 的 `BilingualBodyResult`。未登记英文分片或缺少该节点英文正文时，返回中文 `text`、`lang: 'zh-CN'`、`isFallback: true`，`DetailPanel` 渲染中文正文并显示明确的提示卡（英文界面为 “English version not yet available” / 中文本地化对应提示）。**提示卡是功能，不要为了让覆盖率好看而删掉它。**
- **性能**：英文词典与 `EN_NODE_META` 都是动态 import；纯中文会话为 i18n 不增加下载字节，因此英文覆盖多少不影响首屏预算。

### 已修复与仍待办（文档记录）

已关闭的问题（见[翻译进度页](https://github.com/lxy0714/human-history-atlas/blob/main/docs/TRANSLATION-STATUS.zh-CN.md)与 CHANGELOG）：时代/分类/文明名未接线翻译、已译元数据从未被任何组件渲染（修复为 137 处渲染点接线）、英文态搜索失效（改为中英双查）、英文标签按汉字密度硬截断成乱码（改为 `smartTrim()`）、城市记忆英文丢节点、`<html lang>` 不更新（当前 `src/i18n/index.tsx` 已有同步 effect）、年份量级误译（`300万年前` 曾被译成 300 million，已修为 3 million）等。

仍存在 / 待办：

- 长文正文 748 个节点仍为中文回退（已知缺口，非 bug）；剩余约 81 万字。
- 零散界面字面量仍在清理（如筛选一处、播放、时代目录、舒适/紧凑、部分计数串等，见翻译进度页“仍未关闭”）。
- 专题馆子应用与移动端个别区域未逐一实测。

> **口径说明（差异来源）：** README 与翻译进度页顶部记“580 键、零缺失”，翻译进度页 §3.1 与 CHANGELOG 历史段又记“58 组、539 个叶子键”；对当前 `en-US.ts` 求值清点得到 **59 个顶层分组、578 个叶子键**（其中 `sidebar.nodesCount` 是函数）。可确定的是键数在 500+ 且 `i18n-keys.test.ts` 静态检查所有 `t('...', ...)` 字面量键都能在 `enUS` 找到；精确总数请以 `npm test` 与脚本口径为准。另有 ARCHITECTURE、DATA-FORMAT、PRODUCT、ABOUT、CONTRIBUTING 中仍写 `EN_NODE_META` 为 133 个节点或“630 个缺英文元数据”，那是旧状态，当前文件已是 763 条。

---

## 主要功能特性

| 功能 | 说明 | 依据 |
|---|---|---|
| **763 个节点，全部带长文正文** | 没有占位词条；每个节点 `hasBody: true`，正文按 22 个分片懒加载；约 81 万汉字 | README、翻译进度、索引清点 |
| **四种主视图** | 时间轴、世界地图、百科列表、专题馆；共享索引、关联图与详情面板 | 见[四种阅读方式](Four-Ways-to-Explore) |
| **历史放映机** | 全屏播放；年份游标从公元前 300 万年推进到至今；地图与事件日志同步累积；可暂停/拖动/加速/重置 | 产品介绍、源码 `HistoryProjector.tsx` |
| **文明泳道** | 十条文明并行泳道共用一根时间轴，看同时性 | 产品介绍、`SwimLaneView.tsx` |
| **五套主题** | 博物馆、墨夜、羊皮纸、宣纸、竹简 | README、`ThemeSwitcher.tsx` |
| **竖排古籍版式** | 面向中文正文的从右至左竖排阅读，真版式非旋转 | 产品介绍、`DetailPanel.tsx` |
| **专题馆 27 个策展应用** | 关系图谱、时间胶囊、历史测验、史学堂、文明图鉴、纪年对照表、城市兴衰、法律史、瘟疫史等 | `SPECIAL_TOPICS` |
| **学习路径、术语表、测验与成就** | 10 条学习路径、术语词典、选择题与简答题、错题本、成就、进度追踪 | 史学堂卡片、`specials.test.ts` 等 |
| **收藏与掌握标记** | 本地收藏、已读/已掌握，驱动进度与成就 | `useHistoryStore.ts`、`DetailPanel.tsx` |
| **搜索与全文搜索** | 默认标题+摘要，可选全文；英文态中英双查 | `Header.tsx`、`useHistoryStore.ts`、翻译进度 |
| **随机探索与“为什么看它”提示** | 顶栏随机探索 / `R` 快捷键；随机选中后弹出提示说明选择理由（来自哪个时代/文明、为何值得看等） | `Header.tsx`、`useKeyboardShortcuts.ts`、`en-US.ts` 的 `header.whyExplore` / `reason1..5` |
| **时间滑块与时代氛围** | 底部时间范围、背景随时代变化、播放时代介绍卡 | `TimeSlider.tsx`、`HomePage.tsx` |
| **阅读状态记忆** | 视图模式、主题、语言、收藏、时间范围、时间轴滚动位置等存在当前浏览器 | `useHistoryStore.ts`、`safeScopedStorage.ts` |
| **关联图谱与路径** | 六类带类型关系 + 显式相关；详情面板列出关联原因；专题馆有全量关系网、人物关系网、六度空间、因果链、师承世系 | `relations.ts`、专题馆 |
| **双语界面** | 中英切换，可持久化；缺失内容带提示回退 | 见上节 |

> 文档中提到的“帝国对比”“日常生活”“城市史”“术语表”“学习路径”“测验与成就”等能力，有些是顶层专题卡片，有些嵌在“帝国疆域”“文明日常”“城市兴衰”“史学堂”“历史测验”等专题内部；当前顶层卡片共 27 张。具体见[四种阅读方式](Four-Ways-to-Explore)。

---

## 工程特点：把性能与正确性焊进测试

这一节是产品页与 README 都反复强调的部分：**每条声称的属性都由机械校验兜底。** 完整实现与不变量见[架构说明](Architecture)；这里给读者与 fork 者的速览。

### 1. 内容即代码

- 整个语料在 `src/data/`，以带类型的 TypeScript 存在，不在数据库里；每一处史实修正都是可评审的 diff；悬空 `relatedNodeIds` 是编译/测试错误；图谱是静态产物，任意 commit 都是一个自洽版本。
- 代价：没有编辑界面、贡献者得会用 git、仓库体积大（`src/data` 约 4.88 MB，其中正文分片与聚合文件占大头）、加内容要重新构建。
- 三层加载：`history-index.ts`（生成的首屏索引）→ `history.ts`（完整节点，含描述）→ `bodies/shards/*.ts`（长文，按节点按需取）。

### 2. 首屏预算由测试强制

- 干净首屏精确取 **23 个文件（22 个 JS + 1 个 CSS）**；当前 `bundle-gzip-gate.test.ts` 用固定前缀名单静态计算首屏体积，名单不含 `MapView`、`ListView`、`SpecialHall`、`empires` 等重模块，并有专门断言禁止它们混入首屏名单。文档在别处也把 `HistoryProjector` 列为不得进首屏的懒加载模块（当前门禁的显式禁止前缀是前述四个）。
- 文档记录：移除四个非首屏视图/数据 chunk 的预取，使首屏传输减少 **10.63%**；这些 chunk 仍可懒加载，只是不再预取。
- 正文切成 22 个当前分片（按 era + civilization 分组，过大的再按年份二分），打开一个节点只取它所在的分片。

### 3. 双层 gzip 门禁（当前测试里的真实阈值）

口径：`node:zlib.gzipSync(raw, { level: 9 }).length`。每个对象有 WARN 与 FAIL 两档；`classifySize()` 返回 `FAIL` / `WARN` / `NEAR`（距 WARN 不足 5%）/ `OK`。当前门禁测试断言没有任何对象达到 FAIL，并专门断言 `medieval-china-a` 命中 NEAR；报告写入 `dist/output_resource/size-report.txt`。

| 对象 | WARN（gzip 字节） | FAIL（gzip 字节） | 备注 |
|---|---:|---:|---|
| `history-index` | 134,000 | 152,000 | 按 `history-index-` 前缀 |
| 主 `index` | 92,000 | 104,000 | `index-` 且 gzip > 20 KB |
| CSS 合计 | 54,000 | 62,000 | 所有 `.css` |
| `DetailPanel` | 18,000 | 20,000 | 当前测试新增于文档阈值表之外 |
| `relations` | 32,000 | 37,000 | 同上 |
| 首屏合计 | 669,000 | 760,000 | 固定 22 个 JS 前缀 + CSS |
| `medieval-china-a` 分片 | 110,000 | 137,000 | 文档记录实测 **109,334**，余量 666 字节（0.61%） |
| 其他单分片软上限 | 110,000 | — | 文档口径；当前测试对 `medieval-china-a` 单独设阈 |

- **测不到就失败**：门禁在 `dist` 产物缺失时抛错/断言失败，不会静默跳过。文档早期版本曾静默通过，被作者视为比没有门禁更糟。
- **别的 raw 体积防线**：`bundle-gate.test.ts` 还检查 `history-index` raw 在 100–600 KB、`DetailPanel` chunk raw < 80 KB、入口 `index` raw < 350 KB、七个时代的正文分片都存在且 > 10 KB，以及除 `history-index` 外没有 > 400 KB 的 `history-*` 大包回潮。
- **称重口径提醒**：文档提醒手动称重应用 `curl -H 'Accept-Encoding: gzip'`；Node 的 `fetch` 会自动解压、`curl --compressed` 可能协商到 brotli，都会得到与 gzip 预算不符的数。自动化门禁则直接读产物文件做 `gzipSync(level 9)`。

### 4. 分片加载自愈与错误边界

- `lazyWithRetry` 对动态 import 失败做重试（默认 `retryAttempts = 2`，退避 1s、2s），耗尽后抛出名为 `ChunkLoadError` 的错误。
- 视图级错误被 `ViewErrorBoundary` 捕获；若是 chunk 加载错误，`HomePage` 用 `shouldAutoReload(lastTime, now)` 判定：30 秒内最多自动重载一次，二次失败改为展示 `ChunkLoadErrorView` 的本地化说明与手动重载按钮（文档记录按钮 146×44），**绝不无限刷新**。
- `history-loader.ts` 自身也有超时与重试（索引加载超时 15s；正文/英文分片加载有重试与错误记录），并在加载失败时给出可重试状态。分片加载失败场景的完整中文说明由界面提供。
- 一个视图坏了不会拖垮整座图谱：每个视图被 `ViewErrorBoundary` 包裹，外层还有 `react-error-boundary` 的 ErrorBoundary 与全局错误处理 hook。

### 5. 形状语言、无障碍、双语回退都进入构建/测试

- 2px 圆角由 PostCSS 插件在构建期改写，`css-radius-guard.test.ts` 对构建产物 CSS 再做一次门禁检查。
- 入口 `index.tsx` 有 `StrictMode`、`AppContainer`、ErrorBoundary；`React Router` 负责根路由与 404。
- `src/index.css` 与 `src/tailwind-theme.css` 承载主题 CSS 变量、字体与全局样式；`src/typography.css` 用 `@tailwindcss/typography` 定制长文 `prose` 样式。

---

## 可访问性与响应式

### 文档与测试支持的“已做”

- **对比度实测**：五套主题的细线、焦点环、顶栏边框全部达到 **WCAG 3:1**；半透明先 alpha 合成再计算；文档记录顶栏下边框实测 3.21。
- **热区 ≥44×44**：文档与变更日志记录扩大热区靠 padding、不放大图标；放映机控件 1x 按钮 64×44、文明 combobox 144×44；移动端热区目标 ≥44×44。`AppEvents`/样式层还有响应式处理，窄屏使用移动底部 Tab。
- **键盘可用的菜单**：主题与语言切换器是完整的 `role="menu"` 实现，支持方向键、Home/End、Escape；ThemeSwitcher 使用 portal 渲染并基于视口翻转/夹取面板位置（`theme-menu.ts` + `theme-menu.test.ts`）；语言切换器同样有键盘测试。
- **焦点与语义**：详情面板有关闭/收藏/切换竖排等 `aria-label`；筛选、目录、时间滑块等控件带 `aria-label` / `aria-expanded`。更细的动效减弱偏好与全站键盘遍历未在文档中逐项声明，不要假定已全部审计。
- **响应式**：文档记录做了五档宽度的多端视觉核对；PR 检查要求浏览器实看 1280px **与** 390px、两套主题、两种语言；移动端底部 Tab Bar 在窄屏出现，时间轴和详情面板均是响应式布局。

### 诚实边界

- **全站移动端 <44px 热区普查尚未完成**（ABOUT、CHANGELOG 未发布条目、CONTRIBUTING 均提到）。已有的是重点控件实测/设计目标，不等于全站每一处都审计过。
- CHANGELOG 未发布条目仍把 `document.documentElement.lang` 不更新、时代名与分类名英文态仍显示中文列为“未修缺陷”；但同一时期的 README、翻译进度页与当前源码显示：`I18nProvider` 已有同步 `<html lang>` 的 effect，`ERAS` / `CATEGORIES` / `CIVILIZATIONS` 已有 `nameEn` 且 `constants-parity.test.ts` 锁定两份常量一致。**本 Wiki 以较新的 README/翻译进度页/当前源码为准，认为这些项已修，但未在浏览器重测；这是文档内部明显未同步的一处。**
- 没有 WCAG 全面认证或第三方无障碍审计的声明；文档只支持上述已测量或已测试的具体属性。

---

## 内容与代码的许可边界

| 类别 | 覆盖什么 | 许可 | 关键义务 |
|---|---|---|---|
| **代码** | 应用源码、组件、加载/渲染/存储逻辑、脚本、配置、测试；数据结构、字段名、标识符、坐标与日期等事实/功能元素按 `LICENSE-CONTENT` 说明归代码许可 | **MIT** | 保留版权与许可声明 |
| **历史文字内容** | `src/data/bodies/` 与分片正文；`history.ts`/`history-index.ts` 的标题、摘要、描述；术语表 `glossary.ts`；展览与随笔文本（`empires.ts`、`city-history.ts`、`daily-life.ts`、`learning-paths.ts`、`empire-comparison.ts` 等）；以上所有语言的译文 | **CC BY-SA 4.0** | 署名、附许可链接、注明修改；衍生作品沿用同一许可；不得加额外法律/技术限制；允许商用 |
| **第三方素材** | Esri 卫星瓦片、CARTO/OSM 暗色底图与标注（源码可见）、Wikimedia Commons 图片（运行时外链）、Google Fonts 托管字体、npm 依赖、平台构建工具链 | **各自条款** | 不在这两个许可内；保留地图署名；公开/商用前核对 Esri、Wikimedia、字体与依赖许可 |

- **历史事实不受版权保护**：没有人拥有“秦统一”的年份；CC BY-SA 保护的是本项目的文字表述，不是事件本身。
- **项目内容是 AI 辅助写作，不是权威参考**：许可授予你使用文字的权利，**不保证准确性**；不要把它当论文/法律/新闻/课堂考评的权威引用。
- 贡献即同意：代码贡献以 MIT，内容与翻译贡献以 CC BY-SA 4.0 发布；不要粘贴受版权保护的书籍、付费墙文章或另一部百科的文字。

完整义务、署名模板、第三方风险与限制，见 **[Licensing-and-Limitations](Licensing-and-Limitations)**。
