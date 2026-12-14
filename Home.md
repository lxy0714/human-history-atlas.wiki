# 人类文明时间地图 · Human History Atlas Wiki

> **一句话：** 一座纯静态、博物馆式的交互历史图谱——用时间轴、卫星地图、百科列表与专题馆四种透镜，读同一批 **763 个历史节点**。

欢迎来到 `lxy0714/human-history-atlas` 的项目百科。这里把仓库自带的双语文档、更新日志、`package.json` 与当前源码整理成可互链的 Wiki，方便游客、贡献者和部署者从不同入口进入。

本 Wiki 的事实快照为公开仓库的提交 `82a6506`（`docs: sync coverage and deployment claims with what was actually measured`）。**编写过程只做了源码与文档的静态阅读和清点，没有安装依赖、没有运行构建、测试或部署。** 文中凡是“实测”“通过”等表述，均为转述仓库文档的记录；本页会在数字冲突处明确标注口径。

---

## 一、项目是什么

**人类文明时间地图（Human History Atlas）**，界面内亦题作「全球历史全景」，是一个**纯展示型的交互历史百科**。它不是 CMS、不是可编辑 wiki、不是游戏，也没有后端、数据库或账号系统：全部内容以带类型的 TypeScript 随工程发布，整体构建成静态文件，可托管在任意静态主机上。

它围绕一个核心判断建造：**历史更适合被看成一种形状，而不是一份清单。** 年份清单说不清“同时性”——汉与罗马几乎平行地兴衰，玛雅筑城时欧洲正处中世纪。于是同一批节点被做成四种读法，节点之间的关联则被当作一等数据。

- **作者：** 吕祥宇（[@lxy0714](https://github.com/lxy0714)），个人项目
- **仓库：** <https://github.com/lxy0714/human-history-atlas>
- **时间线：** 2026 年 8 月开始开发，2026 年 11 月开源，2026-11-21 发布首个开源版本 1.0.0
- **形态：** React + Vite 的静态单页应用
- **英文名：** Human History Atlas

更完整的产品立意见[功能与设计](Features-and-Design)与[四种阅读方式](Four-Ways-to-Explore)。

---

## 二、核心数字速查

下表“仓库文档口径”来自中文 README 与[翻译进度](https://github.com/lxy0714/human-history-atlas/blob/main/docs/TRANSLATION-STATUS.zh-CN.md)；“本快照静态清点”是编写 Wiki 时直接读取当前仓库文件得到的结果。**两者不一致处在备注中说明，不把矛盾藏起来。**

| 指标 | 数值 | 来源与备注 |
|---|---|---|
| 历史节点 | **763 个** | 文档与 `ALL_HISTORY_NODES_INDEX` 一致 |
| 时代 | **7 个** | 史前 / 古代文明 / 古典时代 / 中世纪 / 大航海与近代 / 工业时代 / 现代 |
| 文明 | **10 个** | 中国、欧洲、美洲、中东、非洲、东亚其他、全球、中亚、南亚、大洋洲 |
| 节点类型 | **5 种** | `event`、`person`、`dynasty`、`artifact`、`myth`，默认 `event` |
| 分类标签 | **6 种** | 政治、军事、科技、文化、神话、文物 |
| 有长文正文的节点 | **763 / 763** | `hasBody` 全为 `true`，正文在分片里 |
| `important` 节点 | **576 个** | 驱动放映机事件流与时间轴层级 |
| 唯一关联对 | **2,396 组** | 类型化关系与显式交叉引用去重并集；见[数据与时间线](Data-and-Timeline) |
| 长文正文体量 | **约 810,738 个汉字** | 以 `src/data/bodies/shards/*.ts` 计；旧文档里的 2,611,914 / “261 万字”是重复计数，已由翻译进度页更正 |
| 中文正文分片 | **22 个** | 当前 `shards/` 文件数与 `SHARD_BODY_IMPORTS` 一致；README、架构、产品等仍写“29 个”，属旧口径 |
| 英文长文正文 | **15 / 763 节点**（7,649 个英文词） | 来自 `prehistoric-others` 10 节点与 `ancient-others` 5 节点 |
| 英文节点标题与摘要 | **763 / 763** | 位于 `src/data/i18n/en-node-meta.ts`；文档中“133 个节点”是旧数据 |
| 界面主题 | **5 套** | 博物馆（默认）、墨夜、羊皮纸、宣纸、竹简 |
| 专题馆卡片 | **27 个** | `SPECIAL_TOPICS` 当前清点为 27，标题与简介均带英文 |
| 单元测试 | 文档记录 154 → 未发布日志记录 **171** | 当前测试源文件静态清点为 19 个文件、171 个 `it/test` 用例；本次未运行 |
| 构建门禁 | **17 个** | 4 个门禁文件；两套测试均零 `.skip`（静态检查未见跳过标记） |
| 地图标记 | 文档写 **483 个** | 当前索引中 763 个节点全部有 `location`，按完全同坐标聚合为 486 个坐标点；“483”与当前数据对不上 |

> **数字口径提醒：** 仓库文档本身正在迭代。本 Wiki 以较新的 README、翻译进度页、更新日志“未发布”条目和当前代码为准，并在[许可与局限](Licensing-and-Limitations)中集中列出所有已发现的文档漂移。

---

## 三、四种阅读方式速览

四种方式看的是**同一份索引、同一张关联图、同一个详情面板**；视图只是透镜，不是四个割裂的应用。

| 视图 | 英文 | 怎么读 | 最适合 |
|---|---|---|---|
| **时间轴** | Timeline | 按年代沿主脊走，按时代分组、可按文明/分类/关键词筛选 | 第一次通读、建立年代顺序感 |
| **世界地图** | World Map / Satellite Map | 在 Leaflet + Esri 卫星影像上按地理读，标记按文明着色 | 理解地理、河流、海岸与扩散 |
| **百科列表** | Encyclopedia / List | 密集可检索卡片网格，为扫视和查询优化 | “把中世纪、中东、军事标签的都列出来” |
| **专题馆** | Special Halls / Special Hall | 跨时代横切的 27 个策展专题：帝国、城市、日常、测验、学习路径等 | 主题式学习、跳出年代顺序 |

此外还有两个贯穿视图的“读法”：

- **历史放映机（History Projector）**：全屏播放模式，年份游标从公元前 300 万年推进到至今，地图与事件日志同步累积。
- **文明泳道（Swimlanes）**：在时间轴内切换为十条并行泳道，一眼看见十个文明的“同时呼吸”。

每种视图的用途、交互与适合人群，详见 **[四种阅读方式](Four-Ways-to-Explore)**。

---

## 四、适合谁

| 读者 | 可以从这里得到什么 |
|---|---|
| **学生** | 先看一个时代的形状，再挂细节；学习路径、术语表、年代换算、时间胶囊可辅助建立框架 |
| **教师** | 历史放映机适合课堂演示与录屏；地图适合讲地理与文明的同步性 |
| **写作者 / 游戏设计者** | 快速查跨文明上下文、年代与地理定位；但请把内容当灵感与线索，而非权威考据 |
| **普通历史爱好者** | 当作一本能按年代、地点、主题自由翻的博物馆图录 |
| **贡献者** | 英文长文翻译（最大缺口）、带来源的史实纠错、无障碍与文档改进 |
| **开发者 / 部署者** | 一个 React + Vite 静态内容工程：内容即代码、分片懒加载、gzip 体积门禁、诚实降级的双语 overlay，可研究或 fork |

它**不是**：游戏、可编辑 wiki、CMS、学术权威参考书、带评分与班级的课程平台。

---

## 五、页面导航

| 页面 | 一句话说明 |
|---|---|
| [Home](Home) | 你正在读的总览：数字、四种读法、适合谁、阅读路径与许可概览 |
| [Four-Ways-to-Explore](Four-Ways-to-Explore) | 时间轴、卫星地图、百科列表、专题馆四种读法各自的用途、交互、细节与快捷键 |
| [Special-Topics-Reference](Special-Topics-Reference) | 27 个专题逐个详解：主题、收录内容或玩法、适合怎么用、数据依据、按兴趣选专题与联动口径 |
| [Accessibility-and-Responsive-Design](Accessibility-and-Responsive-Design) | 语义与 ARIA、已实现快捷键逐项核查、焦点与减弱动态、五套主题对比度、响应式断点与改进建议 |
| [Features-and-Design](Features-and-Design) | 博物馆设计语言、五套主题、双语完成度、核心功能、工程特点、可访问性与许可边界 |
| [Getting-Started](Getting-Started) | 环境要求、安装、npm 脚本、默认访问方式、首次体验路线、常见启动问题 |
| [Data-and-Timeline](Data-and-Timeline) | 节点/时代/文明/分类/关联的数据模型、真实字段与示例、语料来源、怎样新增或修订条目 |
| [Architecture](Architecture) | 技术栈、目录布局、路由与数据流、构建与测试工具链、关键脚本与“不许回归”的不变量 |
| [Development-and-Contributing](Development-and-Contributing) | 测试与校验、代码规范、翻译规则、提交与 PR 清单、新增文明/展览/功能的步骤 |
| [Accuracy-and-Sources](Accuracy-and-Sources) | AI 辅助写作与人工审校边界、无逐节点来源的实情、`disputed`/`important`/记忆点统计、系统性偏差、引用原则与带来源纠错流程 |
| [Deployment](Deployment) | 三种构建模式、GitHub Pages 等静态托管、子路径、环境变量、自定义主题、排错与已验证边界 |
| [Licensing-and-Limitations](Licensing-and-Limitations) | MIT 与 CC BY-SA 4.0 的边界、来源与致谢、AI 辅助写作说明、已知限制与如何引用复用 |
| [FAQ](FAQ) | 基于文档的常见问答：是不是游戏、能否离线、能否商用、如何纠错、为何英文正文仍是中文 |

新增的三篇深度参考分别回答：专题馆里究竟有什么、怎样更可访问地使用、以及内容能信到什么程度。

---

## 六、推荐阅读路径

### 路线 A：游客 / 第一次接触（约 15 分钟）

1. 读本页的“项目是什么”与“核心数字”。
2. 进入 **[四种阅读方式](Four-Ways-to-Explore)**，挑一种你最想试的视图。
3. 对专题馆好奇，翻 **[专题馆全景参考](Special-Topics-Reference)** 的“按兴趣选专题”；想了解键盘、屏幕阅读器与小屏体验，读 **[可访问性与响应式设计](Accessibility-and-Responsive-Design)**。
4. 想知道它为什么长这样，读 **[功能与设计](Features-and-Design)** 的“博物馆风格”与“双语支持”。
5. 想自己跑起来，跟 **[快速开始](Getting-Started)** 走一遍；先读“首次体验路线”。
6. 对内容准确性有疑问时，直接看 **[史实准确性、内容来源与纠错流程](Accuracy-and-Sources)** 与 **[许可与局限](Licensing-and-Limitations)** 的“诚实限制”，再查 **[FAQ](FAQ)**。

### 路线 B：贡献者（翻译 / 纠史实 / 代码）

1. **[许可与局限](Licensing-and-Limitations)**：先确认你提交的内容以什么许可发布，什么算来源。
2. **[史实准确性、内容来源与纠错流程](Accuracy-and-Sources)**：弄清 AI 辅助写作与人工复核的边界、`disputed`/`important`/记忆点的真实覆盖，以及带来源纠错要准备什么。
3. **[数据与时间线](Data-and-Timeline)**：弄清 `IHistoryNode`、分片、overlay、关联两种来源。
4. **[开发与贡献](Development-and-Contributing)**：本地校验命令、代码规范、翻译规则、PR 清单。
5. **[架构说明](Architecture)**：改代码前理解加载链路、门禁阈值与放映机不变量。
6. 有具体疑问再查 **[FAQ](FAQ)**；所有贡献最终走 GitHub issue / PR。

### 路线 C：部署者 / 想 fork 成自己的图谱

1. **[Getting-Started](Getting-Started)**：环境、脚本与构建产物。
2. **[Deployment](Deployment)**：**先读“三种构建模式”**——平台默认模式不适合直接公开托管。
3. **[Deployment](Deployment)** 的“自定义主题与外观”或仓库的[自行修改教程](https://github.com/lxy0714/human-history-atlas/blob/main/docs/CUSTOMIZATION.zh-CN.md)：换主题、字体、底图、标题。
4. **[Architecture](Architecture)** 的“构建与测试工具链”与“不变量”：别把地图层叠上下文或放映机 portal 改回去。
5. **[许可与局限](Licensing-and-Limitations)**：Esri 瓦片、Google Fonts、Wikimedia 图片与 npm 依赖各有条款，公开或商用前自行核对。

---

## 七、许可证概览

本仓库采用**双许可**，因为代码与文章是两种不同作品：

| 对象 | 许可 | 要点 |
|---|---|---|
| **源代码**（应用代码、脚本、配置、数据加载/渲染等） | **[MIT](https://github.com/lxy0714/human-history-atlas/blob/main/LICENSE)** | 可自由使用、修改、分发、商用，保留版权与许可声明即可 |
| **历史文字内容**（`src/data/` 下正文、摘要、描述、术语、展览与随笔、所有语言的译文等） | **[CC BY-SA 4.0](https://github.com/lxy0714/human-history-atlas/blob/main/LICENSE-CONTENT)** | 必须署名、附许可链接、注明是否修改；衍生作品须沿用同一许可；允许商用 |
| **第三方素材** | 各自条款 | Esri 卫星瓦片、Google 托管字体、npm 依赖等不在上述两许可内；源码里还可见 CARTO/OSM 暗色底图与 Wikimedia Commons 图片 URL |

历史事实本身不受版权保护；受 CC BY-SA 保护的是本项目描述这些事实的**文字**。公开或商用部署前，请读[第三方素材声明](https://github.com/lxy0714/human-history-atlas/blob/main/docs/THIRD-PARTY-NOTICES.zh-CN.md)与本 Wiki 的 **[Licensing-and-Limitations](Licensing-and-Limitations)**。

---

## 八、诚实限制摘要

只列优点的介绍是营销。以下是仓库自己已经承认、以及本 Wiki 核对时发现的主要限制：

- **英文覆盖是“界面与元数据基本完整、长文远远没有”。** 节点标题、摘要、年份显示、时代/分类/文明名、帝国与首都名、27 张专题馆卡片都已英文化；但 763 个节点中只有 **15 个**有英文长文，其余 748 个在英文界面下回退中文，并显示明确提示。专题馆内部 27 个子应用、详情面板长文区、移动端底部 Tab 尚未逐个做英文态 DOM 实测。
- **内容库是 AI 辅助写作，未经同行评议，可能有错。** 它遵循主流史学共识，但不是任何参考书的转录、不是对维基百科的抓取、不是一手史料。请把它当学习辅助，**不要当可引用的权威**；论文、法律、新闻、课堂考评等场景请对照一手或学术来源。
- **已知系统性偏差：** 史前与青铜时代早段的年代不确定性被写成了单一年份；“中世纪”等欧洲分期被套用到全球；较新的考古修订可能未反映；争议处行文有时过于笃定；各文明深度不均（中国 270 个节点，大洋洲 15 个）。内容库中有 `disputed` 字段供记录争议，当前快照有 30 个节点带**非空**争议说明（另有 8 个节点该字段为空字符串）；详见 **[史实准确性、内容来源与纠错流程](Accuracy-and-Sources)**。
- **地图需要联网，不能离线。** Esri 卫星瓦片运行时拉取，仓库不打包瓦片，受 Esri 条款约束；离线 `file://` 单包模式也仍需网络才能看到地图。
- **没有后端、账号、评论、批注或跨设备同步。** 主题、语言、阅读位置、收藏等只存在当前浏览器；隐私模式或禁用存储时 `safeScopedStorage` 会降级为内存。
- **工程质量门禁很强，但覆盖仍有边界。** 测试与构建门禁覆盖数据完整性、i18n、关键组件、gzip 体积、2px 圆角等，抓不到视觉回归与全部历史准确性；“实测通过”的记录来自仓库作者，本 Wiki 编写时未重跑。
- **一个分片已接近体积上限。** `medieval-china-a` 文档记录为 109,334 字节 gzip，软上限 110,000，余量 666 字节（0.61%），需要拆分而不是抬阈值。
- **文档本身存在漂移。** 测试数、分片数、语料体量、英文元数据覆盖、地图标记数、部分未修缺陷的状态在各文档之间并不一致；本 Wiki 在相关页面逐一注明。

完整的来源、许可与限制请看 **[Licensing-and-Limitations](Licensing-and-Limitations)**，以及原始文档：[README.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/README.zh-CN.md)、[ABOUT.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/ABOUT.zh-CN.md)、[SOURCES-AND-INSPIRATION.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/SOURCES-AND-INSPIRATION.zh-CN.md)、[TRANSLATION-STATUS.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/TRANSLATION-STATUS.zh-CN.md)。
