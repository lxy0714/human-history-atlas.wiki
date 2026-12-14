# 专题馆全景参考：27 个策展专题

> **快照与口径：** 本页对照 `lxy0714/human-history-atlas` 提交 `82a6506` 的源码与数据静态写成，没有启动应用或逐页点测。27 个专题的 **id、名称、顺序、数量**均以 [`SpecialHall.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/SpecialHall.tsx) 的 `SPECIAL_TOPICS` 和对应子组件为准。仓库文档与源码偶有出入时，本页以当前数据为准并注明。

专题馆不是另一座网站，也不是 27 个独立路由。它是第四个主视图里的**一组跨时代策展与互动小应用**：有的让你按主题重读旧知识，有的提供检索、比较、图谱和计算工具，还有两处带积分、错题本、打卡与徽章的轻量游戏化设计。

---

## 一、先理解专题馆

### 1. 它在四种读法中的位置

| 读法 | 与专题馆的关系 |
|---|---|
| 时间轴 | 专题馆的许多卡片最终调用 `store.scrollToNode(id)`，带你回到时间轴并打开该节点详情；一些专题也直接读取全库节点索引 |
| 世界地图 | 专题馆不复制地图；唯一的直接跳转地图入口在「文明图鉴」的兴衰曲线/跳转按钮。地图上的帝国轮廓另由 `src/data/empires.ts` 提供，与馆内「帝国疆域」表是两套数据 |
| 百科列表 | 与专题馆共用同一份 `ALL_HISTORY_NODES_INDEX`、同一套详情/收藏/进度状态；当前未见专题组件直接调用 `setViewMode('list')` |
| 历史放映机 | 由顶栏（桌面）或「更多」菜单（移动）打开的全屏叠加层，不由任何专题卡片启动；它消费 `important` 节点与帝国轮廓数据，是独立于专题馆的第五种读法 |

四种视图和共享工具的完整说明见 [四种阅读方式](Four-Ways-to-Explore)；底层数据结构见 [数据与时间线](Data-and-Timeline)。

### 2. 入口与通用交互

- **入口：** 桌面端顶栏的视图导航（`lg` 及以上显示）或移动端底部 Tab 的「专题馆」；页面以卡片网格展示 `SPECIAL_TOPICS`。卡片语言随界面语言切换：每张卡都有 `titleEn` 与 `descriptionEn`。
- **卡片顺序：** 网格按 `SPECIAL_TOPICS` 数组顺序渲染并标注 `01`–`27`。数组里 12 项有 `featured: true` 字段，但当前渲染逻辑没有消费该字段，也没有“精选”分区。
- **进入与返回：** 点击卡片设置组件内部的 `activeTopic`，内容区用 `Suspense` 懒加载对应子模块；返回按钮写的是「返回专题馆」。专题状态不写入地址栏，也没有独立 URL。
- **我的收藏的特殊态：** 没有收藏时「我的收藏」卡片半透明且点击无效，卡面提示“暂无收藏，去详情面板添加吧”；有收藏时显示数量。
- **共享状态：** 收藏来自详情面板的星标（[`FavoritesList.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/FavoritesList.tsx)）；学习进度、错题本、最高分、成就和打卡存于当前浏览器（`safeScopedStorage`/`safeStorage` 封装），没有账号与云同步。
- **懒加载：** 28 个 `Lazy*` 导出集中在 [`lazyModules.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/lazyModules.ts)，经 `lazyWithRetry` 包装；进入具体专题时才请求相应 chunk。
- **馆底声明：** 卡片网格下方有「参考与来源」栏，列出 9 项通识性参考资料，并声明“部分年代采用史学界通行说法……节点内容为普及性介绍，学术研究请以专业文献为准”。这份底栏清单不是逐条引文，详见 [史实准确性、内容来源与纠错流程](Accuracy-and-Sources)。

---

## 二、27 个专题速查（按源码卡片顺序）

| # | 名称 | id | 英文卡名 | 形式 |
|---:|---|---|---|---|
| 01 | 我的收藏 | `favorites` | My Favorites | 个人工具 |
| 02 | 时间胶囊 | `timecapsule` | Time Capsule | 互动工具 |
| 03 | 科技发明 | `inventions` | Inventions | 内容策展＋筛选 |
| 04 | 关系图谱 | `relationship` | Relation Graph | 互动图谱 |
| 05 | 服饰演变 | `fashion` | Evolution of Dress | 内容策展 |
| 06 | 武器演变 | `weapon` | Evolution of Weapons | 内容策展 |
| 07 | 历史上的今天 | `onthisday` | On This Day | 日期查询 |
| 08 | 冷知识卡片墙 | `funfacts` | Curiosities Wall | 内容策展＋翻牌 |
| 09 | 名言典故库 | `quotes` | Quotes & Allusions | 内容检索 |
| 10 | 历史排行榜 | `rankings` | Historical Rankings | 数据可视化 |
| 11 | 纪年对照表 | `converter` | Calendar Converter | 换算工具 |
| 12 | 文明对比 | `compare` | Civilization Compare | 互动比较 |
| 13 | 历史因果链 | `causal-chains` | Causal Chains | 内容策展＋路径 |
| 14 | 师承与世系 | `lineage-hall` | Lineage & Succession | 内容策展＋谱系 |
| 15 | 历史六度空间 | `six-degrees` | Six Degrees of History | 图算法工具 |
| 16 | 历史测验 | `quiz` | History Quiz | 游戏化测验 |
| 17 | 文明日常 | `daily-life` | A Day in the Past | 内容策展 |
| 18 | 帝国疆域 | `empires` | Empire Territories | 数据比较 |
| 19 | 城市兴衰 | `city-history` | Rise & Fall of Cities | 内容策展 |
| 20 | 通信交通史 | `comm-transport` | Communication & Transport | 数据可视化 |
| 21 | 物种传播 | `species-spread` | Spread of Species | 内容策展 |
| 22 | 瘟疫史 | `plague` | History of Plague | 内容策展＋图表 |
| 23 | 法律史 | `legal` | History of Law | 内容策展 |
| 24 | 城市记忆 | `city-memory` | City Memory | 地理聚合 |
| 25 | 人物关系网 | `person-ego` | Person Ego Network | 互动图谱 |
| 26 | 史学堂 | `learning-hall` | Learning Hall | 学习系统 |
| 27 | 文明图鉴 | `civilization-atlas` | Civilization Atlas | 数据仪表盘 |

> 下表与详解为便于阅读，把 27 项按主题重新分成 7 组；**分组是 Wiki 的编辑编排，不是源码中的分类字段**。

---

## 三、分组详解

### A. 个人书房与时间切片（2 项）

#### 01. 我的收藏 `favorites` · 个人工具

- **一句话主题：** 把详情面板里点过星标的节点集中成可回访的阅读清单。
- **收录内容与玩法：** 读取 `favoriteIds`，显示已收藏数量；空态给出“在详情面板点击星标”的指引。有收藏时每张卡显示节点标题、文明徽标、时代、年份、两行摘要，点卡片会先返回专题馆再 `scrollToNode(id)`；右上角 X 按钮取消收藏。
- **适合怎么用：** 精读课、复习清单、做报告时暂存待查条目。它只是浏览器本地书签，不导出、不云同步。
- **源码依据：** [`specials/FavoritesList.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/FavoritesList.tsx)、[`useFavorites.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/lib/useFavorites.ts)。
- **静态注意：** 列表实际从 `HISTORY_NODES_INDEX`（235 项精选子集）过滤，而计数用 `favoriteIds.length`；若从其他入口收藏了子集之外的节点，是否出现需运行时验证。

#### 02. 时间胶囊 `timecapsule` · 互动工具

- **一句话主题：** 给定任意年份，看看那一刻世界上有哪些节点“同时存在”。
- **收录内容与玩法：** 年份范围 **前 3000—2026**，默认查看公元 1000 年。0–100 的非线性滑块把前 25% 映射到 −3000…−500，后 75% 映射到 −500…2026；配数字输入框与 ±100 年按钮。按 `getNodeTimeRange(n)` 的起止区间筛选 `year ∈ [start, end]`，按文明分组、组内按起始年排序；点条目调用 `scrollToNode`。顶部显示格式化年份、距今年数、所属时代，无结果时给提示。
- **适合怎么用：** 读某场战争、某个王朝或某位人物时随手切到同一年，做“世界在同时发生什么”的活动；比放映机更适合定格提问。
- **源码依据：** [`specials/TimeCapsule.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/TimeCapsule.tsx)；区间判断来自 [`HomePage/utils.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/utils.ts) 与 [`year-utils.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/year-utils.ts)。

### B. 物质文明四重奏：技术、衣、兵、行（4 项）

#### 03. 科技发明 `inventions` · 内容策展＋筛选

- **一句话主题：** 从用火到 AI 大模型的 20 项技术突破横轴。
- **收录内容与玩法：** 数据在 [`src/data/specials/inventions.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/specials/inventions.ts)（`INVENTION_NODES` 静态清点 **20 项**、6 个类别：能源 3、通信 4、交通 4、工具 3、生物医学 1、信息 5）。横向时间线节点上下交错；顶部类别按钮筛选；点节点展开详情卡，含年代、发明者/人群、文明、`impact` 影响句与说明。选中后若有映射，可点「在时间轴中查看」。
- **适合怎么用：** 科技史入门、课堂导入“哪一项影响最大”的排序讨论。可回跳的映射有 **11 项**：造纸术、活字印刷术、火药、指南针、蒸汽机、飞机、青霉素、电子计算机、互联网、智能手机、AI 大模型；其余 9 项只在专题内展示。
- **源码依据：** [`specials/InventionsTimeline.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/InventionsTimeline.tsx)、[`data/specials/inventions.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/specials/inventions.ts)。注意它是专题独立数据，不是从 763 节点自动派生。

#### 04. 服饰演变 `fashion` · 内容策展

- **一句话主题：** 中国与西方两条服饰序列的并置速览。
- **收录内容与玩法：** `FASHION_TIMELINE` 共 **15 条**：中国 **8** 段（先秦、秦汉、魏晋、隋唐、宋代、明代、清代、民国），西方 **7** 段（古希腊、古罗马、中世纪、文艺复兴、巴洛克/洛可可、19 世纪、现代）。两个标签页切换；横向滚动卡片，每项有时代标签、简化的 SVG 服饰轮廓、名称、描述和 `features` 前两项标签。
- **适合怎么用：** 历史服饰/物质文化入门，比较礼制、身体与面料观念；轮廓是示意图，不是考古复原图，不能用于形制鉴定。
- **源码依据：** [`specials/FashionTimeline.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/FashionTimeline.tsx)、`FASHION_TIMELINE` 位于 [`data/specials.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/specials.ts) 第 148 行起。

#### 05. 武器演变 `weapon` · 内容策展

- **一句话主题：** 九级战争技术阶梯，从打制石器到信息化战争。
- **收录内容与玩法：** `WEAPON_TIMELINE` 静态清点 **9 条**：打制石器、磨制石器·弓箭、青铜兵器、铁制兵器、骑士装备、热兵器初现、工业化武器、机械化战争、信息化武器。横向时间线，每条显示时代、约略年代、名称、说明与武器示例标签。没有筛选、答题或回跳，属于纯浏览卡片。
- **适合怎么用：** 军事技术史提纲、复习“技术—战术—社会”关系的提问起点；各时代年代是约数，别当精确年表。
- **源码依据：** [`specials/WeaponTimeline.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/WeaponTimeline.tsx)、`WEAPON_TIMELINE` 位于 [`data/specials.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/specials.ts) 第 180 行起。

#### 06. 通信交通史 `comm-transport` · 数据可视化

- **一句话主题：** 用两组速度条比较“信息传播”和“人体移动”的速度跃迁。
- **收录内容与玩法：** 两个标签页。信息传播页 **8 项**（步行驿使、罗马帝国驿道、蒙古急递铺、信鸽、电报、电话、无线电、互联网/光纤），自动采用**对数尺度**；交通页 **8 项**（步行、骑马、蒸汽火车、汽车、螺旋桨飞机、喷气客机、协和客机、国际空间站），采用**线性尺度**。每页先是速度条，再是逐项说明卡；尺度随标签页切换，没有单独的尺度开关。
- **适合怎么用：** 讨论“时空压缩”、技术加速度和数量级差异。速度、耗时与年代均为组件内嵌的科普性数值，没有逐项引注，本 Wiki 未独立核验，写论文前请另查来源。
- **源码依据：** [`specials/CommTransport.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/CommTransport.tsx)（`INFO_SPEED`、`TRANSPORT_SPEED` 为文件内局部常量）。

### C. 帝国、城市与横向比较（4 项）

#### 07. 帝国疆域 `empires` · 数据比较

- **一句话主题：** 把 23 个帝国的疆域、人口峰值、存续时长放在同一尺度上排序。
- **收录内容与玩法：** 数据是 [`src/data/empire-comparison.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/empire-comparison.ts) 的 `EMPIRE_DATA`，静态清点 **23 条**（卡片写“20+”）。三标签：疆域面积（万平方公里）、人口峰值（万人）、存续时长（年）；按当前指标降序重排，横条相对最大值，点任意条目可多选高亮并显示已选数量，可清除。页内注明“面积、人口数据来自学界估算，不同来源可能有差异”。
- **适合怎么用：** 比较帝国体量的课堂可视化、训练“峰值/口径/年代不可直接横比”的意识。它**不是**地图疆域图；地图用的 `EMPIRE_DATA` 同名混淆项 [`data/empires.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/empires.ts) 是另一份带示意多边形的 `EMPIRES` 数据。表中「阿拉伯帝国」与「阿拔斯哈里发」、「俄罗斯帝国」与「苏联」等并存，引用时须写清口径。
- **源码依据：** [`specials/EmpireComparison.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/EmpireComparison.tsx)、[`data/empire-comparison.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/empire-comparison.ts)。

#### 08. 城市兴衰 `city-history` · 内容策展

- **一句话主题：** 十座名城的“阶段—人口—地位—标志性事件”小传。
- **收录内容与玩法：** `CITY_HISTORIES` **10 座**：长安/西安、罗马、巴格达、君士坦丁堡/伊斯坦布尔、洛阳/开封（合一档案）、伦敦、巴黎、纽约、北京、开罗。下拉选城；每城有概览与分期卡片：长安档案 **7 期**，其余 9 座各 **6 期**；每期列时期、年代、约略人口、地位与事件列表。是浏览型时间线，没有接入 `store` 的节点跳转。
- **适合怎么用：** 城市史专题阅读、比较“都城—港口—工业城市”的兴衰条件。人口是约数且各期口径不一，不可直接当统计序列。
- **源码依据：** [`specials/CityRiseFall.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/CityRiseFall.tsx)、[`data/city-history.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/city-history.ts)。

#### 09. 城市记忆 `city-memory` · 地理聚合

- **一句话主题：** 按经纬度与半径，从全库“捞”出一座城相关的历史节点。
- **收录内容与玩法：** 组件内有 10 城局部表 `CITIES`：长安（西安）、洛阳、开封、北京、南京、罗马、君士坦丁堡（伊斯坦布尔）、巴格达、巴黎、伦敦。先用 Haversine 公式计算节点坐标到城市中心距离，落入各自半径（如西安 60 km、北京 60 km、洛阳/开封/南京 50 km、罗马/巴格达/伦敦 30 km、君士坦丁堡/巴黎 20 km）即入选；去重后按 `year` 排序。首页显示每城命中数，进入后展示时间线列表，点击调用 `scrollToNode` 打开节点。
- **适合怎么用：** 看一座城在长时段里被哪些事件、人物、文物“点亮”；做城市史取材。它和「城市兴衰」不是同一份列表：这里有南京、洛阳、开封、北京，没有纽约、开罗；且这是坐标半径检索，不是行政边界或史学上的“属于该城”。
- **源码依据：** [`specials/CityMemory.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/CityMemory.tsx)。

#### 10. 文明对比 `compare` · 互动比较

- **一句话主题：** 名为“文明对比”，实际可选**任意两个历史节点**做并排阅读。
- **收录内容与玩法：** 左 A、右 B 两个选择器：可按中英文标题/年份/摘要搜索，按时代、文明、类型（全部/朝代/人物/事件/神话/文物）筛选，且禁止左右选同一节点。3 个快捷预设：汉 vs 罗马、唐 vs 阿拉伯、明 vs 文艺复兴。选好后显示“同时期”“二者有关联”提示（基于起止启发式与 `hasAssociation`）、A/B 头卡、年代/文明/类型/摘要基本信息、专题标签；桌面左右并排加载两节点正文，移动端改成 A/B 标签切换看正文。也能从详情面板的对比入口带着左侧节点直接进入。
- **适合怎么用：** 比较两个政权、人物、事件或文物的时间位置与叙事重点；写比较题时先看结构再读正文。正文受双语覆盖限制，英文态可能一侧或两侧回退中文。
- **源码依据：** [`specials/CivilizationCompare.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/CivilizationCompare.tsx)；入口事件见 [`useHistoryStore.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/useHistoryStore.ts) `openCompare` 与 [`SpecialHall.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/SpecialHall.tsx) `NAVIGATE_SPECIAL_TOPIC` 监听。`data/specials.ts` 中另有静态 `COMPARISON_DATA`，但该已接线组件并未使用它。

### D. 专题史叙事（6 项）

#### 11. 历史因果链 `causal-chains` · 内容策展＋路径

- **一句话主题：** 16 条编辑好的“节点串＋过渡语”，演示历史事件如何前后相扣。
- **收录内容与玩法：** `CAUSAL_CHAINS` 是组件内局部常量，**16 条**：中国近代化之路、欧洲近代转型、大航海与全球化、世界大战链条、唐衰与五代乱局、罗马兴衰、佛教传播、轴心时代思想突破、四大发明西传链、罗马法传承链、资本主义兴起链、俄罗斯崛起链、中华民族融合链、科学革命链、殖民独立浪潮链、冷战兴衰链。先选卡片，再进入横向链：每个节点按钮显示年份、名称、文明，点按 `scrollToNode`；节点间箭头下写过渡标签（有些节点重复出现，配不同标签）。卡片只预览前 5 个圆点，更长时显示“+N”。
- **适合怎么用：** 写历史小论文的论证骨架、课堂因果讨论。它是**人工编排的解释路径**，不是从关系图算法推导的因果结论，也不是唯一因果解释。
- **源码依据：** [`specials/CausalChains.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/CausalChains.tsx)。

#### 12. 师承与世系 `lineage-hall` · 内容策展＋谱系

- **一句话主题：** 三组标签页、十条精选谱系，把人物、朝代/事件和观念传承串起来。
- **收录内容与玩法：** `LINEAGE_DATA` 共 **10 条**：思想师承 3（儒家道统、希腊哲学传承、道家传承）；帝王世系 4（唐皇室世系、清帝世系（盛清）、汉朝传承、明朝传承）；宗教传承 3（禅宗传承、基督教传承、伊斯兰哈里发世系）。每条是带关系标签的纵向节点列，显示头像首字、姓名/节点名与年份，节点按钮可回时间轴。
- **适合怎么用：** 思想史与宗教史的导览图。注意它是**精选节点链而非完整谱系**：例如「儒家道统」描述列出七位，实际只渲染孔子、孟子、王阳明三个节点；「唐皇室世系」「清帝世系」还混合朝代、事件或蒙古起源节点。别把连线当严格血缘或直接师承证明。
- **源码依据：** [`specials/LineageHall.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/LineageHall.tsx)。

#### 13. 历史六度空间 `six-degrees` · 图算法工具

- **一句话主题：** 在带类型的关系网络里用 BFS 找两个节点之间的最短关联链。
- **收录内容与玩法：** 两个可搜索节点选择器（排除另一侧已选节点），点按钮后调用 `findShortestPath(fromId, toId, 6)`：把 `RELATIONS` 建成无向邻接表，广度优先，最多 6 步；找到则编号列节点并显示每步关系标签/类型，点击节点 `scrollToNode`；找不到提示“6 步内未能连接”。有 5 个示例：孔子→苏格拉底、秦始皇→慈禧太后、牛顿→爱因斯坦、黑死病→工业革命、二战→唐朝。为了探索感，查询前有约 400 ms 的模拟延迟。
- **适合怎么用：** 训练“看似无关的历史如何被中间节点连接”的兴趣；也可用于检查知识网络结构。路径只保证**按现有 `RELATIONS` 类型边的最少步数**，不含 `relatedNodeIds` 的显式交叉引用，不代表历史因果强度；跨文明可能无结果。
- **边界细节：** 界面写“最多 6 步”，调用传 `maxSteps = 6`；但 BFS 的截断条件写作“出队路径长度 `> maxSteps` 才跳过”，按代码推演可能返回 7 条边形成的路径，实际上限需运行验证。
- **源码依据：** [`specials/SixDegrees.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/SixDegrees.tsx)、[`data/relations.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/relations.ts) 的 `findShortestPath`（约第 1445 行）。

#### 14. 文明日常 `daily-life` · 内容策展

- **一句话主题：** 以“如果你是一个……”的身份卡，看不同时代普通人的生活切面。
- **收录内容与玩法：** `DAILY_LIFE_SCENARIOS` 静态清点 **12 个身份情景、9 个时代标签**：唐朝 2（长安商人、均田制下农民）、北宋 1（东京市民）、古罗马 2（公民、奴隶）、古埃及 1、中世纪 2、明朝 1、工业革命 1、江户时代 1、古典期 1。先选时代，再选身份；显示背景导语和 9 个固定栏目：穿着打扮、饮食、居住、工作、社会地位、平均寿命、赋税、娱乐、教育，另有「命运风险」提示。
- **适合怎么用：** 换位思考的课堂写作提示、比较社会阶层与时代。“体验古人的一天”是卡片文案；实现上是静态信息卡，不是带选择分支、时间推进或结局的模拟游戏，也不跳转时间轴。寿命、税率等是概括性教学描述，引用前查断代与区域差异。
- **源码依据：** [`specials/DailyLife.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/DailyLife.tsx)、[`data/daily-life.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/daily-life.ts)。

#### 15. 物种传播 `species-spread` · 内容策展

- **一句话主题：** 用双向物种清单、疾病与奴隶贸易叙事、大事记讲哥伦布大交换。
- **收录内容与玩法：** 组件标题「作物与物种传播」。四个切换页签：从美洲传出（12 项，粮食、蔬菜、香辛料、工业原料、药物等）、传入美洲（11 项，粮作物、畜禽、蜜蜂等）、疾病与奴隶贸易（两张文字卡）、时间线（8 个事件，1492 起）。彩色示意卡与左右交替时间线均为静态阅读，没有节点回跳。
- **适合怎么用：** 全球史中“生物交换如何改变餐桌、人口与殖民”的导入。疾病死亡比例、被贩运人口等是组件内嵌估计值，未在界面给出脚注，应查专门研究再引用。
- **源码依据：** [`specials/SpeciesSpread.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/SpeciesSpread.tsx)（`FROM_AMERICA`、`TO_AMERICA`、`TIMELINE_EVENTS` 为局部常量）。

#### 16. 瘟疫史 `plague` · 内容策展＋图表

- **一句话主题：** 九次大流行/瘟疫概览、一个死亡人数对比条与一部公共卫生进步简史。
- **收录内容与玩法：** `PLAGUES` **9 条**：查士丁尼大瘟疫（541–542）、黑死病（1347–1351）、美洲传染病浩劫（1492–1600）、明末大瘟疫（1633–1644）、伦敦大瘟疫（1665–1666）、第三次鼠疫大流行（1855–1960）、1918 年大流感（1918–1920）、艾滋病大流行（1981 至今）、COVID-19（2019 至今）。三页签：时间线（逐条看年代、死亡显示、地区、病原、描述与影响）、死亡人数对比（横向条按 `deaths` 数值降序）、公共卫生进步（`PUBLIC_HEALTH_PROGRESS` **9 个**里程碑）。纯阅读，无回跳。
- **适合怎么用：** 疾病史与公共卫生史的概览、讨论“流行病如何改变社会”。**读图注意：** 对比条使用单一数值 `deaths`（单位：万），而页面同时显示区间式 `deathsDisplay`（如黑死病“约 7500 万– 2 亿”）；条形长度只是示意性粗略对比，不是统一口径的统计估计。
- **源码依据：** [`specials/PlagueHistory.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/PlagueHistory.tsx)。

#### 17. 法律史 `legal` · 内容策展

- **一句话主题：** 从汉谟拉比到现代民法典的 16 个法律里程碑。
- **收录内容与玩法：** `MILESTONES` **16 条**，按 `yearNum` 升序；可用全部、中国法系、西方法系、国际/世界四个按钮筛选。每条显示名称、年份、地区标签、说明和「历史意义」框；底部是中华法系与西方法系对照小结。是只读时间线，无节点回跳或收藏。
- **适合怎么用：** 法律史入门、比较两大法律传统。分组是简化教学口径：汉谟拉比、十二铜表法都归到 `western`（界面地区标签分别仍写两河流域、古罗马）；美国条目把 1776/1787 合并并以 1776 排序；对“最早/首次”等表述应核对具体史学界定。
- **源码依据：** [`specials/LegalHistory.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/LegalHistory.tsx)。

### E. 关系网络与数据透镜（4 项）

#### 18. 关系图谱 `relationship` · 互动图谱

- **一句话主题：** 一个入口装两套图：ECharts 的 763 节点全量关系网，以及三张手绘式人物/神祇关系 SVG 图。
- **收录内容与玩法：** 进入后默认「全量关系网」标签（`FullRelationGraph`）：节点取 `ALL_HISTORY_NODES_INDEX` 全部 763 个，文明着色、类型定形状、度数（平方根缩放 12–48）定大小；边取 `RELATIONS`（1374 条有向记录），按**无向节点对去重**后共 **664 对**，再按六种关系类型着色。可逐个开关关系类型；搜索节点设为 Ego 中心；单击节点切换 Ego（只留中心及邻居），**双击节点**打开详情；输入起点/终点高亮最短路径；可缩放/重置。第二个「人物关系子图」标签（`RelationshipGraph`）是另一套局部数据 `RELATIONSHIP_GRAPHS`：中国帝王世系 **33 节点**、中国神话神系 **22 节点**、希腊神话神族 **24 节点**；SVG 支持拖拽平移、滚轮/双指缩放、悬停看题注，带 `historyNodeId` 的节点点击可回时间轴。
- **适合怎么用：** 看枢纽、查“谁和谁有关系”、发现跨文明邻近性。全量图是密集关系网，标签只对高度数/高亮节点显示；全图各关系类型计数（有向记录）：地理关联 398、人物关系 380、因果脉络 232、时间关系 150、文化传承 136、同期对照 78。Ego 邻居只沿当前开启的关系类型计算。
- **源码依据：** [`specials/FullRelationGraph.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/FullRelationGraph.tsx)、[`specials/RelationshipGraph.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/RelationshipGraph.tsx)、`SPECIAL_TOPICS` 与 `RELATIONSHIP_GRAPHS` 见 [`SpecialHall.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/SpecialHall.tsx) 与 [`data/specials.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/specials.ts)。
- **口径备注：** 组件文件头注释仍写“739 节点 + 1450 边”，是旧口径；静态核对为 763 个索引节点、664 个去重类型对（1374 有向记录、452 个出现于类型边的端点）。全库未去重并集 2,396 对的口径见 [数据与时间线](Data-and-Timeline)。

#### 19. 人物关系网 `person-ego` · 互动图谱

- **一句话主题：** 以某个人物为中心，环形展开其直接与二度人物关系。
- **收录内容与玩法：** 首页可搜索历史人物（`type === 'person'` 或 id 以 `person-` 开头的中英文标题/摘要/年份）、7 个名人快捷入口（秦始皇、唐太宗、成吉思汗、苏格拉底、拿破仑、华盛顿、凯撒）及「随机一位」（只从至少 3 条 `person` 关系的节点中抽）。进入后只取 `RELATIONS` 中 `type === 'person'` 的边：一度是直接关系，开关「二度关系」再纳入“关系人的关系人”（二度端要求也是人物节点）；显示直接/二度人数，环形布局可缩放，点节点打开详情。页面注明关系稀疏时可转而看其他关联类型。
- **适合怎么用：** 比较同一人物的关系结构（君臣、师承、对手等，标签以数据为准）；它是由主关系网络动态计算的 Ego 网，不等于「关系图谱」里那三张静态专题子图。
- **源码依据：** [`specials/PersonEgoGraph.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/PersonEgoGraph.tsx)。注释提到的师承/君臣等是关系标签的语义范围；当前代码只用 `type === 'person'` 的关系子集。

#### 20. 文明图鉴 `civilization-atlas` · 数据仪表盘

- **一句话主题：** 用 ECharts 把全库 763 节点的时代、类型、文明、关系与枢纽画成八块统计分析。
- **收录内容与玩法：** 页头称基于 763 个节点与 `RELATION_STATS.totalPairs` 条关联（静态复算：类型对 664＋显式相关对 2,048−重叠 316＝**2,396**）。模块：① `StatsOverview` 总览卡；② `RiseFallChart` 文明兴衰曲线，可切「存续政权数」与「节点事件密度」，标出 11 个转折点，点击年份改时间范围、按钮跳地图；③ `EraDistributionChart` 时代分布，点柱回时间轴该时代；④ `CategoryPieChart` 实际画的是**节点类型环形图**（人物/事件/王朝/文物/神话等），点扇区尝试联动；⑤ `CivilizationBarChart` 各文明节点数，点条切换该文明筛选回时间轴；⑥ `CenturyDensityChart` 历史加速度/节点密度；⑦ `RelationTypeChart` 六种关系类型条数；⑧ `TopHubNodes` 按关系度数排的 Top 15，点击打开详情并回时间轴。顶部「如何看懂」说明可折叠。
- **适合怎么用：** 观察材料分布、叙事重心和网络枢纽，训练“数据口径意识”。**必须知道的限制：** 兴衰“存续政权数”并非真实起讫年，`estimateDynastyEnd` 用时代上限与默认跨度（如中世纪 250 年）估算，页面自己也标注“非学术精确，仅供趋势参考”；“节点事件密度”是把节点归到最近时间段并按 1/0.4/0.4 权重扩散，并非严格核密度；这些图反映的是**本内容库的收录结构**，不能直接当客观历史活动量。
- **源码依据：** [`specials/CivilizationAtlas.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/CivilizationAtlas.tsx)、[`specials/atlas/atlas-stats.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/atlas/atlas-stats.ts) 及各图表子组件、[`data/relations.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/relations.ts)。
- **静态注意：** 说明文字称“所有图表可点击”，但当前世纪密度图、关系类型图未接点击回调；`ATLAS_FILTER` 只有派发没有监听者，所以类型环形图切到时间轴后是否真正带上类型筛选，需以运行结果为准。

### F. 历史常识与趣味工具（5 项）

#### 21. 历史上的今天 `onthisday` · 日期查询

- **一句话主题：** 按浏览器当前月日回看历史事件；没收录就自动放宽到一周或当月。
- **收录内容与玩法：** 已接线的是 `TodayInHistory`，数据来自 [`data/month-day-events.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/month-day-events.ts) 的 `MONTH_DAY_EVENTS`：**57 个唯一的“节点 id → 公历月日”映射**（1 月 3 条、2 月 6 条、3 月 2 条、4 月 2 条、5 月 5 条、6 月 5 条、7 月 4 条、8 月 4 条、9 月 5 条、10 月 9 条、11 月 4 条、12 月 8 条）。默认今天；左右按钮 ±1 天，「今天」重置；点击事件打开详情。显示优先级：当天有收录 → 展示当天；否则展示 ±3 天邻域；再否则展示该月全部；并用黄色提示条说明放宽范围。页面底部写“全库收录 `MONTH_DAY_TOTAL` 条精确日期”。
- **适合怎么用：** 每日一读、课前“历史上的今天”值日分享。卡片写“130+精确日期事件”，与当前已接线的 **57** 条不符；`data/specials.ts` 另有旧的 `ON_THIS_DAY_EVENTS`（31 条）和未接线的 `OnThisDay.tsx`，当前的 `SpecialHall` 并不使用它们。映射注释还标出部分日期是“近似/约”；±3 天邻域用固定公元 2000 年日期算差值，跨年边界（12 月末/1 月初）不会把另一年的月初计入邻域，需留意。
- **源码依据：** [`specials/TodayInHistory.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/TodayInHistory.tsx)、[`data/month-day-events.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/month-day-events.ts)；旧实现见 [`specials/OnThisDay.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/OnThisDay.tsx)。

#### 22. 冷知识卡片墙 `funfacts` · 内容策展＋翻牌

- **一句话主题：** 32 张可翻面的历史冷知识卡片，点击翻牌看“为什么”。
- **收录内容与玩法：** `FUN_FACTS` 静态清点 **32 条**，每条有 `question`、`answer`、`category`、`civilization`。卡片正面是问题与分类，点击后绕 Y 轴翻面显示答案；「打乱重排」用 Fisher–Yates 洗牌并清空已翻状态。顶部分类按钮固定为：全部、人物、政治、军事、文化、科技、生活、经济、地理。
- **适合怎么用：** 破冰、课前五分钟、纠正刻板印象的话题引子。注意回答里也有具体数字与“据说”，并未附出处；卡片写“30+”是概数，实际 32。数据实际共有 18 种标签，而固定筛选只覆盖其中 8 类；城市、文物、古生物、艺术、医学、交通、体育、风俗、社会、考古等标签只能在「全部」里遇到。少部分答案本身带有“网络说法/学界估算不一”的措辞（例如 `ff1`），这正说明需要进一步核对。
- **源码依据：** [`specials/FunFacts.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/FunFacts.tsx)、`FUN_FACTS` 位于 [`data/specials.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/specials.ts) 第 246 行起。

#### 23. 名言典故库 `quotes` · 内容检索

- **一句话主题：** 50 条中外名言与成语典故，带作者、出处和背景解说。
- **收录内容与玩法：** `QUOTES` **50 条**：中国名言 **20**、西方名言 **15**、成语典故 **15**。页签为全部/中国名言/西方名言/成语典故；搜索框 200 ms 防抖后按正文、作者、出处子串匹配（不搜背景解说）。每条用 `blockquote` 展示引文、作者、出处、分类徽标与背景解释。数据里部分条目本身就注明归属可疑/转述（如“我不同意你说的话……”标为霍尔转述），并非每条都是可直接引用的原典。
- **适合怎么用：** 作文素材、演讲引语、思想史兴趣入口。界面只展示 `source` 字段文本，没有到原典的链接；正式引用前要核对作者、版本、上下文与译文。
- **源码依据：** [`specials/Quotes.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/Quotes.tsx)、`QUOTES` 位于 [`data/specials.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/specials.ts) 第 291 行起。

#### 24. 历史排行榜 `rankings` · 数据可视化

- **一句话主题：** 四张内置历史估算榜单，用条形长度比大小。
- **收录内容与玩法：** `RANKINGS` **4 类 × 10 条**：疆域最大的帝国（万平方公里）、在位最久的君主（年）、人口最多的帝国（亿人）、国祚最长的王朝（年）。四标签切换；每行显示数据里给定的 `rank`、名称、数值、单位、文明与相对最大值条长。页底说明“因史料与研究方法不同而存在差异……为学界较通行估计值，仅供参考”。
- **适合怎么用：** 建立“谁大、谁久”的直觉，再讨论估算为何不可靠。**数据质量提醒：** 榜单的 `rank` 字段与数值并不总按顺序排列——例如“在位最久”中神武天皇值 75 标为第 7、乾隆 60 标为第 6；“人口最多”中宋朝 1.2 亿标为第 3、蒙古帝国 1.1 亿标为第 2；单位里还混有“传说”“含殖民地”等口径。它与「帝国疆域」表对明朝人口的口径也不同（此处 0.9 亿，那里峰值 1.6 亿）。请把它当教学化估算榜，不要作为权威排名引用。
- **源码依据：** [`specials/Rankings.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/Rankings.tsx)、`RANKINGS` 位于 [`data/specials.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/specials.ts) 第 367 行起。

#### 25. 纪年对照表 `converter` · 换算工具

- **一句话主题：** 输入一个公元年份，并排出公元、干支生肖、中国朝代年号、伊斯兰历、佛历、罗马建城纪年。
- **收录内容与玩法：** 默认公元 2025；数字输入允许 −3000…3000，滑块 −2000…2100，另有 7 个快捷年（秦统一 −221、公元元年 0、唐建立 618、蒙古建国 1206、哥伦布 1492、新中国 1949、“今年”2025）。输出六套结果，并有生肖/干支圆环与天干地支徽章。`getGanZhi` 对公元前做了无公元 0 年的 +1 调整；`getIslamicYear` 用线性近似并明确加“约”；中国年号通过 30 条 `CHINESE_ERA_NAMES` 查表，查不到时回退到朝代名；佛历为公元 +544，罗马 AUC 为公元 +753。
- **适合怎么用：** 理解多种纪年体系、课堂换算练习。它是**教学用简化换算**，不是历法研究工具：不同历法新年位置不同，仅凭公历年份不能精确互转；干支/生肖对公元前及公元元年附近也要谨慎。快捷按钮中的“今年”固定为 2025，不是动态当前年。
- **源码依据：** [`specials/EraConverter.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/EraConverter.tsx)、`data/specials.ts` 第 571–676 行的函数与年号表。

### G. 学习、测验与游戏化激励（2 项）

#### 26. 史学堂 `learning-hall` · 学习系统

- **一句话主题：** 一个专题里的三合一学习后台：10 条路径＋169 条术语的词典＋徽章/打卡/错题统计。
- **收录内容与玩法：** 内部有 `home / paths / path-detail / glossary / achievements` 五个视图。首页顶部是学习总览：已读节点（全库 763 为分母）、已掌握节点、已完成路径、路径总进度，并有带确认对话框的「重置进度」。入口三张卡：学习路径、术语词典、学习成就。
  - **学习路径：** `LEARNING_PATHS` **10 条**、共 **71 章**、**373 次节点引用**，去重后覆盖 **197 个**不同节点（详见下表）。路径列表显示进度条；进入 `PathDetail` 章节纵向排列，点节点打开详情、记“已读”并把该节点记入路径完成/切换“已掌握”；有上一章/下一章和章节快捷切换；节点卡会预览 `NODE_KEY_POINTS` 第一条。
  - **术语词典：** `GLOSSARY_TERMS` **169 条**、6 类：制度 40、经济 34、思想宗教 27、地理 24、社会 22、军事 22。搜索匹配术语/别称/释义（不按分类组外模糊拼音），可按分类筛选；全部模式按类分组，点词条弹出 Dialog，显示别名、释义、相关节点按钮，可 `openDetail` 回查。
  - **成就面板：** `ACHIEVEMENTS` **14 枚**徽章，分阅读探索、学习路径、测验挑战、打卡坚持、探索发现、收藏等类别；条件包括打开首个节点、掌握 10/100 节点、已读 300、通读全部、完成 1/5 条路径、完成测验/满分、完成 10 道简答题、连续打卡 7/30 天、收藏 10 节点等；另有当前连续打卡天数、累计打卡天数、学习进度、按题型/类别错题统计与可点击“练这类错题”的入口。
- **适合怎么用：** 唯一适合“按计划系统学”的专题：先选入门路径按章节读，再用术语词典扫清概念，最后用测验查漏。进度、最高分、错题与打卡均只在本机浏览器，换设备不互通；“重置进度”清空已读/掌握/路径进度。
- **源码依据：** [`specials/LearningHall.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/LearningHall.tsx)、[`PathDetail.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/PathDetail.tsx)、[`GlossaryView.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/GlossaryView.tsx)、[`AchievementPanel.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/AchievementPanel.tsx)、[`learning-paths.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/learning-paths.ts)、[`glossary.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/glossary.ts)、[`key-points.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/key-points.ts)、[`achievements.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/achievements.ts)、[`useLearningProgress.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/useLearningProgress.ts)、[`useAchievements.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/useAchievements.ts)。

| 路径 id | 名称 | 难度 | 标注时长（分钟） | 章数 | 节点引用次数 |
|---|---|---|---:|---:|---:|
| `china-general` | 中华文明通史 | 入门 | 60 | 8 | 65 |
| `world-general` | 世界文明通史 | 入门 | 65 | 8 | 89 |
| `ideas-history` | 改变世界的思想 | 进阶 | 45 | 7 | 31 |
| `empires-rise-fall` | 帝国兴衰录 | 进阶 | 50 | 8 | 30 |
| `tech-inventions` | 科技发明史 | 入门 | 40 | 6 | 22 |
| `war-shaped-world` | 战争如何塑造世界 | 进阶 | 48 | 7 | 22 |
| `globalization` | 大航海与全球化 | 入门 | 42 | 6 | 17 |
| `economy-trade` | 经济与贸易史 | 进阶 | 44 | 8 | 20 |
| `religion-myth` | 宗教与神话 | 入门 | 40 | 7 | 31 |
| `great-figures` | 伟大人物群像 | 入门 | 55 | 6 | 46 |
| **合计** | **10 条** | — | — | **71** | **373 次 / 197 个唯一节点** |

> 节点引用次数由 Wiki 静态统计章节 `nodeIds` 得到，含跨路径/章节重复引用；所以首页写“373 个节点记忆要点”与“唯一节点 197 个”并不矛盾，但引用时要说清口径。`estimatedHours` 不是原始数据，是导出时由 `durationMin` 四舍五入估算。

#### 27. 历史测验 `quiz` · 游戏化测验

- **一句话主题：** 161 道选择题＋40 道简答题，带错题本、分类练习、最高分和成就反馈。
- **收录内容与玩法：** 顶部切换「选择题（161题）」与「简答题（40题）」。
  - **选择题**（[`data/quiz.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/quiz.ts)）：实际静态清点 **161 题**，每题 4 个选项、答案索引、解析；7 个主题：中国历史 42、世界历史 45、神话文化 10、军事战争 19、科技文明 13、历史术语 20、因果链条 12。出题模式三种：混合随机、按分类出题、只做错题；每局随机抽最多 **10 题**，答对 +10 分（满分 100），答后即看解析；答错进错题本，答对则移出；分类最高分和错题本持久化，错题本可逐条移除或清空。
  - **简答题**（[`data/quiz-short-answer.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/quiz-short-answer.ts)）：静态清点 **40 题**（中国 16、世界 16、科技 8；类型声明含军事但当前数据无该分类）。每题含参考答案、可接受关键词、关联节点、解析；每局 **10 题**，输入答案经大小写/空白/标点/全半角归一后进行**子串关键词匹配**，并允许自评兜底：自动判错后可说“我答对了”改判正确；自动判对后也可“其实答错了”改判错误。得分按每题 10 分显示。答错进简答错题本，可分类/时代筛选，错题轮次不计分类/时代筛选。
- **适合怎么用：** 读完路径或某个专题后的自测。题目与解析同样是内容库的一部分，没有逐题文献出处；“关键词命中”只表示答到了词，不等于阅卷式理解了概念；最高分/成就为自娱自乐的学习反馈，不是正式考评。
- **源码依据：** [`specials/HistoryQuiz.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/HistoryQuiz.tsx)、[`ShortAnswerQuiz.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/specials/ShortAnswerQuiz.tsx)、[`data/quiz.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/quiz.ts)、[`data/quiz-short-answer.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/quiz-short-answer.ts)。
- **静态注意：** ① `quiz.ts` 文件头注释还写“80 道单选题”，现数据为 161 题，界面卡面与题库长度是对的；② 选择题的 `year?` 与 `relatedNodeId?` 只在类型接口里出现，当前 161 条数据都未填，所以界面虽有时代筛选（代码保留无年份题）实际不会筛掉题目，解析也不会出现时间轴回链；简答题 40 题均填了 `eraId` 与 `relatedNodeId`；③ 简答测验把错题写到 `history-short-answer-wrong`，而成就面板读取的是 `history-short-answer-wrong-questions`，两处键名不一致，成就页的简答题错题统计可能漏计，需实测确认。

---

## 四、按兴趣选专题

| 你现在的目的 | 优先打开 | 建议路线 |
|---|---|---|
| 第一次来，不想被信息量吓到 | 冷知识卡片墙、名言典故库、历史上的今天 | 翻几张牌 → 挑一条名言 → 看今天有没有事件；有兴趣再回时间轴 |
| 学生期末复习、搭知识框架 | 史学堂、历史测验、纪年对照表 | 选一条入门路径 → 按章读并标记掌握 → 做选择题/简答题 → 查漏 |
| 军事迷、帝国控 | 帝国疆域、历史排行榜、武器演变、历史因果链 | 先看体量对比 → 读技术阶梯 → 沿「世界大战链条/罗马兴衰」追因果 |
| 爱看城市与普通人的日常 | 城市兴衰、城市记忆、文明日常、法律史、瘟疫史 | 先读一座城的传记 → 到「城市记忆」看它被哪些节点命中 → 换一个身份读日常 |
| 关心全球史、交流与物种 | 物种传播、通信交通史、瘟疫史、文明对比、科技发明 | 用物种双向清单建立交换图景 → 用速度条看近代跃迁 → 比较两个同期节点 |
| 喜欢关系网、图和数据 | 关系图谱、历史六度空间、人物关系网、文明图鉴 | 先在 ECharts 全量图找枢纽 → 试一条六度路径 → 用人物 Ego 图下钻 → 最后看统计口径 |
| 写作、做视频、找选题灵感 | 历史因果链、师承与世系、名言典故库、文明图鉴、文明对比 | 用因果链搭提纲 → 用世系补人物 → 用图鉴找反常数据（同时记得回查来源） |
| 教师备课、课堂活动 | 时间胶囊、文明日常、文明对比、文明图鉴、历史测验 | 用时间胶囊做“同一年世界在发生什么”活动 → 身份卡写作 → 展示数据时讲清估算口径 |

---

## 五、内容策展、互动应用与游戏化：一张对照表

| 类型 | 专题 | 你要知道的边界 |
|---|---|---|
| **以内容策展为主**（读、看、少量筛选） | 科技发明、服饰演变、武器演变、通信交通史、文明日常、物种传播、瘟疫史、法律史、城市兴衰、历史因果链、师承与世系、名言典故库、冷知识卡片墙、历史排行榜 | 文字/数值多为组件或独立数据文件内嵌；互动多为翻页/筛选/切换，不产出个人数据；引用前另查来源 |
| **互动探索工具**（输入、比较、检索、图算法、可视化） | 我的收藏、时间胶囊、纪年对照表、文明对比、关系图谱、历史六度空间、人物关系网、城市记忆、帝国疆域、文明图鉴 | 输出由当前数据与算法实时计算；但输入数据、估算规则、关系边定义决定结果，需理解口径 |
| **游戏化/学习系统**（积分、错题本、进度、打卡、徽章） | 历史测验、史学堂 | 有回合、得分、最高分、错题本、已读/掌握、打卡连续天数、14 枚徽章；均本地存储，不是正式考试，也不是云同步学习平台 |

---

## 六、专题馆与四种读法/放映机的联动

| 联动方向 | 具体机制 | 代表专题 |
|---|---|---|
| 专题 → 时间轴＋节点详情 | 调 `store.scrollToNode(nodeId)`，切回时间轴并打开该节点详情 | 时间胶囊、我的收藏、科技发明（11 项）、历史因果链、师承与世系、历史六度空间、城市记忆、文明图鉴（枢纽节点） |
| 详情/图谱 → 打开节点详情 | 直接调 `store.openDetail(node)`，可叠加在专题上 | 术语词典的相关节点、人物关系网的节点点击、关系图谱双击节点 |
| 详情 → 专题馆 | 详情面板的对比入口通过 `openCompare` 设置左侧节点，以 `NAVIGATE_SPECIAL_TOPIC` 事件令专题馆直接打开 `compare` | 文明对比 |
| 专题 → 筛选后的时间轴 | `setViewMode('timeline')`＋设置时代/时间范围/文明或类型筛选，随后请求关闭专题馆 | 文明图鉴的时代柱、文明条、类型扇区 |
| 专题 → 地图 | `setViewMode('map')`、`setTimeRange([year−100, year+100])`，随后请求关闭专题馆 | 文明图鉴的跳转地图按钮 |
| 专题内部弹层与状态 | 术语词典用 Radix `Dialog`；学习进度重置用 `AlertDialog`；图表、图谱与测验各自持有局部状态 | 史学堂、文明图鉴等 |
| 使用放映机 | 没有专题内直接启动按钮；由顶栏（`md+`）或移动端「更多」菜单打开，共享 `important` 事件流与帝国/路线/节点图层数据 | — |

> 放映机本身见 [四种阅读方式](Four-Ways-to-Explore)。由于所有专题在同一个 `SpecialHall` 组件里切换，专题内部状态（例如已进入哪一个子页）默认不持久化；跨专题离开再回来通常会回到卡片墙，是否保留学习进度等由各数据存储决定。

---

## 七、双语、数据覆盖与静态核对备忘

- **卡片层：** `SPECIAL_TOPICS` 27 项的 `titleEn`、`descriptionEn` 已全部提供（README 与翻译进度称 27/27）。本页的“英文卡名”即来自这些字段。
- **内部层：** 只保证卡片双语，不等于每个子应用完整双语。静态查看 `specials/` 下的 33 个实质组件，有 14 个没有引入 `useI18n`（如文明图鉴、通信交通史、服饰演变、武器演变、文明日常、瘟疫史、法律史、历史测验、简答题、名言、排行榜、纪年对照表、冷知识与物种传播）；即便引入 `useI18n` 的组件，也仍有写死的中文标签。翻译进度文档明确说 27 个子应用未逐个做英文态 DOM 实测。
- **主体语料与专题独立数据：** 763 节点是主图谱；科技发明 20、帝国比较 23、瘟疫 9、内置姓名/年代等各自是独立数据，不保证与主节点逐项对齐。引用“历史事实”前请看 [史实准确性、内容来源与纠错流程](Accuracy-and-Sources)。
- **日期与可点击性：** 专题内“约”“左右”很多；可回跳的按钮只覆盖部分条目（如发明 11/20），并不表示其他发明没有史实依据或不在主图谱中，只是此组件未提供跳转映射。
- **已发现的说明漂移：** 「历史上的今天」卡面 130+ vs 实际 57；「历史排行榜」名次与数值多处不一致、跨专题人口估计不一致；「历史测验」文件头 80 vs 实测 161，时代筛选与解析回链字段暂空；「文明图鉴」全图可点与筛选事件接线不完整；全量关系图注释旧作 739 节点/1450 边。这里记录的是**源码静态核对结果**，不是运行截图或缺陷报告结论。

---

## 八、继续阅读

- 想看四种视图的日常用法与快捷键：[四种阅读方式](Four-Ways-to-Explore)
- 想自己跑起来或重新清点：[快速开始](Getting-Started)、[数据与时间线](Data-and-Timeline)
- 想贡献一个专题或修数据：[开发与贡献](Development-and-Contributing)
- 核对准确性、来源与引用条件：[史实准确性、内容来源与纠错流程](Accuracy-and-Sources)、[许可与局限](Licensing-and-Limitations)
