# 开发与贡献：翻译、纠史实、代码与文档

> **这是一个按余力维护的个人开源项目，没有 SLA；但它对贡献有明确偏好与硬规则。** 最需要的是英文翻译（最大缺口）与带来源的史实纠错（在历史项目里价值最高）；最不需要的是换框架重写、加后端、放宽门禁或无来源的“修正”。

本页综合 [CONTRIBUTING.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/CONTRIBUTING.zh-CN.md)、[CUSTOMIZATION.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/CUSTOMIZATION.zh-CN.md)、[TRANSLATION-STATUS.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/TRANSLATION-STATUS.zh-CN.md)、`.github/` 模板、`package.json` 与当前源码/测试。事实快照为提交 `82a6506`；**编写 Wiki 时未运行任何测试或构建**，命令与数量均来自仓库文件与文档记录。

**本页目录**

- [贡献什么最有用](#贡献什么最有用)
- [本地校验命令](#本地校验命令)
- [代码规范与工程纪律](#代码规范与工程纪律)
- [数据与史实贡献](#数据与史实贡献)
- [翻译与双语贡献](#翻译与双语贡献)
- [新增文明、专题馆与功能的步骤](#新增文明专题馆与功能的步骤)
- [提交信息、PR 流程与评审预期](#提交信息pr-流程与评审预期)
- [测试覆盖与边界](#测试覆盖与边界)
- [贡献的许可与行为准则](#贡献的许可与行为准则)

---

## 贡献什么最有用

[贡献指南第一节](https://github.com/lxy0714/human-history-atlas/blob/main/docs/CONTRIBUTING.zh-CN.md)按优先级列出：

1. **英文翻译**——遥遥领先的最大缺口。长文正文仅 15/763 有英文，约 81 万汉字待译；专题馆内部与部分界面字面量也未清扫完。
2. **史实纠错**——在历史项目里重要性高于一切，哪怕数量排第二。**必须带来源。**
3. **无障碍修复**——已知未修缺陷见更新日志；全站移动端 <44px 热区普查未完成。
4. **带复现步骤的 bug 报告**——尤其只在特定视口或主题下出现的。
5. **文档改进**——中英任一语言，最好成对更新。

**项目不需要的：** 换框架重写、引入新状态管理库、加数据库后端、重新设计。那些是选择，不是缺口。范围蔓延（例如一个翻译 PR 顺手重构加载器）会被要求拆分。

---

## 本地校验命令

```bash
git clone https://github.com/lxy0714/human-history-atlas.git
cd human-history-atlas
npm install
npm run lint       # typecheck + eslint
npm test           # 源码单测 + 数据完整性测试
npm run build      # 生产构建（需要 Bash）
npm run test:gate  # 构建产物门禁（脚本内部会再执行一次 build）
```

文档记录的“干净检出基线”是 `npm test`、`npm run build`、`npm run test:gate` 全过；如果干净检出后失败，贡献指南说“那就是 bug——先提 issue，别绕过去”。

### 数量基线（重点：文档不一致时怎么理解）

| 来源 | 单元测试 | 门禁测试 | 说明 |
|---|---|---|---|
| README、CONTRIBUTING、DEPLOYMENT、PR 模板 | 154 通过（16 文件） | 17 通过（4 文件） | 1.0.0 时的记录 |
| CHANGELOG `[未发布]` | 从 154 增至 **171** | — | 新增常量一致性、词典零缺失键、年份零回退三套 |
| 当前源码静态清点（本 Wiki） | **19 个文件 / 171 个 `it/test` 用例** | **4 个文件 / 17 个用例** | 未运行；未见 `.skip` |

贡献要求是**数量 ≥ 154、门禁 17 个通过、不得删测试或放宽门禁**；当前实际单测静态为 171。看到 171 不是错误。`bundle-gzip-gate.test.ts` 等门禁有专门的 NEAR/FAIL 断言，别为了通过而改阈值。

### Git 钩子

- `prepare` → `scripts/setup-git-hooks.mjs` 在 `npm install` 时把 `core.hooksPath` 指到 `.githooks`（只在 git 仓库且存在 pre-commit 文件时；失败静默不阻断 install）。
- `.githooks/pre-commit` 调 `npm run precommit`，即 `npm run lint`。它**只跑 lint**，不代替测试、构建与门禁。
- 紧急可 `SKIP_GIT_HOOKS=1 git commit ...` 或 `--no-verify`，但别把绕过当成通过。

---

## 代码规范与工程纪律

来自 CONTRIBUTING §3.3、CUSTOMIZATION、PR 模板：

- **沿用既有风格**，`npm run lint` 必须过。ESLint 使用 `@lark-apaas/coding-presets-react` 的 client 预设，忽略 `dist`、`source_package`、`**/components/ui/**`；`typecheck` 用 `tsc -p tsconfig.app.json`；两者并行组成 `lint`。
- **不要为了让改动通过而放宽门禁。** 体积门禁红了说明改动太大或形状不对——去拆分片、减少首屏依赖，而不是抬阈值。`medieval-china-a` 已贴近上限（文档记录 109,334 / 110,000 字节 gzip，余量 666 字节）。
- **不要先斩后奏加依赖。** 体积预算是真的；新增依赖的 PR 还必须更新[第三方素材声明](https://github.com/lxy0714/human-history-atlas/blob/main/docs/THIRD-PARTY-NOTICES.zh-CN.md)里的依赖许可清单。
- **行为变更要补测试或改测试**，测试数量不该往下掉；当前单测 171 个（静态）。
- **保留两条放映机修法：** 地图容器 `isolation: isolate`；弹层 `createPortal` 到 `document.body`。不要用抬高控制条 z-index 之类的补丁替代根因修复；改地图/放映机后必须用**真实点击**验证退出按钮立即可响应，程序化 `.click()` 会绕过命中判定。
- **不要引入 emoji**；图标用 `lucide-react`。不要绕过 2px 形状语言（`postcss-radius-normalize.cjs` 会强制改写）；如果确要改，那是改产品身份，应在 PR 中说明而不是当 bug 修。
- **热区扩大靠 padding，不放大图标**；保持视觉密度与热区分离。
- **不静默失败：** 新界面文案要接入 `t(key, '中文 fallback')` 并在中英词典加键；不要删英文正文回退提示，不要加空占位翻译，不要用 `console.*` 绕过检查或在产物门禁测试里引入不适配 node 测试环境的 logger（测试文件注释说明 `no-console` 规则与 logger 在 node 环境下的兼容问题）。
- **图片/第三方：** 不要引入未授权图片；现有 `wikimedia-images.ts` 是外链配图，新增需注意来源与许可。
- **浏览器实看：** 至少在 1280px 与 390px、两套主题、两种语言下检查；视觉测试抓不到布局回归。视觉类 issue 请附截图。

---

## 数据与史实贡献

### 史实纠错——最有价值的贡献

必须提供（对应 [`.github/ISSUE_TEMPLATE/factual-correction.yml`](https://github.com/lxy0714/human-history-atlas/blob/main/.github/ISSUE_TEMPLATE/factual-correction.yml) 与 CONTRIBUTING）：

| 必填 | 示例 / 说明 |
|---|---|
| 节点 id | 如 `qin-unification`（模板标题格式 `[fact] <node-id>: `） |
| 当前文字 | 原文中出现问题的那一句，原样贴出 |
| 更正文字 | 你的替换文本 |
| 来源 | 学术著作、一手文献、考古报告或机构出版物 |
| 该来源为何权威 | 一句话说明 |
| 学界是否存在分歧 | 是/否/不确定；若存在分歧，考虑改用 `disputed` 字段并同时保留两种立场 |

**不算来源的：** 另一部百科、另一个 AI 的输出、无出处的博客、“众所周知”。带来源的更正会被合并；不带来源的会被讨论。带来源的改动请把来源写进 commit body。宁可被纠正，不愿被辩护。

**不要用翻译来“顺手修史实”**：翻译不得增删或软化史实断言；发现中文有错应另开事实更正 issue。翻译或提交内容时不要粘贴受版权保护的书籍、付费墙文章或另一部百科；事实不受版权保护，别人的文字受。

### 修订条目与新增节点（操作摘要）

完整字段、真实示例与数据文件表见 **[Data-and-Timeline](Data-and-Timeline)**；这里给贡献流程要点：

1. **定位源头**：多数节点在 `src/data/history.ts` 或它 spread 的 `phase*.ts` 文件中。`history-index.ts` 是生成物，禁止手改。
2. **改元数据**：标题、年份、摘要、分类、关联等在节点对象上改；有争议加 `disputed`。
3. **改正文**：中文长文在 `src/data/bodies/shards/` 对应分片（通过索引的 `shardKey` 或搜索 id 定位）；英文正文在 `src/data/bodies/en/shards/` 并在 `src/data/en-shard-body-map.ts` 登记。
4. **修改英文标题/摘要**：改 `src/data/i18n/en-node-meta.ts`；当前 763 条全覆盖，不要加空占位。
5. **改关联**：轻量相关改节点 `relatedNodeIds`（不得空、不得悬空、不得自引用）；类型化关系改 `relations.ts`（双向对称、六类型之一）。旧 id 需在 `ID_LEGACY_MAP` 登记，或彻底清理引用。
6. **重新生成（改了 `history.ts` / 节点结构 / 正文源头后）**：

```bash
npx tsx scripts/generate-body-shards.mts
```

   文档要求把生成结果与源码改动一起提交；重点检查 `history-index.ts`、`bodies/shards/*.ts`、`shard-body-map.ts`、`era-shard-map.ts` 的 diff。`scripts/translation-progress.ts` 的进度统计也会读取生成的索引/分片。

> **本 Wiki 静态阅读发现的两个坑（未运行验证）：**
> 1. 生成器会**先清空再重建** `bodies/shards/*.ts`，其数据来自 `history.ts`/`phase*.ts` 节点的 `description`。而 CUSTOMIZATION 教程又让贡献者直接改分片里的文字。若只改分片而不改生成源头，下次运行生成器会覆盖你的修改；务必按“改源头/按教程执行并核对生成结果”的流程，提交前看 diff。
> 2. 生成器从 `history.ts` 导入 `CATEGORIES`，而 `history.ts` 顶部旧 `CATEGORIES` 没有 `nameEn`；当前生成索引里的 `CATEGORIES` 却有 `nameEn` 且被 `constants-parity.test.ts` 锁定。直接重跑生成器按代码字面可能丢掉该字段，导致英文分类名回退或测试失败。遇到此情况不要在 PR 里删测试，应补齐生成源头/模板或向维护者报告。

7. **测试期望更新**：当前测试把节点总数与时代分布写死（`history-slices.test.ts`：总数 763、各时代 10/80/173/246/108/70/76、`hasBody` 763；`year-display.test.ts`：763 个节点；`constants-parity.test.ts`：23 个英文化名称）。新增节点/文明后需要**有意识地更新这些期望值**并保证语义不弱化（例如不是删掉“每个节点有正文”的断言），不要用放宽门禁来让旧断言通过。
8. **拆过大的分片**：为超限分片建兄弟分片（例如 `medieval-china-b.ts`），按朝代/时期整块迁移内容、更新分片映射/生成流程并重跑门禁；**不要抬阈值**。当前 `medieval-china-a` 最紧张。

### 数据完整性测试覆盖（供自查）

- `history-slices.test.ts`：总节点、各时代计数、`hasBody`、每个节点正文都能在对应分片找到、无多余/重复、`medieval` 至少拆两片、抽样正文与源一致等。
- `association-consistency.test.ts` / `relations.test.ts` / `relation-stats.test.ts`：零孤立/悬空/自环/重复（规范化后）、typed 双向对称、统计重算与容斥恒等、页面不得写死 1374/2396/687 等数字。
- `final-stats.test.ts`、`stats-real.test.ts`：数据规模输出与基本断言。
- `i18n.test.ts`、`i18n-keys.test.ts`、`constants-parity.test.ts`、`year-display.test.ts`：元数据质量、英文无中文残留、词典零缺失、两份常量一致、763 节点年份零回退。
- `specials.test.ts`：干支/生肖等专题数据算法。

---

## 翻译与双语贡献

这是最大的缺口，也是翻译进度页给出的“十分钟 / 一小时 / 一个周末”三档任务来源。

### 当前缺口（以较新翻译进度页为准）

- **已覆盖：** 四主视图可见文案、界面词典、763 节点标题与摘要、763 节点年份显示串、23 个时代/分类/文明名、7 时代简介、帝国名 37/37、首都名 33/33、专题馆卡片 27/27。
- **未覆盖：**
  - 长文正文：仅 **15 / 763 节点**（7,649 英文词，约 2.0%）；748 个节点回退中文并显示提示卡。剩余约 81 万汉字。
  - 界面零散硬编码中文：当前 137 个 `.tsx` 中 82 个含中文字符（含注释、fallback、数据，所以是上界）。已知还有筛选、播放、时代目录、舒适/紧凑、部分计数串等零散字面量。
  - 专题馆 27 个子应用、详情长文区、移动端底部 Tab 尚未逐个做英文态 DOM 实测。
- 文档中“133 个节点有英文元数据 / 630 个没有”的说法已过时；现在元数据是 763/763。

### 三层翻译分别改哪里

| 层 | 文件 | 做法 |
|---|---|---|
| **界面文案** | `src/i18n/zh-CN.ts`（事实源）、`src/i18n/en-US.ts` | 在中文对应分组加键、英文加同名键；组件里写 `{t('group.key', '原中文')}`，**永远传中文 fallback**。零缺失键测试会静态检查所有 `t('...', ...)` 字面量键在英文词典中存在 |
| **节点标题 / 摘要** | `src/data/i18n/en-node-meta.ts` | 给节点 id 加 `{ titleEn, summaryEn }`；未译不出现，运行时回退；不要空/占位条目 |
| **节点长文正文** | `src/data/bodies/en/shards/<shard>.ts` + `src/data/en-shard-body-map.ts` | 新建/扩展英文分片，导出 `BODY_MAP: Record<string,string>`；在 `EN_SHARD_BODY_IMPORTS` 登记 `shardKey: () => import(...)`；未登记分片自动回退 |

### 必须遵守的翻译规范

来自[翻译进度第七节](https://github.com/lxy0714/human-history-atlas/blob/main/docs/TRANSLATION-STATUS.zh-CN.md)与 CONTRIBUTING：

- **专名：** 使用通行英文译名（Qin Shi Huang、Mesopotamia、Ashurbanipal 等），不自创罗马化。
- **年代：** BCE / CE，带千分位；让 `src/i18n/format-year.ts` / `year-display.ts` 处理，不手工格式化年份。注意 `约300万年前` 是 3 million years，不是 300 million。
- **保真：** 翻译不得增加、删除或软化史实断言。中文若有错，另提史实更正 issue，不在英文里悄悄改掉。
- **神话按神话表述：** 传说人物一律作为传说呈现，绝不断言为有记载的史实。
- **文体：** 百科式、博物馆标签口吻，与中文一致；**不用 emoji**。
- **绝不破坏中文匹配：** 所有筛选、搜索、关键词表必须同时索引中英（`bilingualHaystack()`），不能只用译名，否则英文态中文查询会落空。
- **绝不用汉字阈值硬切英文：** 用 `smartTrim()` 给拉丁文本更多预算并在词边界截断（曾有 `The Renaissance` 被截成 `The R…` 的 bug）。
- **不删回退提示卡：** “English version not yet available”是功能。
- **不用未经复核的整片机翻：** 已有机器生成内容，需要贡献者提供**复核过的**内容。若用机翻打底，请在 PR 中说明并确认逐句人工复核。未经审校的机翻分片比诚实的中文回退更糟，因为它看起来权威而实际不是。
- **批次：** 一个 PR 一个分片或一个时代最理想；动 200 个节点的 PR 会被要求拆分。
- **更新覆盖数字：** 任何改变覆盖率的 PR 都必须用重新生成的数字更新[翻译进度页](https://github.com/lxy0714/human-history-atlas/blob/main/docs/TRANSLATION-STATUS.zh-CN.md)，别让数字漂移。可运行 `npx tsx scripts/translation-progress.ts`（文档记录；会写 `tmp/translation-progress.json`）辅助统计；本 Wiki 未运行。

### 翻译路线图（文档口径）

1. **阶段一（已完成大部分）：** 接线已有 `nameEn`、年份/标签双语、`html lang`、节点标题摘要渲染点；剩余零散字面量待清扫。
2. **阶段二（当前主攻方向）：** 逐个处理仍含硬编码中文的组件，在 1280px 与 390px、中英双态浏览器验证，目标英文态除内容回退外无用户可见中文。
3. **阶段三（已完成）：** 763 个节点 `titleEn`/`summaryEn` 全覆盖并校验 id 集合一致。
4. **阶段四（长期工程）：** 748 个节点约 81 万字长文。建议一个 PR 一个分片、由懂该时期的人审校；**从 `medieval-china-a` 起步**（52 节点、70,559 汉字——它既是最大分片之一，也是唯一被体积门禁标 NEAR 的分片，翻译与拆分可一并做掉）；按读者流量排优先；质量优先于速度。
5. **阶段五：** overlay 模式可推广到第三语言；维护者没有第三语言计划，欢迎贡献。

### 加第三种语言（教程摘要）

[自行修改教程 §5.5](https://github.com/lxy0714/human-history-atlas/blob/main/docs/CUSTOMIZATION.zh-CN.md)记录：复制 `en-US.ts` 为例如 `ja-JP.ts` 并翻译；在 `src/i18n/index.tsx` 登记 locale（类型、动态 import、切换器条目）；给节点元数据 overlay 加对应语言字段或泛化为按 locale 索引；为该 locale 加正文分片映射。当前结构是“两语言”，但不是“只能两语言”。

---

## 新增文明、专题馆与功能的步骤

以下是结合文档与当前源码整理的操作地图；具体代码细节请以当前源码为准，本 Wiki 未实际改动验证。

### A. 新增一个文明

数据模型的三根轴之一是 `CivilizationKey`，至少要同步以下位置：

1. `src/data/history.ts`：在 `CivilizationKey` 联合类型加 key；在 `CIVILIZATIONS` 加 `{ name, nameEn, color }`；在 `CIVILIZATION_COLORS` 加色值；如有相应节点，设置它们的 `civilization`。
2. `src/data/history-constants.ts`：同步加 `CIVILIZATIONS`（带 `nameEn`、`color`）与 `CIVILIZATION_COLORS`。`constants-parity.test.ts` 会锁定它与生成索引键集合、`nameEn`、`name` 一致。
3. 如新增的是“时代/历史分期”级别的名字，还要同步 `ERAS` 的 `name/nameEn/descriptionEn`；若只是新文明，保持 7 时代不变。
4. 用 `npx tsx scripts/generate-body-shards.mts` 重新生成 `history-index.ts` 与分片映射：生成器按 `era + civilization` 分组，新文明会产生新的 shard key；注意全部正文要能在新分片找到，`history-slices.test.ts` 的分片完整性会检查。
5. 更新 `constants-parity.test.ts` 中“三根轴英文名总数 23”的期望（若新增文明则为 24），以及任何针对文明列表/泳道的测试或组件枚举；检查泳道、筛选、图例、地图颜色是否从常量读取而无需硬编码。
6. 新增节点的英文 `titleEn`/`summaryEn` 补进 `en-node-meta.ts`；新增/变更时代简介要补齐 `descriptionEn`。
7. 跑全套校验并在浏览器检查筛选、地图、泳道、图例、英文态。

### B. 新增一个专题馆展览（Special Hall 子应用）

当前模式（见 `SpecialHall.tsx`、`lazyModules.ts` 与 `specials/` 目录）：

1. **准备数据**：在 `src/data/` 新增或扩展专题数据文件（参考 `empires.ts`、`city-history.ts`、`daily-life.ts`、`glossary.ts`、`learning-paths.ts`、`quiz.ts` 等的带类型风格），必要时补数据测试。
2. **写组件**：在 `src/pages/HomePage/specials/` 新建组件（文件命名与 props 沿用现有专题，接收 `store`/`onBack` 等按需）；重型可视化用懒加载。
3. **注册懒加载**：在 `src/pages/HomePage/lazyModules.ts` 用 `lazyWithRetry` 导出一个 `LazyXxx`。
4. **登记卡片**：在 `SpecialHall.tsx` 的 `SPECIAL_TOPICS` 增加对象，字段含 `id`、`title`（中文）、`titleEn`、`description`、`descriptionEn`、`icon`（lucide 组件）、`color`，可选 `featured`。当前 27 个专题的卡片标题与简介是 100% 双语，新卡片必须补英文，否则违背当前覆盖承诺。
5. **接渲染分发**：在 `SpecialHall.tsx` 的 `<Suspense>` 区增加 `{activeTopic === 'your-id' && <LazyXxx ... />}` 分支。
6. **i18n 与文案**：组件内所有用户可见文案走 `t(key, '中文 fallback')`，中英词典都加键；不要加 emoji；不要破坏 back/返回逻辑。
7. **验证**：确保新专题 chunk 不进首屏（不静态 import 进 `HomePage` 的首屏路径），跑 `npm test`、`npm run build`、`npm run test:gate`；浏览器 1280/390、两套主题、两种语言实看。若新增重型库，先评估 gzip 预算与依赖许可，并更新第三方声明。

### C. 新增一个主视图或功能

- **状态**：在 `src/pages/HomePage/useHistoryStore.ts` 扩展 `ViewMode` 或相应状态/筛选/持久化键；遵循现有本地存储封装 `safeScopedStorage` / `safeLocalStorage`，不要在隐私模式下抛错。
- **视图组件**：放在 `src/pages/HomePage/`，在 `HomePage.tsx` 用 `lazyWithRetry` 加载，并用 `ViewErrorBoundary` 包裹；不要让新重模块进入 `FIRST_SCREEN_PREFIXES` 首屏静态名单；若确需进首屏，要重新评估并更新门禁阈值与文档，而不是偷偷绕过。
- **入口**：顶栏 `Header.tsx` 的视图切换、`BottomTabBar.tsx` 的移动端 Tab、快捷键/命令面板等处的视图枚举；文案加入 `view.*` 等词典分组的 zh/en。
- **数据**：通过 `history-loader.ts` 取数，不要在组件里静态 import 全量 `history.ts` 或大数组；用索引 `filteredNodes`、按需加载正文。
- **共享能力**：复用 `DetailPanel`、`relations.ts` 的 `getNodeAssociations`、`useI18n`、主题 CSS 变量、`ViewErrorBoundary`、`lazyWithRetry`、`t()` 回退机制。
- **测试与文档**：为新增逻辑补单测；更新 README/双语文档与必要的翻译进度数字；检查 `npm run lint`、`npm test`、`npm run build`、`npm run test:gate` 和在浏览器真实交互（特别是有无被地图层叠上下文/transform 祖先困住点击）。

### D. 新增一个主题

见[自行修改教程 §3.1](https://github.com/lxy0714/human-history-atlas/blob/main/docs/CUSTOMIZATION.zh-CN.md)与[部署指南](Deployment)：当前主题变量在 `src/tailwind-theme.css` 的 `html[data-theme="..."]` 块中；复制一块给新 key，在 `ThemeSwitcher.tsx` 的 `THEMES` / `THEME_EN` 登记，补齐中文名、英文名与描述；保持细线、焦点环、顶栏边框 WCAG 3:1（用 alpha 合成后计算）；非圆形圆角交给 PostCSS 归一到 2px，不要另起风格。

---

## 提交信息、PR 流程与评审预期

### 约定式提交

类型：`feat`、`fix`、`docs`、`i18n`、`test`、`refactor`、`perf`、`chore`。仓库示例：

```
feat(data): add 12 Oceanic nodes for the medieval era
fix(projector): restore isolation on map container
docs(deployment): document standalone single-chunk trade-off
i18n(en): translate ancient-others shard (5 nodes)
fix(data): correct founding date of Carthage, with source
```

史实更正请把来源写进 commit body。

### Issue 模板（`.github/ISSUE_TEMPLATE/`）

| 模板 | 用途 | 必填/要点 |
|---|---|---|
| `bug-report.yml` | 应用缺陷 | 做了什么/期望/实际；视口宽度（示例 1280 / 390）；主题下拉（五套）；语言；浏览器与操作系统；控制台输出；干净重载是否复现；视觉类附截图 |
| `factual-correction.yml` | 史实纠错 | 节点 id、当前文字原句、更正文字、来源、来源为何权威、学界是否存在分歧；标签 `factual-correction`、`content` |
| `translation.yml` | 认领/提交翻译 | 层（界面文案/节点元数据/长文正文/接线已有 nameEn）、范围（分片或节点 id）、规则确认复选框（无占位、保留回退提示、机翻已逐句复核、未增删史实） |
| 空白 issue | `blank_issues_enabled: true` | config 里同时链接了 README 文档 |

### PR 模板检查清单（当前 `.github/pull_request_template.md`）

- [ ] `npm run lint` 通过
- [ ] `npm test` 通过，数量 ≥ 154（模板仍写旧基线；当前静态为 171）
- [ ] `npm run build` 退出码 0
- [ ] `npm run test:gate` 17 个门禁通过
- [ ] 改了 `history.ts` 已重新生成索引并提交
- [ ] 未放宽任何门禁、未删测试
- [ ] 文档改动已同步中英两版
- [ ] 浏览器实看：1280px 与 390px、两套主题、两种语言
- [ ] 动了放映机：退出按钮真实点击可立即响应
- [ ] “类型”选择：史实更正（**必须附来源**）/ 翻译 / 代码 / 文档
- [ ] 来源栏：史实更正必填

贡献指南还要求：加节点则 id 唯一、`eraId` 合法、`civilization` 合法、至少一条关联、有正文；翻译无占位、回退提示完好、覆盖率数字重新生成；文档改一份就改两份（或说明对偶版待补），两版对等而不必逐字相同。中文 PR 模板与英文模板字段对等。

### 会被快速拒掉的 PR

- 放宽门禁或删测试
- 未复核的机翻冒充人工成果
- 无来源的史实改动
- 编造数据（虚构评分、虚构计数、占位译文）
- 重新引入 emoji
- 非圆形圆角不是 2px（绕过形状语言）
- 范围蔓延——一个翻译 PR 顺手重构加载器

### 评审预期与支持渠道

- 个人项目按余力维护，**没有 SLA**；PR 可能搁置一阵，那不是拒绝。
- 预期渠道只有仓库的 [Issues](https://github.com/lxy0714/human-history-atlas/issues) 与 [Pull Requests](https://github.com/lxy0714/human-history-atlas/pulls)；没有邮件列表、Discord 或支持邮箱。
- 当前快照 `.github/` 中没有 CI workflow；不要把“没有自动检查”当理由跳过本地命令。

---

## 测试覆盖与边界

| 维度 | 由什么保障 | 边界 / 仍需人工 |
|---|---|---|
| 数据计数、正文覆盖、分片一致性 | `history-slices.test.ts` 等 | 历史事实正确性；跨条目语义重复；年代跨期归属 |
| 关联完整性、统计口径 | `relations.test.ts`、`association-consistency.test.ts`、`relation-stats.test.ts` | 关系语义是否恰当、标签文字是否准确 |
| 双语键/年份/常量 | `i18n*.test.ts`、`year-display.test.ts`、`constants-parity.test.ts` | 专题子应用、详情长文、移动 Tab 的逐区 DOM；视觉溢出/截断；第三语言 |
| 专题算法 | `specials.test.ts` | 专题馆 30+ 组件的全部交互与数据正确性 |
| 工具与组件行为 | `theme-menu`、`markdown-render`、`map-clusters`、`chunk-recovery`、`size-gate`、`utils` 等单测 | 真实浏览器视觉回归、无障碍全站审计 |
| 构建产物 | `build-artifact`、`bundle-gate`、`bundle-gzip-gate`、`css-radius-guard` | 只在 `dist/output_resource/assets` 等预期产物布局下；不验证部署主机行为 |
| 部署与端到端 | 仓库文档记录的手工实测（build、smoke、浏览器检查） | 没有在 CI 自动执行；第三方瓦片/字体可用性、不同主机路由与缓存、CDN 行为需部署者自测 |

**重要：** “零 skipped”“171 单测 + 17 门禁通过”等是仓库文档记录；本 Wiki 没有重跑。做贡献前请以自己本地输出为准，并把新增验证写成可重复的测试/脚本，而不是只声称测过。

---

## 贡献的许可与行为准则

- **贡献许可：** 提交贡献即表示你同意代码贡献以 [MIT](https://github.com/lxy0714/human-history-atlas/blob/main/LICENSE) 许可，内容与翻译贡献以 [CC BY-SA 4.0](https://github.com/lxy0714/human-history-atlas/blob/main/LICENSE-CONTENT) 许可。你必须有权提交所提交的东西；不要粘贴受版权保护的书籍、付费墙文章或另一部百科的文字。事实不受版权保护，别人的文字受。
- **行为准则：** 对事直接，对人厚道。史学分歧是欢迎的、也是预期之中的——内容库覆盖大量有争议地带，讲道理的人本来就会读出不同结论。请用证据争论。任何形式的骚扰、人身攻击与歧视不被容忍；维护者可关闭或锁定越线讨论。
- **AI 辅助内容说明：** 你修订的内容属于一个 AI 辅助写作、只经部分人工复核的语料；请保留对争议的诚实（`disputed`、神话提示等），不要把不确定写成定论。

更多：**[Architecture](Architecture)**（门禁、不变量、生成器）、**[Data-and-Timeline](Data-and-Timeline)**（字段与文件）、**[Licensing-and-Limitations](Licensing-and-Limitations)**（许可/准确度/限制）、**[FAQ](FAQ)**。
