# 数据与时间线：一份带类型的历史语料

> **在这个项目里，schema 就是编辑契约。** 全部历史内容以带类型的 TypeScript 存在 `src/data/`，不是数据库。本页说明实体与关系、真实字段与文件格式、当前覆盖数字、新增/修订条目的步骤，以及数据来源与许可注意事项。

本页以 [DATA-FORMAT.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/DATA-FORMAT.zh-CN.md)、[ARCHITECTURE.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/ARCHITECTURE.zh-CN.md)、[TRANSLATION-STATUS.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/TRANSLATION-STATUS.zh-CN.md) 与当前源码/数据文件为准。凡标“本快照静态清点”的数字是编写 Wiki 时直接读取 `history-index.ts`、`relations.ts`、`bodies/shards/*.ts` 等文件得到的，**没有运行项目或测试**；标“文档口径”的则来自仓库文档。

**本页目录**

- [实体关系总览](#实体关系总览)
- [节点 IHistoryNode：字段与真实示例](#节点-ihistorynode字段与真实示例)
- [时代、文明、分类与节点类型](#时代文明分类与节点类型)
- [语料覆盖：数字与分布](#语料覆盖数字与分布)
- [关联是一等数据](#关联是一等数据)
- [正文分片与双语 overlay](#正文分片与双语-overlay)
- [数据文件在哪里、怎么组织](#数据文件在哪里怎么组织)
- [内容来源与整理方式](#内容来源与整理方式)
- [如何新增或修订条目](#如何新增或修订条目)
- [来源、许可与注意事项](#来源许可与注意事项)
- [数据体检笔记：文档与当前快照的差异](#数据体检笔记文档与当前快照的差异)

---

## 实体关系总览

把整个语料想成六类东西：

| 实体 / 关系 | 载体 | 说明 |
|---|---|---|
| **历史节点** | `src/data/history.ts` 的 `IHistoryNode`，以及汇总进 `ALL_HISTORY_NODES` 的 `phase*.ts` 数据文件 | 每个节点是一个“展品”：事件、人物、朝代、文物或神话；763 个 |
| **时代** | `ERAS`（源头在 `history.ts`，生成到 `history-index.ts`，首屏副本在 `history-constants.ts`） | 七个固定时期，决定时间轴色带、背景与时间归属 |
| **文明** | `CivilizationKey` 联合类型 + `CIVILIZATIONS` / `CIVILIZATION_COLORS` | 十个分类轴，决定徽章、地图颜色、泳道 |
| **分类标签** | `CategoryKey` + `CATEGORIES` | 六个多对多标签轴（政治、军事、科技、文化、神话、文物） |
| **显式关联** | 每个节点上的 `relatedNodeIds: string[]` | 轻量“相关节点”引用，必须非空 |
| **带类型关系** | `src/data/relations.ts` 的 `RELATIONS: IHistoryRelation[]` | 六种关系类型，带 `label` 与可选 `description`；正式关系图 |

**两张网合成一张图：** 图由带类型的 `RELATIONS` 与节点上的显式 `relatedNodeIds`（含反向引用与旧 id 映射）合并、去重、无向化后得到。两者重叠的部分只计一次，当前快照合计 **2,396 组唯一关联对**。消费入口是 `relations.ts` 的 `getNodeAssociations` / `RELATION_STATS`，所有视图走同一条路径。

此外还有**专题馆数据集**（帝国、城市、日常生活、术语表、学习路径、帝国对比、测验、成就等），它们独立于 `IHistoryNode`，但有同样的原则：带类型、入库、有测试、重的懒加载。详见[专题馆章节](Four-Ways-to-Explore#4-专题馆-special-hall跨时代读)。

---

## 节点 IHistoryNode：字段与真实示例

### 类型定义（摘自 `src/data/history.ts`）

```ts
export interface IEra {
  id: string;
  name: string;
  nameEn: string;
  startYear: number; // 负数=公元前
  endYear: number;
  description: string;
  descriptionEn?: string;
  bgFrom: string; // 背景渐变色起点 (hex)
  bgTo: string; // 背景渐变色终点
  accent: string; // 时代强调色
}

export type HistoryNodeType = 'event' | 'person' | 'myth' | 'dynasty' | 'artifact';

export interface IHistoryNode {
  id: string;
  title: string;
  year: number; // 负数=公元前，用于排序
  yearDisplay: string; // 展示用文字
  civilization: CivilizationKey;
  categories: CategoryKey[];
  eraId: string;
  type?: HistoryNodeType; // 节点类型：事件/人物/神话，默认 event
  location?: { lat: number; lng: number }; // 地图坐标
  summary: string; // 一句话摘要
  description: string; // 详细介绍 300-800字
  imageEra: string; // 对应的时代图片 key
  relatedNodeIds: string[]; // 关联节点
  important?: boolean; // 是否重要节点（更大的圆点）
  disputed?: string; // 学术争议说明（如有）
  keyPoints?: string[]; // 核心记忆点 3-5 条
}
```

### 字段规则

| 字段 | 必填 | 规则 / 说明 |
|---|---|---|
| `id` | 是 | 763 个节点中唯一；kebab-case、纯 ASCII；重复 id 会让完整性测试失败 |
| `title` | 是 | 展示名；不要求唯一（不同事件合法同名是允许的） |
| `year` | 是 | **有符号整数**，负数=公元前；**这是排序键**，绝不能是字符串 |
| `yearDisplay` | 是 | 人类可读展示串；英文态不手改数据，而由 `src/i18n/year-display.ts` 确定性转换（BCE/CE、千分位等） |
| `civilization` | 是 | 十个 `CivilizationKey` 之一 |
| `categories` | 是 | 六个 `CategoryKey` 组成的数组，可为多个 |
| `eraId` | 是 | 七个合法时代 id 之一；文档要求与 `year` 一致（见下方体检笔记） |
| `type` | 否 | 五个之一，默认 `event`；驱动形状/图标，与 `categories` 独立 |
| `location` | 否 | **只有 `{ lat, lng }`**，没有 `name` 字段；有坐标才会出现在地图上（当前 763 个节点都有） |
| `summary` | 是 | 一句话摘要，显示在卡片与搜索结果 |
| `description` | 是 | 完整节点里的详细介绍；与“长文正文”是两回事（见下） |
| `imageEra` | 是 | 时代图片 key |
| `relatedNodeIds` | 是 | **必须非空**；每个目标 id 必须存在；不许自引用。孤立/悬空/自环会让完整性测试失败（图消费层会规范化） |
| `important` | 否 | 布尔；**缺失即为 false**，数据中通常省略该键而非写 `false`；驱动放映机事件流与时间轴层级 |
| `disputed` | 否 | 学术争议说明的自由文本；有争议时优先加它，而不是把一个笃定主张换成另一个笃定主张 |
| `keyPoints` | 否 | 核心记忆点 3–5 条。当前 `DetailPanel` 实际读取独立的 `src/data/key-points.ts`（`NODE_KEY_POINTS`，注释说覆盖约 100 个重点/学习路径节点）；索引里也有少量节点带 `keyPoints` 字段 |

### 一个真实节点（摘自生成的 `src/data/history-index.ts`，`ALL_HISTORY_NODES_INDEX` 第一项）

```json
{
  "id": "australopithecus",
  "title": "南方古猿出现",
  "year": -3000000,
  "yearDisplay": "约300万年前",
  "civilization": "africa",
  "categories": ["science"],
  "type": "event",
  "eraId": "prehistoric",
  "location": { "lat": 9, "lng": 35 },
  "summary": "人类演化的开端，最早的人科动物出现在非洲东部。",
  "description": "",
  "imageEra": "prehistoric",
  "relatedNodeIds": ["homo-habilis", "homo-erectus"],
  "important": true,
  "hasBody": true,
  "shardKey": "prehistoric-others"
}
```

> **注意：** 生成索引里的 `description` 被刻意置为空字符串以减小首屏体积；完整描述与元数据在 `history.ts` / 各 `phase*.ts` 板块中。生成索引额外带 `hasBody` 与 `shardKey` 两个字段（`IHistoryNodeIndex extends IHistoryNode`）。上例的正文在 `src/data/bodies/shards/prehistoric-others.ts` 的 `BODY_MAP["australopithecus"]`。

---

## 时代、文明、分类与节点类型

### 七个时代

取自 `ERAS`。每条含 `id`、`name`、`nameEn`、`startYear`、`endYear`、`description`、`descriptionEn?`、`bgFrom`、`bgTo`、`accent`。

| id | name | nameEn | startYear | endYear | 节点数 | 代表色（accent） |
|---|---|---|---:|---:|---:|---|
| `prehistoric` | 史前时代 | Prehistoric | -3000000 | -4000 | 10 | `#8b7355` |
| `ancient` | 古代文明 | Ancient Civilizations | -4000 | -500 | 80 | `#d4a843` |
| `classical` | 古典时代 | Classical Era | -500 | 500 | 173 | `#5a8fa8` |
| `medieval` | 中世纪 | Medieval | 500 | 1500 | 246 | `#6b5b7a` |
| `earlyModern` | 大航海与近代 | Early Modern | 1500 | 1800 | 108 | `#4a7ab8` |
| `industrial` | 工业时代 | Industrial Era | 1800 | 1945 | 70 | `#888888` |
| `modern` | 现代 | Modern | 1945 | 至今 | 76 | `#3b82f6` |
| **合计** | | | | | **763** | |

- `ancient` 结束于**公元前 500 年**，不是前 800；该边界与 `classical` 共用。
- 每个时代的 `descriptionEn` 也已存在（7/7），并加在生成器源头 `history.ts`，重新生成不会丢。
- 背景渐变由 `bgFrom` → `bgTo` 与 `accent` 驱动；例如 `prehistoric` 是 `#2a1f15` → `#1a1410`，强调色 `#8b7355`。

### 十个文明

```ts
type CivilizationKey =
  | 'china' | 'europe' | 'middleEast' | 'southAsia' | 'eastAsia'
  | 'america' | 'africa' | 'centralAsia' | 'oceania' | 'global';
```

| Key | 中文名 | 英文名 | 节点数 | 颜色 |
|---|---|---|---:|---|
| `china` | 中国 | China | 270 | `#c0392b` |
| `europe` | 欧洲 | Europe | 226 | `#2c3e80` |
| `america` | 美洲 | Americas | 50 | `#27ae60` |
| `middleEast` | 中东 | Middle East | 47 | `#d4a843` |
| `africa` | 非洲 | Africa | 46 | `#a0522d` |
| `eastAsia` | 东亚其他 | East Asia (other) | 39 | `#16a085` |
| `global` | 全球 | Global | 25 | `#9b59b6` |
| `centralAsia` | 中亚 | Central Asia | 23 | `#c0793a` |
| `southAsia` | 南亚 | South Asia | 22 | `#e67e22` |
| `oceania` | 大洋洲 | Oceania | 15 | `#2980b9` |
| **合计** | | | **763** | |

- 文明颜色以 `history-constants.ts` 与生成索引的 `CIVILIZATION_COLORS` 为准；文档旧表里 `global` / `centralAsia` / `oceania` 的颜色写成破折号，当前源码已有具体色值。
- `global` 用于真正跨文明的事件（大流行、世界大战、气候事件等），不是“拿不准属于哪边”的垃圾桶。
- 十文明划分是刻意的编辑决策：非洲、中亚、美洲、大洋洲是在开发过程中专门扩充的。来源页直言第一版恰好有欧洲权重过高的问题，后来才打补丁。

### 六个分类

```ts
type CategoryKey = 'politics' | 'military' | 'science' | 'culture' | 'myth' | 'artifact';
```

| Key | 中文 | 英文 | 当前节点数（可多选，静态清点） |
|---|---|---|---:|
| `politics` | 政治 | Politics | 481 |
| `military` | 军事 | Military | 243 |
| `science` | 科技 | Science & Tech | 111 |
| `culture` | 文化 | Culture | 401 |
| `myth` | 神话 | Mythology | 37 |
| `artifact` | 文物 | Artifact | 57 |

`CATEGORIES` 每项含 `name`、`nameEn`、`icon`（当前 `icon` 均为空字符串，界面实际用 lucide 图标 / 形状语言补充）。分类是多对多标签轴，与 `type` 相互独立。

### 五个节点类型

```ts
type HistoryNodeType = 'event' | 'person' | 'myth' | 'dynasty' | 'artifact';
```

可选，默认 `event`；驱动节点图标/形状与部分筛选。**与 `categories` 不同**：一个节点可以是 `type: 'person'` 而 `categories: ['politics', 'military']`。当前索引静态清点分布：`event` 377、`person` 169、`dynasty` 128、`artifact` 54、`myth` 35。

---

## 语料覆盖：数字与分布

### 总量

| 指标 | 当前值 | 核对方式 / 备注 |
|---|---:|---|
| 节点总数 | **763** | `history-slices.test.ts` 明确断言 `ALL_HISTORY_NODES_INDEX.length === 763`；本快照 JSON 解析得 763 |
| `hasBody` 为 true | **763** | 全部有正文；任何缺失/空正文会让测试失败 |
| `important` 为 true | **576** | README、PRODUCT、SOURCES 一致；本快照清点一致 |
| 带 `location` | 763（本快照） | 全部为 `{lat,lng}` 字典；按坐标去重 486 个点 |
| 带 `disputed` | 30（本快照） | 可选字段；用于标注学界争议 |
| 中文长文汉字数 | **810,738** | 对 `src/data/bodies/shards/*.ts` 中 `[\u4e00-\u9fff]` 静态计数，与翻译进度页数字完全一致 |
| 中文正文分片 | **22** | `shards/*.ts` 22 个文件；`SHARD_BODY_IMPORTS` 22 个条目；`medieval` 拆成 7 片，其中中国部分再拆成 3 片 |
| `bodies/<era>.ts` 聚合文件 | 7 个 | 生成的分片聚合，内容与 shards 重复（本快照汉字数 810,602），**不要和 shards 相加** |
| 英文长文节点 | **15**（7,649 词） | `prehistoric-others` 10 节点 / 4,257 词；`ancient-others` 5 节点 / 3,392 词 |
| 英文元数据 | **763 / 763** | `EN_NODE_META` 的 id 与索引 id 集合一致 |

> **关于“261 万字”的历史错误：** 旧版翻译进度页与 README/CHANGELOG 的若干处写“2,611,914 字 / 261 万字”，原因是把 `bodies/<era>.ts` 聚合文件与 `bodies/shards/*.ts` 分片重复相加；两者内容相同。较新的翻译进度页已在“关于语料体量的一处更正”中承认并改为 **约 810,738 字**。本 Wiki 一律使用约 81 万这一更正后的数字；文档中其他仍写 261 万的地方属于未同步。

### 按时代分布

| 时代 | 史前 | 古代文明 | 古典时代 | 中世纪 | 大航海与近代 | 工业时代 | 现代 |
|---|---:|---:|---:|---:|---:|---:|---:|
| 节点数 | 10 | 80 | 173 | 246 | 108 | 70 | 76 |

时间轴、列表、放映机与测试均使用这一分组；`history-slices.test.ts` 锁定各时代计数。

### 按文明分布

| 文明 | 中国 | 欧洲 | 美洲 | 中东 | 非洲 | 东亚其他 | 全球 | 中亚 | 南亚 | 大洋洲 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 节点数 | 270 | 226 | 50 | 47 | 46 | 39 | 25 | 23 | 22 | 15 |

这个分布明确不以欧洲为唯一权重，但也承认深度不均：中国 270 vs 大洋洲 15，来源页提醒“深度反映资料可得性，不是历史重要性”。

### 按分片分布（当前 22 个中文分片，静态清点）

| 分片 | 节点 | 分片 | 节点 | 分片 | 节点 |
|---|---:|---|---:|---|---:|
| `prehistoric-others` | 10 | `ancient-china` | 40 | `ancient-others` | 40 |
| `classical-china-a` | 45 | `classical-china-b` | 45 | `classical-europe` | 44 |
| `classical-others` | 39 | `medieval-china-a` | 52 | `medieval-china-b-x` | 26 |
| `medieval-china-b-y` | 27 | `medieval-eastAsia` | 23 | `medieval-europe` | 48 |
| `medieval-middleEast` | 20 | `medieval-others` | 50 | `earlyModern-europe` | 60 |
| `earlyModern-others` | 48 | `industrial-europe` | 41 | `industrial-others` | 29 |
| `modern-europe` | 26 | `modern-china` | 15 | `modern-america` | 13 |
| `modern-others` | 22 | | | | |

分片规则（来自 `scripts/generate-body-shards.mts`）：按 `era + civilization` 分组；小文明（raw 阈值约 60 KB 以下）并入 `others`；大组按 raw 阈值约 250 KB 递归按年份二分，生成稳定后缀 `-a` / `-b` / `-x` / `-y` 等。**具体分片归属由生成器决定，不要手工在 `history-index.ts` 改 `shardKey`。** 文档常提的“29 个分片”是旧口径；当前文件与翻译进度页更正表都是 **22**。

---

## 关联是一等数据

### 两种来源，一张无向图

1. **带类型关系 `RELATIONS`**（`src/data/relations.ts`）：每条 `{ from, to, type, label, description? }`。类型有六种：

| type | 中文标签 | 当前有向条目数（静态清点） |
|---|---|---:|
| `person` | 人物关系 | 380 |
| `causal` | 因果脉络 | 232 |
| `temporal` | 时间关系 | 150 |
| `geographic` | 地理关联 | 398 |
| `culture` | 文化传承 | 136 |
| `parallel` | 同期对照 | 78 |
| **合计** | | **1,374 条有向记录** |

   数据是**双向对称**存储的（A→B 必有 B→A，`relations.test.ts` 与 `association-consistency.test.ts` 均验证）；文档旧口径提到的“1374”是有向条数，不是页面展示的“唯一关联对”总数。

2. **显式相关 `relatedNodeIds`**：每个节点自己的轻量相关列表。

### 数字怎么对上（当前快照独立重算）

| 项 | 值 | 说明 |
|---|---:|---|
| 带类型有向条目 `RELATIONS.length` | 1,374 | `RELATION_STATS.typedDirected` |
| 带类型无向唯一对 `typedPairs` | 664 | 规范化后去重 |
| 显式相关无向唯一对 `relatedPairs` | 2,048 | 合并节点的 `relatedNodeIds`，应用 `ID_LEGACY_MAP` 旧 id 映射，过滤自引用与无效目标，去重 |
| 两者重叠 `overlap` | 316 | typed 与 related 都覆盖的节点对 |
| **总计 `totalPairs`** | **2,396** | 容斥原理：664 + 2,048 − 316 = 2,396 |

`relations.ts` 在运行时用真实数据计算 `RELATION_STATS`（`computeRelationStats()`），并有测试禁止页面硬编码 `1374/2396/687` 等数字，要求展示用关系总数来自 `RELATION_STATS`。`getNodeAssociations(nodeId)` 将 typed、related、反向引用与旧 id 合并去重，供详情面板与各专题使用；`findShortestPath` 等函数支持“历史六度空间”。

`ID_LEGACY_MAP` 约有 40 条旧 id → 当前 id 的映射（如 `ancient-minoan-civilization` → `minos-civilization`），用于兼容搜索、旧收藏与历史引用。新增/合并节点时不要留下未登记的旧 id。

### 完整性规则与真实边界

- **文档与测试口径：** 零孤立节点、零悬空引用、零自环、零重复 id；`association-consistency.test.ts` 对**关联系统输出** `getNodeAssociations` 检查这些性质，`relations.test.ts` 检查 `RELATIONS` 自身零自环、双向对称、无悬空端点。当前快照：763 个 id 唯一、无孤立节点、所有 related 目标存在、所有 typed 端点在索引中存在。
- **本快照静态清点的细节：** 原始 `relatedNodeIds` 数组里仍有 **12 条自引用条目**（例如某人物节点在自己的关联列表里再次写了自己的 id）。统计与消费代码显式跳过 `otherId === node.id`（以及经旧 id 映射后等于自身的条目），所以对外图口径是零自环，测试也通过规范化后的关联结果验证。它不妨碍功能，但说明“数据字面上零自环”并不严格成立；整理条目时顺手清掉更干净。

---

## 正文分片与双语 overlay

### 中文正文

路径：`src/data/bodies/shards/*.ts`（22 个文件，权威源）。每个分片导出：

```ts
// AUTO-GENERATED FILE — 不要手动编辑（文件头）
// shard: prehistoric-others（era + civilization 二级分片）
export const BODY_MAP: Record<string, string> = {
  "australopithecus": "南方古猿（Australopithecus）是已灭绝的人科动物……",
  "homo-habilis": "能人（Homo habilis）……",
  // 共 10 个节点
};
```

- 值是一段很长的字符串，内部带轻量 Markdown 标记（标题、加粗、列表等），由 `src/lib/markdown-render.tsx` 渲染。
- 当前 `bodies/shards/` 文件头写着 `AUTO-GENERATED FILE — 不要手动编辑`；但[自行修改教程](https://github.com/lxy0714/human-history-atlas/blob/main/docs/CUSTOMIZATION.zh-CN.md)指导贡献者直接改分片里的文字、再重新生成。**实际工作流是：改对应分片中的文本，然后运行生成器确认索引/映射与分片归属仍一致；不要手工改 `history-index.ts`、`shard-body-map.ts`、`era-shard-map.ts`。** 生成器会先清空并重建 `bodies/shards/*.ts`——这意味着如果你只改分片而不改源头，重跑生成器会覆盖你的修改！文档说明正文源与分片同步由测试抽样验证；改正文前务必阅读教程与生成器行为，保守做法是先确认该节点在 `history.ts`/各数据源中的 `description` 与正文的关系，或按教程指引并在提交前检查 diff。
- 生成索引里的 `hasBody` 由节点完整描述是否非空计算，`shardKey` 由生成器分配；`history-slices.test.ts` 验证 763 个节点都有非空 `shardKey`、指向存在分片、每个节点的正文都能在对应 BODY_MAP 找到，且没有多余/错误归属的正文条目。
- 文档记录单分片软上限 110,000 字节 gzip；`medieval-china-a` 实测 **109,334**，余量 666 字节。要加内容请拆分片，不要抬阈值。

> **给贡献者的额外核对：** 本快照里 `shards/*.ts` 顶部写“AUTO-GENERATED — 不要手动编辑”，而 CUSTOMIZATION 教程说“直接改那里的文字”。两者存在张力。建议任何正文修订都同时执行文档要求的生成与 `git diff` 检查，确保改动不会被下一次生成器运行冲掉；本文只陈述源码事实，不替维护者做流程裁决。

### 英文正文

- 目录：`src/data/bodies/en/shards/`，当前 2 个文件：`prehistoric-others.ts`（10 节点）、`ancient-others.ts`（5 节点）。
- 登记表：`src/data/en-shard-body-map.ts` 的 `EN_SHARD_BODY_IMPORTS`，只登记已译分片；`TRANSLATED_EN_SHARDS` 是键列表。
- 未登记分片 → `loadNodeBodyBilingual` 返回中文并标记 `isFallback: true`；界面显示提示卡。
- 英文正文当前 7,649 词，全部由机器生成，复核状态与中文相同（只经过部分人工复核）。

### 英文元数据 overlay

`src/data/i18n/en-node-meta.ts`：当前 763 个节点全部有条目，结构为：

```ts
export interface EnNodeMeta {
  titleEn: string;
  summaryEn: string;
}
export const EN_NODE_META: Record<string, EnNodeMeta> = {
  'australopithecus': { titleEn: 'Australopithecus Emerges', summaryEn: '...' },
  // ... 763 个 id
};
```

- overlay **只装已译部分**，不复制完整节点；缺失 id 运行时回退中文；**不要加空条目或占位翻译**。
- 该文件动态 import；纯中文会话不为它付首屏字节。
- 与 `ALL_HISTORY_NODES_INDEX` 一一对应：当前 763 个 id，缺失 0、多余 0、含中文残留 0（文档记录，测试锁定）。
- 历史文档里的 “133 个节点”已被 763 覆盖取代。

---

## 数据文件在哪里、怎么组织

### 核心数据文件

| 路径 | 角色 | 是否手改 |
|---|---|---|
| `src/data/history.ts` | 类型定义（`IEra`、`IHistoryNode`、`CivilizationKey`、`CategoryKey`、`HistoryNodeType`）；`HISTORY_NODES`；汇总 `ALL_HISTORY_NODES`（从各 `phase*.ts` spread 后按 `year` 排序）；`ERAS` 等 | 可手改源头；注意 `CATEGORIES` 同步问题见下 |
| `src/data/phase*.ts` | 分批新增的节点板块（`phase6-*`、`phase11-*`、`phase12-*`、`phase16-myth.ts`、`phase-deepen-*.ts` 等几十个文件），被 `history.ts` 导入并汇总 | 手改来源之一 |
| `src/data/history-constants.ts` | 首屏轻量常量：`ERAS`、`CIVILIZATIONS`、`CATEGORIES`、`CIVILIZATION_COLORS`、`HISTORY_META`；**严禁引入大数组** | 手改，须与生成索引保持一致（`constants-parity.test.ts`） |
| `src/data/history-index.ts` | **自动生成**首屏索引；导出 `ERAS`、`HISTORY_NODES_INDEX`、`ALL_HISTORY_NODES_INDEX`、`CIVILIZATIONS`、`CATEGORIES`、`CIVILIZATION_COLORS`、`ERA_IDS` | **禁止手改** |
| `src/data/bodies/shards/*.ts` | 22 个长文分片；`Record<string,string>` | 由生成器管理；修订正文见上节说明 |
| `src/data/bodies/<era>.ts` | 7 个按时代聚合正文文件（生成；与 shards 内容重复） | 不要拿来计字数；非首屏加载路径 |
| `src/data/shard-body-map.ts` | 生成的 `shardKey → import()` 映射 | 禁止手改 |
| `src/data/era-shard-map.ts` / `era-body-map.ts` | 生成的 era→shards / era→聚合正文映射（兼容旧接口） | 禁止手改 |
| `src/data/relations.ts` | 六类 typed `RELATIONS`、`RELATION_TYPES`、旧 id 映射、`getNodeRelations`、`getRelatedNodeIds`、`getNodeAssociations`、`findShortestPath`、`RELATION_STATS` 等 | 手改（或由整理脚本产出后合并） |
| `src/data/key-points.ts` | `NODE_KEY_POINTS` 核心记忆点映射（约 113 条，静态清点） | 手改 |
| `src/data/i18n/en-node-meta.ts` | 英文标题+摘要 overlay（763 条） | 手改，已全量；修订译文时改这里 |
| `src/data/bodies/en/shards/*.ts` + `en-shard-body-map.ts` | 英文正文分片与登记表（2 个分片、15 节点） | 手改/新建并登记 |
| `src/data/history-loader.ts` | 索引与正文加载、双语回退、超时/重试、全文加载等（逻辑，不是纯数据） | 代码 |
| 专题数据：`empires.ts`、`city-history.ts`、`daily-life.ts`、`glossary.ts`、`learning-paths.ts`、`empire-comparison.ts`、`quiz.ts`、`quiz-short-answer.ts`、`achievements.ts`、`specials.ts`、`month-day-events.ts`、`historicalnodes.ts`、`wikimedia-images.ts`、`routes.ts`、`specials/` 等 | 专题馆各自的数据集/辅助数据 | 手改并跑对应测试 |

### 计数陷阱与生成器依赖

- **计数陷阱：** `history-index.ts` 同时含 `HISTORY_NODES_INDEX`（精选子集）与 `ALL_HISTORY_NODES_INDEX`（全部 763）。整文件数 `"id":` 会得到 1,005 而不是 763（精选子集重复计入，再加 7 个时代 id）。统计前先切到 `ALL_HISTORY_NODES_INDEX` 段。本 Wiki 的清点即如此做。
- **生成命令（文档记录）：**

```bash
npx tsx scripts/generate-body-shards.mts
```

它会重新生成 `history-index.ts`、`bodies/shards/*.ts`、`shard-body-map.ts`、`era-shard-map.ts`。生成结果要**和源码改动一起提交**。`tsx` 不在 `package.json` 的 scripts 中，但 package-lock 里可见 `tsx` 依赖记录；文档直接用 `npx tsx`。
- **潜在同步风险（静态阅读发现，未运行验证）：** 生成器从 `history.ts` 导入 `ERAS`、`CIVILIZATIONS`、`CATEGORIES` 并 `JSON.stringify` 写出；但当前 `history.ts` 顶部旧的 `CATEGORIES` 定义**没有 `nameEn`**，而当前生成的 `history-index.ts` 的 `CATEGORIES` 有 `nameEn` 且 `constants-parity.test.ts` 锁死两份一致。若此刻直接重跑生成器，按代码字面可能把生成索引的 `CATEGORIES.nameEn` 丢掉，从而使 parity 测试/英文分类名回退。贡献者在重新生成后务必检查 diff；维护者可能需要先补齐生成源头与模板类型。

---

## 内容来源与整理方式

### AI 辅助写作，如实版本

据[来源与灵感](https://github.com/lxy0714/human-history-atlas/blob/main/docs/SOURCES-AND-INSPIRATION.zh-CN.md)与 `LICENSE-CONTENT`：

- 约 81 万汉字正文由大语言模型生成，依据既有主流史学共识，再由作者组织进带类型的 schema；选材、侧重、框架、措辞与“哪些节点值得写长文”是机器生成决策，只经过部分人工复核。英文译文同样是机器生成、复核状态相同。
- **不是**任何单一参考书的转录、节选、翻译或改写；**不是**对维基百科或其他百科的抓取；**不是**同行评议学术成果；**不是**一手史料。没有哪本书被数字化进仓库，也没有在撰写某个节点时查阅具体著作的参考书目。
- 内容与本科通史综述、标准七期分期、主流考古学/测年结论、中国通行朝代纪年等框架**一致**，但这只是描述一致性，不是开参考书目。
- 已承认的系统性偏差：年代不确定性被抹平成单一年份（公元前 1000 年以前一律当近似值）；欧洲中心分期被全球套用（时代色带是导航便利，不是世界分期主张）；共识滞后；争议处语气可能笃定；深度不均。
- 已知有争议的年代/归属，优先用 `disputed` 字段保留两种立场，而不是换一个笃定结论。

### 人为编辑决策（站得住脚的部分）

- **十个文明，不是五个**：刻意补上非洲、中亚、美洲、大洋洲。
- **每个节点都有正文**：763 个全有长文，测试强制，无占位词条。
- **没有孤立节点**：开发期找出并补上 76 个孤立节点；测试禁止回归。
- **2,396 组唯一关联对**：去重、双向、无悬空；测试强制（规范化口径）。
- **576 个 `important`**：关于“什么配进一部 300 万年概览”的编辑判断，可争论。
- **没有 emoji / 游戏化彩带**：语调是博物馆，不是手游；虽然测验、成就系统带有轻量游戏化。

---

## 如何新增或修订条目

以下主要来自 [DATA-FORMAT 第十节](https://github.com/lxy0714/human-history-atlas/blob/main/docs/DATA-FORMAT.zh-CN.md) 与[自行修改教程](https://github.com/lxy0714/human-history-atlas/blob/main/docs/CUSTOMIZATION.zh-CN.md)。

### 修订已有节点

1. **改元数据（标题、年份、摘要、分类、关联等）**：到 `src/data/history.ts`（或该节点实际所在的 `phase*.ts` 板块）按 `id` 找到对象修改。`history-index.ts` 会自动生成，别手改。
2. **改中文长文正文**：正文按节点 id 存在 `src/data/bodies/shards/` 的分片里；可用 `grep -rl "'your-node-id'" src/data/bodies/shards/` 定位（注：分片键使用双引号包裹 id，搜索时注意引号形式）。修改后按文档执行生成与校验，并仔细看 diff（见上文生成器风险说明）。
3. **改英文标题/摘要**：改 `src/data/i18n/en-node-meta.ts` 对应 id 的 `titleEn` / `summaryEn`；不要加空的占位条目。
4. **补英文正文**：在 `src/data/bodies/en/shards/` 新建/扩展分片导出 `BODY_MAP`，并在 `src/data/en-shard-body-map.ts` 登记。
5. **改关联**：如果是轻量相关，改节点 `relatedNodeIds`；如果是有类型关系，改 `RELATIONS`（保持双向对称，或使用能生成对称记录的整理流程）。避免自引用、悬空目标，并跑关联测试。
6. **有争议**：加/更新 `disputed` 字段，保留学界分歧而不是单选边站。
7. **验证**：文档要求至少 `npm test && npm run build && npm run test:gate`，加上 `npm run lint`；改了覆盖率还要用重新生成的数字更新翻译进度页。

### 新增一个全新节点——完整清单

1. 唯一的 kebab-case、纯 ASCII `id`。
2. `year` 为有符号整数；`yearDisplay` 遵循全站口径（去小数点、去 `k` 缩写、千分位；中文 “前221年”/英文自动 BCE/CE）；不要手工给英文再造一个年份串。
3. `eraId` 取七个合法 id 之一；`civilization` 与 `categories` 取自枚举，`categories` 至少/可为多个合法 key。
4. `summary`（一句话）与 `description`（文档约定 300–800 字）。
5. **至少一条合法的 `relatedNodeIds`**——不能是孤立节点；目标 id 必须存在，别写自己。
6. 要上地图就加 `location: { lat, lng }`；想进放映机事件流/高档时间轴就加 `important: true`。
7. 有争议就写 `disputed`；需要记忆点可加 `keyPoints` 或补到 `NODE_KEY_POINTS`。
8. 把长文正文放进正确分片（注意 `medieval-china-a` 已贴近单分片上限，往那里加内容需先拆分/迁移到新分片），并确保生成器/映射同步。
9. 重新生成：`npx tsx scripts/generate-body-shards.mts`——把结果与源改动一起提交，检查 `history-index.ts` 等生成文件是否合理。
10. 补齐英文元数据/英文正文（若暂不译，运行时会诚实回退并显示提示，不要造假条目）。
11. 验证：`npm run lint`、`npm test`、`npm run build`、`npm run test:gate`；再在浏览器实看 1280px 与 390px、两套主题、两种语言的关键界面。

### 新增/合并时的旧 id 处理

- 合并同名/重复节点后，如果旧 id 仍被历史关系、搜索或旧收藏引用，需要在 `relations.ts` 的 `ID_LEGACY_MAP` 登记映射，并清理或更新 `relatedNodeIds`。开发期曾合并 39 组同名节点；现有测试检查关联系统的一致性，但不会替你自动发现所有语义重复。

---

## 来源、许可与注意事项

- **数据来源：** 全部是项目自己组织/生成的文字，不是外部数据库或受版权参考书的转录；没有第三方文字被复制进内容库。历史事实本身不受版权保护。
- **许可：** `src/data/` 下的历史文字内容（正文、标题、摘要、术语、随笔、译文）以 **CC BY-SA 4.0** 发布；数据结构、字段名、标识符、坐标、日期等功能/事实元素以及代码以 **MIT** 发布。详见 [LICENSE-CONTENT](https://github.com/lxy0714/human-history-atlas/blob/main/LICENSE-CONTENT) 与 [Licensing-and-Limitations](Licensing-and-Limitations)。
- **引用与准确度：** 不要把本语料当论文、作业、新闻、法律或课堂考评的权威来源；详见来源页与 FAQ。
- **纠错：** 用仓库的 [史实纠错 issue 模板](https://github.com/lxy0714/human-history-atlas/blob/main/.github/ISSUE_TEMPLATE/factual-correction.yml)或直接开 PR，必须附：节点 id、当前文字原句、更正文字、来源（学术著作/一手文献/考古报告/机构出版物）、该来源为何权威；另一部百科、另一个 AI、无出处博客不算来源。提交贡献即同意内容以 CC BY-SA 4.0、代码以 MIT 发布；不要粘贴受版权保护的文本。
- **第三方配图与底图：** `wikimedia-images.ts` 的图片是运行时外链，各自有版权/署名要求；地图瓦片属于 Esri/CARTO/OSM 等。新增内容时不要塞入未授权图片或大段版权文字。

---

## 数据体检笔记：文档与当前快照的差异

以下是编写 Wiki 时直接对照当前文件发现的、需要读者心里有数的口径问题（详细清单也在 [Licensing-and-Limitations](Licensing-and-Limitations) 与 [FAQ](FAQ)）：

| 主题 | 文档常见写法 | 当前代码 / 数据 | 采用口径 |
|---|---|---|---|
| 语料体量 | “261 万字 / 2,611,914 字”（README/PRODUCT/ABOUT/SOURCES/CHANGELOG 多处） | shards 汉字 **810,738**；era 聚合 810,602（重复）；TRANSLATION-STATUS 已更正 | 约 **81 万汉字 / 810,738** |
| 中文分片数 | “29 个时代分片”（README、ARCHITECTURE、PRODUCT、ABOUT、CHANGELOG） | 实际 22 个 shard 文件、22 条映射；TRANSLATION-STATUS 更正表写 22 | **22** |
| 英文元数据 | “133 个节点”有英文元数据 / “630 个缺英文元数据”（PRODUCT、ABOUT、ARCHITECTURE、DATA-FORMAT、CONTRIBUTING） | `en-node-meta.ts` 763 个条目，id 与索引一一对应 | **763 / 763** |
| 英文正文 | 15 / 763（7,649 词） | 两英文分片共 15 个 key、词数吻合 | **15 / 763** |
| 界面词典 | 580 键、59 组（README/翻译进度顶部）；58 组、539 叶子（旧日志/翻译进度 §3.1） | 静态求值：59 组、578 叶子（含 1 个函数） | 覆盖完整；键数以实际求值为准 |
| 地图标记 | “483 个定位标记”（README/PRODUCT/ABOUT） | 763 个节点全有 `location`；精确同坐标聚合 486 组 | 文档数字保留说明；当前数据实为 763 个有坐标节点 |
| 自环 / 规范化 | “零孤立、零悬空、零自环、零重复 id” | 规范化关联输出为零自环；原始 `relatedNodeIds` 有 12 条自引用 | 说明规范化前后差异 |
| `eraId` 与 `year` | 字段规则写“`eraId` 必须与 `year` 一致” | 当前数据不少长时段/跨期节点 `year` 落在名义区间之外（如史前有晚至 -3300、古代有早至 -5000/晚至 67、中世纪有晚至 1880 等，静态清点） | 当作编辑规范而非已被全量数据严格满足的事实；跨期事件可能取起始年 |
| 分类装饰色 | DATA-FORMAT 的文明色表给 `global`/`centralAsia`/`oceania` 写“—” | `history-constants.ts` / 索引给出具体色值 | 以当前源码为准 |
| 生成器与 `nameEn` | 文档指导重跑生成器并称 23 个名称已全量双语 | `history.ts` 旧 `CATEGORIES` 无 `nameEn`，而生成索引有；按字面重跑可能丢字段（未运行验证） | 重新生成后必须检查 diff 并跑 `constants-parity` / `i18n` 测试 |
