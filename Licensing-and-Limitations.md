# 许可、来源与诚实限制

> **这个项目可以自由使用、修改甚至商用，但有两套许可、若干第三方条款，以及一份必须认真读的“不要把它当权威”的声明。** 本页把 MIT、CC BY-SA 4.0、第三方素材、AI 辅助写作的来源说明、已知限制、引用与复用方式集中讲清。

本页主要依据仓库的 [LICENSE](https://github.com/lxy0714/human-history-atlas/blob/main/LICENSE)、[LICENSE-CONTENT](https://github.com/lxy0714/human-history-atlas/blob/main/LICENSE-CONTENT)、[README.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/README.zh-CN.md)、[SOURCES-AND-INSPIRATION.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/SOURCES-AND-INSPIRATION.zh-CN.md)、[THIRD-PARTY-NOTICES.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/THIRD-PARTY-NOTICES.zh-CN.md)、[TRANSLATION-STATUS.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/TRANSLATION-STATUS.zh-CN.md) 与当前源码。**本页不是法律意见；许可以仓库原文与 CC 官方文本为准。**

快照：提交 `82a6506`。编写 Wiki 时未运行项目、未联网核对第三方最新条款；Esri、Google、Wikimedia、CARTO、OSM 等条款可能变化，公开或商用前请自行查阅官方页面。

**本页目录**

- [一、双许可总览](#一双许可总览)
- [二、代码：MIT](#二代码mit)
- [三、历史文字：CC BY-SA 4.0](#三历史文字cc-by-sa-40)
- [四、第三方素材、字体与依赖](#四第三方素材字体与依赖)
- [五、来源、致谢与内容是怎么造出来的](#五来源致谢与内容是怎么造出来的)
- [六、诚实的局限](#六诚实的局限)
- [七、文档与当前快照的差异清单](#七文档与当前快照的差异清单)
- [八、如何引用与复用](#八如何引用与复用)
- [九、报告错误与参与方式](#九报告错误与参与方式)

---

## 一、双许可总览

本仓库**双许可**，因为代码和文章是两种不同作品：

| 类别 | 范围 | 许可 | 原文位置 |
|---|---|---|---|
| **代码** | 应用源码、组件、样式/构建/测试/工具脚本、配置等；以及数据结构、字段名、标识符、坐标、日期这类事实/功能元素 | **MIT License** | [LICENSE](https://github.com/lxy0714/human-history-atlas/blob/main/LICENSE) |
| **历史文字内容** | 历史叙事正文、标题、摘要、描述、术语表、展览与随笔文字、以及所有语言的译文 | **Creative Commons Attribution-ShareAlike 4.0 International（CC BY-SA 4.0）** | [LICENSE-CONTENT](https://github.com/lxy0714/human-history-atlas/blob/main/LICENSE-CONTENT) |
| **第三方素材** | Esri 卫星瓦片与地名参考层、Google Fonts 托管字体、Wikimedia Commons 图片、CARTO/OSM 底图、npm 依赖、平台工具链等 | **各自条款，两个许可都不覆盖** | [THIRD-PARTY-NOTICES.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/THIRD-PARTY-NOTICES.zh-CN.md) 等 |

- 版权署名：`Copyright (c) 2026 吕祥宇 (lxy0714)`（两份许可文件均如此写）。
- **历史事实本身不受版权保护。** 没有人拥有“秦统一”的年份；CC BY-SA 覆盖的是本项目描述这些事实的**文字**，不是事件、人物、地点或日期本身。
- CC BY-SA 只授你使用文字的权利，**不保证内容准确**，也不转移任何底层第三方材料的权利。

---

## 二、代码：MIT

`LICENSE` 是标准 MIT License 文本（Copyright (c) 2026 吕祥宇 (lxy0714)）。要点：

- **允许：** 任何人免费获得副本，不受限制地使用、复制、修改、合并、发布、分发、再许可和/或销售软件的副本，包括商用。
- **条件：** 上述版权声明与许可声明应包含在软件的所有副本或实质性部分中。
- **无担保：** 软件按“原样”提供，不附带任何明示或暗示的担保；作者或版权持有人不对任何索赔、损害或其他责任负责。
- 按 `LICENSE-CONTENT` 的说明，代码许可适用于存储、加载和渲染内容的源码；数据结构、字段名、标识符、坐标和日期作为事实或功能元素归代码许可，不归 CC BY-SA。

**复用提示：** fork 后请保留根目录的 `LICENSE`（以及你新增/保留的第三方声明）。你可以在自己的衍生版本中采用兼容许可，但 MIT 要求保留原版权与许可声明。

---

## 三、历史文字：CC BY-SA 4.0

`LICENSE-CONTENT` 是一个说明性封面文件，指向 CC 官方许可契约与法律文本；完整法律文本以 <https://creativecommons.org/licenses/by-sa/4.0/legalcode> 为准。其覆盖范围（文件内列出的 “WHAT IS COVERED”）：

- `src/data/bodies/` 及其分片中的文章正文；
- `src/data/history.ts` 与 `src/data/history-index.ts` 中的节点标题、摘要与描述；
- 术语表条目（`src/data/glossary.ts`）；
- 展览与随笔文字（`empires`、`city-history`、`daily-life`、`learning-paths`、`empire-comparison` 以及类似文件）；
- 以上所有内容的**所有语言译文**。

**不归它管：** 存储、加载、渲染内容的源代码（归 MIT）；第三方素材（Esri 瓦片、Google 托管字体、图片、依赖等）。

### 你可以做什么

- **共享（Share）：** 以任何媒介或格式复制并再分发材料，任何目的，**包括商业目的**。
- **改编（Adapt）：** 对材料进行重混、转换、基于其创作，任何目的，**包括商业目的**。
- 只要遵守下列条款，授权人不能撤销这些自由。

### 你必须遵守的条款

| 条款 | 要求 |
|---|---|
| **署名 Attribution** | 给予适当署名、提供许可链接、**注明是否作了修改**；可以合理方式为之，但不得暗示授权人认可你或你的使用 |
| **相同方式共享 ShareAlike** | 若你重混、转换或基于材料创作，必须以**同一许可**分发你的贡献 |
| **不得附加限制** | 不得用法律条款或技术措施限制他人行使许可允许的行为 |

### 合规署名的四个要素（模板）

`LICENSE-CONTENT` 给出的合规署名示例：

> "Historical content from Human History Atlas
> (https://github.com/lxy0714/human-history-atlas) by 吕祥宇 (lxy0714),
> licensed under CC BY-SA 4.0
> (https://creativecommons.org/licenses/by-sa/4.0/).
> [Indicate here whether you modified the text.]"

中文示意：**项目名 Human History Atlas（人类文明时间地图）+ 作者吕祥宇（lxy0714）+ 来源链接 + 许可名称与链接 CC BY-SA 4.0 + 是否修改的说明**。

- **衍生作品**：还要说明你改了什么（节选、改写、删减、补充、重新编排等）。
- **翻译**：说明这是翻译，并指出目标语言；译文本身也按 CC BY-SA 4.0 发布。
- 不得暗示原作者为你背书；不得给材料加上限制他人行使许可的 DRM/额外条款。
- 若你把本项目内容与代码一起再分发，请分别保留/标注内容（CC BY-SA）与代码（MIT）的许可，并保留第三方署名/条款。

### 你可以商用吗？

- **代码：** 可以，MIT 允许商用（保留声明）。
- **文字内容：** CC BY-SA 4.0 允许商用，但必须满足署名、许可链接、注明修改、相同方式共享、不得附加限制等条件。
- **第三方：** 商用风险主要在第三方，而非 MIT/CC 本身。尤其 Esri 底图条款可能依用途、流量要求 ArcGIS 账号或订阅；Wikimedia 图片各自有许可（部分要求署名/相同方式共享）；Google Fonts 有隐私考量；部分 npm 依赖无明确许可字段。**公开或商用前请自行核对，本文不构成法律意见。**

---

## 四、第三方素材、字体与依赖

`LICENSE` 与 `LICENSE-CONTENT` 只覆盖本项目自己创作的部分；以下归他人所有，各自保留条款。

### 1. Esri World Imagery（卫星底图与地名标注）

- 源码中的瓦片 URL：`https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}`；当前 `MapView.tsx` 还使用 Esri 的 `World_Boundaries_and_Places` 参考标注层，`HistoryProjector.tsx` 也引用 Esri 影像。
- **运行时拉取，仓库不打包任何瓦片**；需要联网，离线不可用。**MIT 与 CC BY-SA 都不授予你任何使用 Esri 影像的权利。**
- 必须保留地图上的 Esri 署名串；删掉它违反条款，不是样式选择。
- 公开或商用部署前，**自行核对现行条款**。第三方声明指出 Esri 底图使用条款区分开发、内部使用与公开/商用部署，并可能依用途与流量要求 ArcGIS 账号或订阅。权威出处（文档给的链接）：
  - Esri 使用条款：<https://www.esri.com/en-us/legal/terms/full-master-agreement>
  - ArcGIS Online 底图条款：<https://www.esri.com/en-us/arcgis/products/arcgis-online/resources>
- 项目维护者是在一个个人、非商业教育项目中使用公开瓦片端点；**本项目不授予你 Esri 权利，也无法保证你的预期用途被允许**。商业产品、高流量站点或离线再分发，请先向 Esri 核实许可地位或换底图。
- **换底图选项（文档提及）：** OpenStreetMap 栅格瓦片（ODbL，需署名且有瓦片使用政策）、自建瓦片服务、或签约商业供应商。当前源码中 `MapView.tsx` 还配置了 `dark` 底图：`https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png`，署名 “© OpenStreetMap contributors © CARTO”；卫星瓦片异常时源码有降级到深色底图的逻辑。**第三方声明正文没有单独展开 CARTO / OSM 的条款**，若你的部署会用到该底图或替换方案，请自行核对 CARTO 与 OSM 的现行瓦片/署名条款。换底图仍要保留两条放映机不变量（`isolation: isolate` 与 portal）。

### 2. 网页字体（Google Fonts）

| 字族 | 用途 | 许可 |
|---|---|---|
| **站酷小薇 ZCOOL XiaoWei** | 标题/展示字 | SIL Open Font License 1.1 |
| **Noto Sans SC** | 正文无衬线 | SIL OFL 1.1 |
| **Noto Serif SC** | 衬线 / 竖排古籍 | SIL OFL 1.1 |

- 当前 `index.html` 从 Google Fonts 加载（CSS `fonts.googleapis.com`、字体文件 `fonts.gstatic.com`）。
- OFL 1.1 允许打包、自托管、修改与商用；要求随字体附带许可与版权声明，修改版不得使用保留字体名。
- **隐私提示：** 从 Google Fonts 加载会把访客 IP 发给 Google；如对 GDPR 等有顾虑，请自托管字体（教程见[部署指南](Deployment)与 CUSTOMIZATION §4）。
- 上游 Vite preset 默认把字体地址改写到 `https://miaoda.feishu.cn/fonts`；该镜像公网可达，但第三方声明称其是平台便利设施。独立部署走模式 C：文档记录单纯 `MIAODA_FONTS_MIRROR_OFF=1` 不生效，靠 `scripts/strip-platform-telemetry.mjs` 改回 Google 源；详见[部署指南](Deployment)。

### 3. Wikimedia Commons 图片（源码中额外可见）

- `src/data/wikimedia-images.ts` 为部分重点节点配置了 `upload.wikimedia.org` 的稳定缩略图 URL（本快照静态清点约 27 个节点条目）；`DetailPanel` 加载成功时显示图片并标注“图片来源：Wikimedia Commons”。
- 这些是**运行时外链**，不在包内，也不受 MIT/CC BY-SA 覆盖；不同图片的版权与许可状态各不相同。文件注释称“公共领域/CC 图片”，但**第三方声明正文并未逐张列出许可或署名**。若你公开/商用部署，尤其要审计配图的许可与署名；最稳妥的是保留来源标注并在必要时替换/移除。
- 外链依赖网络，加载失败时详情面板回退到无图样式（`DetailPanel` 中有 `imageError` 处理）。

### 4. 平台遥测与构建工具链

- 上游 preset 在默认模式下注入四个脚本：性能 SDK（`sf3-scmcdn-cn.feishucdn.com`）、Slardar APM（`lf3-short.ibytedapm.com`）、Tea/LogAnalytics（`lf3-cdn-tos.bytescm.com`）、内联 `viewContext`（`window.appId`/`userId`/`tenantId` 占位符）。推荐的模式 C 会用 `scripts/strip-platform-telemetry.mjs` 摘除它们；若不剥离就公开部署，你是在把访客数据发给第三方分析端点。
- 模式 B（standalone）同样不注入这些脚本，代价是失去代码分割。
- 运行期 `@lark-apaas/client-toolkit-lite` 仍可能在静态主机上尝试平台接口，导致[部署指南](Deployment)列出的三条已知非致命控制台报错；应用源码只从该包引入 `logger`、`scopedStorage`、`AppContainer` 等少量接触面。

### 5. npm 依赖

第三方声明基于 2026-11-21 对 `node_modules` 的实测记录（本 Wiki 未重装复核）：

- 本快照 `package.json` 有 **56 个 `dependencies` + 9 个 `devDependencies` = 65 个直接依赖**。文档称 65 个直接依赖全部使用宽松许可（MIT / ISC / BSD / Apache-2.0）。
- 顶层包许可分布（文档记录）：MIT 607、ISC 40、Apache-2.0 36、BSD-3-Clause 11、BSD-2-Clause 10、MPL-2.0 3、Unlicense 2、Python-2.0 1、CC-BY-4.0 1、CC0-1.0 1、0BSD 1、未声明 license 字段 4。这里的包数含传递依赖，不等于直接依赖数。
- 需要注意的传递依赖：`lightningcss`（含平台二进制，1.32.0，**MPL-2.0**，构建期由 Tailwind 使用；修改其文件需以 MPL 提供那些文件，不对你的应用源码施加义务）、`caniuse-lite`（1.0.30001819，**CC-BY-4.0**，需署名，构建期）、`argparse` 2.0.1（Python-2.0）。
- **未声明 `license` 字段的包（文档披露）：** `@lark-apaas/dataloom` 0.1.6、`@lark-apaas/miaoda-inspector` 1.0.25、`@lark-apaas/observable-web` 0.1.11、`svg-tags` 1.0.0。**没有许可字段不等于获得授权**；三个 `@lark-apaas/*` 是平台 publishes 在 npmjs 的包，本项目不主张权利也无法授权给你。如需完全干净的许可链，请审计或移除这些依赖。
- 主要运行时库许可（文档口径）：React/React DOM 19.2 MIT、Vite 8 MIT、TypeScript 5.9 Apache-2.0、Tailwind CSS 4.2 MIT、Radix UI MIT、Leaflet 1.9.4 BSD-2-Clause、ECharts 5.6 Apache-2.0、Framer Motion 12.38 MIT、react-router-dom 7.13 MIT、Vitest 5 MIT、lucide-react 0.577 ISC、next-themes MIT、crypto-js MIT。
- 任何新增依赖的 PR 都必须更新第三方声明；别信这张会漂移的表，自己跑 `npm ls --all --json` 或扫 `node_modules/*/package.json` 的 `license` 字段。

### 6. 商标与背书

文明、朝代、历史人物、地点与事件的名称均为描述性使用；若含商标归各自所有者。本项目与 Esri、Google、字节跳动或内容库中提及的任何机构**无关联、未获背书、未受赞助**。

---

## 五、来源、致谢与内容是怎么造出来的

> **一个不肯交代内容来源的历史产品，比没用更糟。** ——[来源与灵感](https://github.com/lxy0714/human-history-atlas/blob/main/docs/SOURCES-AND-INSPIRATION.zh-CN.md)

### 作者与项目

- **作者：** 吕祥宇（[@lxy0714](https://github.com/lxy0714)），个人项目。
- **仓库：** <https://github.com/lxy0714/human-history-atlas>。
- **开始：** 2026 年 8 月；**开源：** 2026 年 11 月；首个开源版本 1.0.0 于 2026-11-21 发布。
- **致谢：** 项目站在开源工作之上——React、Vite、TypeScript、Tailwind CSS、Radix UI、Leaflet、ECharts、Framer Motion、Vitest、lucide-react 等；历史知识框架归功于通行史学共识与公开学术/通俗综述传统；设计语言借鉴博物馆展柜与展签、线装书、宣纸与墨、卫星考古、平行时间轴工具与大战略游戏界面（具体见[功能与设计](Features-and-Design)）。项目与 Esri、Google、字节跳动等无关联或赞助。

### 内容来源——如实版本

**这个内容库是 AI 辅助写作。** 精确含义：

**它意味着：**

- 文字由大语言模型生成，依据既有主流史学共识，再由作者组织进带类型的 schema；
- 选材、侧重、框架、措辞以及“哪些节点值得写长文”的判断是**机器生成的决策**，只经过部分人工复核；
- 已有英文译文同样由机器生成，复核状态相同；中文长文约 810,738 汉字（旧文档的 261 万字是重复计数）。

**它不意味着：**

- **不是**任何单一参考书的转录、节选、翻译或改写；没有哪本书被数字化进仓库；
- **不是**对维基百科或其他百科的抓取；
- **不是**同行评议学术成果；
- **不是**任何事的一手史料；
- 没有“写作时实际查阅过的参考书目”——说一致可以，说查阅过具体著作是不诚实。

**模型知识一致于：** 本科教学通史类世界史综述、标准七期分期、主流考古学与测年学结论、中国通行朝代纪年、被广泛接受的年代与归属。这是在描述一致性，不是开参考书目。

### 你必须接受的后果

> **不要把这个内容库当权威引用。** 论文里不行、作业里不行、新闻里不行、课堂考评里不行、法律文书里不行。请先对照一手或学术来源核实。

“大方向对”不等于“已核实”。一个 763 节点、约 81 万字的内容库必然包含错误——年代的、归属的、侧重的、遗漏的；没有人把这 81 万字逐条对着史料读过。**找出并报告错误是最有价值的贡献。**

### 已承认的系统性偏差

| 偏差 | 表现 | 怎么办 |
|---|---|---|
| **年代不确定性被抹平** | 史前与青铜时代早期学界给的是区间，这里写成单一年份 | 公元前 1000 年以前年份一律当近似值 |
| **欧洲中心的分期** | “中世纪”被全球套用，而它本是欧洲分期 | 时代色带是导航便利，不是对世界分期的主张 |
| **共识滞后** | 较新的考古学修订可能未反映 | 有争议的一律自行核实 |
| **争议问题上语气笃定** | 学界分歧处行文未必给出应有保留 | 交叉核对；用 `disputed` 字段记录分歧 |
| **深度不均** | 中国 270 节点 vs 大洋洲 15 个 | 深度反映资料可得性，不是历史重要性 |

### 确实属于人为的编辑决策

1. **十个文明，不是五个**：非洲（46）、中亚（23）、美洲（50）、大洋洲（15）是开发过程中专门扩充的；第一版恰好有欧洲权重过高的毛病，后来补上。
2. **每个节点都有长文正文**：763 个全有，测试强制；无占位词条。
3. **没有孤立节点**：开发期找出并补上 76 个孤立节点；测试禁止回归。
4. **2,396 组唯一关联对**：去重、双向、规范化后零悬空/零自环；测试强制。
5. **576 个 `important`**：关于“什么配进一部 300 万年概览”的编辑判断，可争论，欢迎开 issue。
6. **没有 emoji、没有游戏化彩带**：语调是博物馆，不是手游；课程化/社交化功能也刻意不做。

### 内容许可中的准确度声明

`LICENSE-CONTENT` 在 “IMPORTANT NOTICE ON PROVENANCE AND ACCURACY” 再次强调：语料是 AI 辅助写作、非同行评议来源；选择、强调与措辞由机器生成且仅部分人工复核；任何节点都可能有错；**不要在学术、法律、新闻或教育考评语境中作为权威引用**；CC BY-SA 只授予文字权利，不附准确性担保。修正欢迎，且是最有价值的贡献。

---

## 六、诚实的局限

### 1. 英文覆盖不完整

- 已达成并经浏览器/测试记录：四主视图可见文案“零中文”（仅保留 `史` 品牌标）；界面词典、763/763 节点标题+摘要、763/763 年份显示、23 个分类名、7 时代简介、37 帝国名、33 首都名、27 专题卡片全部双语。
- **远未达成：** 长文正文仅 **15 / 763** 节点（7,649 英文词，约 2.0%）；748 个节点回退中文，并在界面显示明确提示卡。剩下约 81 万汉字。
- 未逐个 DOM 实测范围：专题馆内部 27 个子应用、详情面板长文区、移动端底部 Tab。
- 当前 137 个 `.tsx` 中 82 个仍含中文字符（含注释、fallback、数据，不代表全是未译 UI），零散界面字面量仍在清理。
- 若切到 English 在正文看到中文：那是**文档写明的回退行为**，不是 bug；欢迎贡献翻译。

### 2. 内容准确度

- AI 辅助写作、部分人工复核、无同行评议、无逐条核查；存在错误风险；系统性偏差见上表；不要当权威引用；有争议请用 `disputed` 与来源。
- 翻译与英文正文也继承同样的复核状态；英文译文仍是 15 节点的机器生成内容。

### 3. 覆盖与深度不均

- 文明分布：中国 270、欧洲 226、美洲 50、中东 47、非洲 46、东亚其他 39、全球 25、中亚 23、南亚 22、大洋洲 15；这是十文明补丁后的结果，但仍不均；深度反映资料可得性，不是历史重要性。
- 时代分布：246 个中世纪节点最多，史前 10 个；不同文明/时期的长文长度与深度不一。
- `important` 576 个节点的选择是编辑判断，可争论。

### 4. 网络、离线与隐私

- **地图需要联网且受第三方条款约束**：Esri 卫星瓦片、CARTO 暗色底图（源码额外可见）、地名标注运行时拉取，仓库不打包瓦片；离线单包模式也看不到地图。
- Google Fonts 运行时请求（IP 给 Google）；Wikimedia 图片外链；如隐私敏感请自托管字体/图片并换底图。
- 没有 PWA 离线缓存：源码注释说明因 CDN 302 重定向导致 service worker 无法注册，项目未启用。
- 平台遥测仅在推荐模式 C（strip 脚本）或模式 B 下移除；直接部署模式 A 原始产物会把访客数据发给平台分析端点。

### 5. 无后端、无账号、无同步

- 没有后端、数据库、账号、评论、批注、修订历史、跨设备同步。
- 主题、语言、视图、收藏、阅读位置、时间范围、进度等只存在当前浏览器；隐私模式/禁用存储时 `safeScopedStorage` 回退到内存，退出即失。
- 这是设计选择（内容即代码、靠 PR 评审），不是未完成的后端。

### 6. 无障碍仍有已知缺口

- 已做：五套主题对比度实测到 WCAG 3:1；热区扩大通过 padding、重点控件 ≥44×44；语言/主题菜单 `role=menu` 键盘支持；移动端底部 Tab；`aria-label` 等语义。
- 已知不足：**全站移动端 <44px 热区普查尚未完成**；未做全面第三方 WCAG 审计或认证；专题子应用、详情长文、移动底部 Tab 未逐个做英文态/无障碍实测。
- 文档状态冲突：CHANGELOG 未发布/ABOUT 仍列 `<html lang>` 切换不更新与时代/分类名英文态仍中文为未修；但当前 `I18nProvider` 已同步 `documentElement.lang`，常量与 `ln()` 已接线并有测试锁定，翻译进度页记为已修。以当前源码与较新翻译进度页为准，但未在浏览器复测。请把这类状态当作需要验证的事项，而不是“保证没问题”。

### 7. 工程与运维边界

- 首屏/分片/圆角/gzip 门禁强，但测试不覆盖视觉回归、真实浏览器全量交互、历史准确性、部署主机行为；当前快照 `.github/` 没有 CI workflow，门禁依赖本地命令/维护者执行。
- 移动端<44px 与部分功能“有测试”不等于“全站每处都验证”。
- `medieval-china-a` 已贴 110,000 字节 gzip 软上限（文档记录 109,334，余 666 字节 / 0.61%），需要拆分而非抬阈值。
- 文档记录存在漂移（见下节）；fork/部署请以当前代码与实际构建为准。
- 个人项目按余力维护，无 SLA；仅 GitHub Issues/PR，无邮件列表、Discord、支持邮箱。

---

## 七、文档与当前快照的差异清单

以下矛盾均为本 Wiki 编写时静态对照仓库文档与当前源码/数据发现，集中列出，避免读者被不同页面的数字搞晕。**处理原则：较新的 README、TRANSLATION-STATUS 更正说明、CHANGELOG 未发布条目 + 当前代码/数据优先；无法运行核实的明确标“未验证”。**

| 主题 | 文档中较旧/冲突的说法 | 当前快照的核对结果 | 本 Wiki 采用 |
|---|---|---|---|
| 中文长文语料量 | 2,611,914 字 / 261 万字（README 多处、PRODUCT、ABOUT、SOURCES、ARCHITECTURE、CHANGELOG、DATA-FORMAT、DEPLOYMENT 等） | 对 shards 实测式计数 **810,738** 汉字；era 聚合 810,602 是重复；TRANSLATION-STATUS 已更正 | 约 **81 万 / 810,738 汉字** |
| 中文正文分片数 | 29 个（README、ARCHITECTURE、PRODUCT、ABOUT、CHANGELOG、DATA-FORMAT） | 当前 22 个 shard 文件、`SHARD_BODY_IMPORTS` 22 条、TRANSLATION-STATUS 更正表写 22 | **22** |
| 英文元数据覆盖 | 133/763 有元数据、630 个缺（PRODUCT、ABOUT、ARCHITECTURE、DATA-FORMAT、CONTRIBUTING、旧 CHANGELOG） | `en-node-meta.ts` 763 条、id 与索引完全对应、无中文残留（测试记录）；README 与 TRANSLATION-STATUS 顶部写 763/763 | **763/763** |
| 界面词典键数 | 580 键 / 59 组（README、TRANSLATION-STATUS 顶部）；58 组 / 539 叶子键（TRANSLATION-STATUS §3.1、旧日志） | 静态求值 `en-US.ts`：59 顶层组、578 个叶子（含 1 函数） | 覆盖完整；注明口径差异 |
| 单元测试数 | 154 个 / 16 文件（README、CONTRIBUTING、DEPLOYMENT、ARCHITECTURE、PR 模板） | CHANGELOG 未发布记 171；当前测试文件静态清点 **171 用例 / 19 文件**，门禁 17 / 4 文件 | 记录两套口径；当前静态 171 + 17，未运行 |
| 门禁配置注释/文档 | `test-gate.sh` 注释写 3 个文件；ARCHITECTURE 阈值表只列 4 项 | 配置包含 4 个门禁文件；测试阈值表现有 7 项（含 DetailPanel、relations、medieval-china-a） | 以配置/测试源码为准 |
| 地图标记数 | 483 个（README、PRODUCT、ABOUT） | 当前索引 763 节点全有 `location`，按精确同坐标聚合 486 组 | 保留文档 483 说明，同时标注当前数据 |
| 关联自环 | “零自环”（README、SOURCES、DATA-FORMAT 等） | 规范化关联输出零自环（测试通过）；原始 `relatedNodeIds` 含 12 条自引用，代码跳过 | 区分原始数据与图口径 |
| `eraId` 与 `year` 一致 | DATA-FORMAT 字段规则写“必须与 year 一致” | 多个长时段节点年份落在名义时代区间外（如史前 -3300、古代 -5000..67 等） | 视为编辑规范；数据现状注明 |
| `<html lang>` / 时代分类英文 | CHANGELOG 未发布与 ABOUT 列为仍未修；PRODUCT/ABOUT 又写“133 元数据”等 | `I18nProvider` 已有同步 effect；`nameEn` 已接线并有 parity 测试；TRANSLATION-STATUS 列为已修/全量 | 以当前源码 + 翻译进度为准；未浏览器复测 |
| 主题位置与持久化 | CUSTOMIZATION 说令牌在 `src/index.css`；ARCHITECTURE 说通过 `next-themes` + `safeScopedStorage` | 令牌实际在 `src/tailwind-theme.css`；`ThemeSwitcher` 直接 `data-theme` + `safeScopedStorage`；`next-themes` 仅见 `RelationGraphModal.tsx` | 以当前源码为准 |
| 构建模式 chunk 数 | 模式 A 表/现场记录 107，§4.3 与 CHANGELOG 未发布记 109 | 未构建，无法确认 | 两者都注明，以实际构建为准 |
| 子路径 `CLIENT_BASE_PATH` | DEPLOYMENT §7 称直接设置会覆盖 `MIAODA_APP_ID` 映射 | `build.sh` 无条件 `export CLIENT_BASE_PATH="${MIAODA_APP_ID:+/app/$MIAODA_APP_ID}"`；只设 CLIENT_BASE_PATH 时按字面被清空 | 警告为未验证高风险，见[部署指南](Deployment) |
| 生成器与 `CATEGORIES.nameEn` | 文档指导重跑生成器即可同步，称 23 个名称已双语 | `history.ts` 旧 `CATEGORIES` 无 `nameEn`，生成索引有；按字面重跑可能丢字段（未运行验证） | 提醒检查 diff 与测试，见[数据与时间线](Data-and-Timeline) |
| 第三方声明范围 | 主要列 Esri 瓦片、Google Fonts、npm 依赖与平台遥测 | 源码还可运行期访问 CARTO/OSM 暗色瓦片、Esri 参考标注层、Wikimedia Commons 图片 | 作为需自行审计的额外第三方列出 |
| 更新日志时间状态 | CHANGELOG `[未发布]` 与 1.0.0 仍写 261 万字、29 分片、133 节点等旧状态 | 与 README/TRANSLATION-STATUS 顶部更正、当前源码冲突 | 采用更正后状态 |

---

## 八、如何引用与复用

### 引用这个项目

**内容署名（推荐直接套用 `LICENSE-CONTENT` 模板）：**

```text
Historical content from Human History Atlas
(https://github.com/lxy0714/human-history-atlas) by 吕祥宇 (lxy0714),
licensed under CC BY-SA 4.0
(https://creativecommons.org/licenses/by-sa/4.0/).
Changes: [说明你是否修改/删减/翻译/重排；若是翻译，注明目标语言；若无修改写 "No modifications."]
```

- 网页/文档中附上仓库链接、许可链接与修改说明；不要暗示原作者为你的观点或产品背书。
- **学术引用注意：** 本项目不是同行评议来源，也不是任何单一参考书的转录，没有可引用的参考书目；不要用它作为论文、作业、法律、新闻、课堂考评的权威文献。请引用真实的一手/学术来源。若确需提及本项目，应作为“AI 辅助整理的学习资料/数字人文作品”如实说明其来源与局限（许可仅要求署名，不保证准确性）。
- 代码引用保留 MIT 版权与许可声明；若同时使用内容，遵守 CC BY-SA 的四要素与相同方式共享。

### 复用与再创作清单

1. **保留许可文件与署名**：`LICENSE`、`LICENSE-CONTENT`、第三方声明；修改时注明；衍生内容沿用 CC BY-SA 4.0。
2. **你新增的贡献**：按仓库约定，代码以 MIT、内容与翻译以 CC BY-SA 4.0 发布（贡献指南第九节）；不要粘贴受版权保护的书籍/付费墙文章/其他百科文字。
3. **换底图/字体/图片**：逐项确认第三方条款；移除或替换不适合商用的素材；保留必要的署名；必要时自托管。
4. **公开或商用部署前**：核对 Esri、CARTO/OSM、Wikimedia、Google Fonts、npm 依赖许可；剥离平台遥测（模式 C）并验证产物无 `ibytedapm`/`bytescm`/`feishucdn`/镜像字体残留；做浏览器与移动端实测。
5. **Fork 成自己的图谱**：视图、放映机、关联图、性能门禁与主题无关，可替换内容与三根轴（ERAS/CIVILIZATIONS/CATEGORIES）；保留或更新来源/许可/第三方声明；参考[部署指南](Deployment)与[自行修改教程](https://github.com/lxy0714/human-history-atlas/blob/main/docs/CUSTOMIZATION.zh-CN.md)。
6. **不要**声称拥有 Esri 瓦片、Google 字体、Wikimedia 图片或第三方库的权利；不要移除地图署名；不要用额外法律/技术限制阻止他人行使 CC BY-SA 许可。

---

## 九、报告错误与参与方式

- **史实错误：** 用 `.github/ISSUE_TEMPLATE/factual-correction.yml` 或直接 PR，必须给节点 id、当前原句、更正文字、来源、来源为何权威、学界是否存在分歧；来源限学术著作、一手文献、考古报告或机构出版物——另一部百科、另一个 AI、无出处博客不算。带来源会被合并；有争议建议加 `disputed`。
- **翻译问题/翻译贡献：** `.github/ISSUE_TEMPLATE/translation.yml`；步骤与规则见[开发与贡献](Development-and-Contributing)与[翻译进度页](https://github.com/lxy0714/human-history-atlas/blob/main/docs/TRANSLATION-STATUS.zh-CN.md)。
- **Bug：** `.github/ISSUE_TEMPLATE/bug-report.yml`，写清视口、主题、语言、浏览器与操作系统、控制台输出、是否干净重载可复现，视觉类附截图；先对照[部署指南](Deployment)中的已知非致命控制台报错。
- **贡献流程、PR 清单与许可同意：** 见[开发与贡献](Development-and-Contributing)；预期渠道仅为仓库 [Issues](https://github.com/lxy0714/human-history-atlas/issues) 与 [Pull Requests](https://github.com/lxy0714/human-history-atlas/pulls)，无邮件列表、Discord 或支持邮箱；个人项目无 SLA，但“宁可被纠正，也不愿被辩护”。

---

**再次声明：** 本页是对仓库文件的整理，不构成法律意见；具体权利义务以 [LICENSE](https://github.com/lxy0714/human-history-atlas/blob/main/LICENSE)、[LICENSE-CONTENT](https://github.com/lxy0714/human-history-atlas/blob/main/LICENSE-CONTENT)、CC BY-SA 4.0 官方文本及第三方各自现行条款为准。内容准确度请以一手与学术来源为准，不要引用本项目作为权威。
