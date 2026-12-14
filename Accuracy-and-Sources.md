# 史实准确性、内容来源与纠错流程

> **先说实话：** 人类文明时间地图的历史文字是 **AI 辅助写作**，不是权威参考书，也没有经过同行评议。它适合作为学习辅助、兴趣入口和线索地图；写论文、做出版、新闻、法律文书或课堂正式考评时，请回到一手史料与经同行评议的学术研究。
>
> **本页口径：** 以下“仓库文档”指 README、ABOUT、SOURCES-AND-INSPIRATION、CHANGELOG、LICENSE-CONTENT、CONTRIBUTING 等文件的作者自述；**“静态核对”** 指 Wiki 编写时直接读取提交 `82a6506` 的源码与数据重新清点。**本 Wiki 没有运行测试、构建或部署，更没有做学术验证，也没有逐条对照史料核查 763 个节点。**

---

## 一、先记住五件事

1. **生产方式：** 语料由大语言模型生成，作者组织进带类型的 schema 并做了部分人工复核；选材、侧重、措辞和哪些节点值得写长文含机器决策。
2. **不是这些：** 不是任何单一参考书的转录/节选/翻译/改写，不是维基百科等百科的抓取，不是一手史料，不是同行评议成果。
3. **没有逐节点来源：** `IHistoryNode` 与生成的索引都**没有** `sources`/`references`/`lastVerified` 字段；界面里的“参考与来源”是通识性清单，不是每条主张的脚注，也不是查证记录。
4. **有质量标记，但覆盖率有限：** `disputed` 有非空文本的只有 **30 / 763** 个节点；`important` 是编辑权重，不是真实性评分；`keyPoints` 是记忆辅助，不是已核事实标签。
5. **可以纠错：** 优先用仓库的「史实纠错」issue 模板，附节点 id、原文、拟改文字、可靠来源及该来源为何权威；不要把另一部百科或另一个 AI 当来源。详见本页第七节。

---

## 二、内容是怎么生产出来的

### 1. 仓库文档的原话与边界

| 问题 | 仓库文档的说明 | 依据 |
|---|---|---|
| 谁写的？ | 文字由大语言模型生成，依据既有主流史学共识，再由项目作者组织进带类型的 schema；项目本身是与 AI 编码智能体长期迭代的作品，开发计划累计 38 个跟踪项 | [SOURCES-AND-INSPIRATION.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/SOURCES-AND-INSPIRATION.zh-CN.md)、[ABOUT.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/ABOUT.zh-CN.md) |
| 人做了什么？ | 框架、取舍、字段契约、编辑决策与部分复核；**“只经过部分人工复核”**、**“没有人把全部内容逐条对着史料读过”** | SOURCES-AND-INSPIRATION、[LICENSE-CONTENT](https://github.com/lxy0714/human-history-atlas/blob/main/LICENSE-CONTENT) |
| 参考了什么书？ | 模型知识来自训练数据中体现的通行史学共识，表现为与通史综述、标准分期、主流考古测年、中国通行朝代纪年等一致；文档明确说**这不是参考书目**，宣称查阅过具体著作反而“不诚实” | SOURCES-AND-INSPIRATION 第二节 |
| 是从别处搬的吗？ | 不是任何书的数字化/转录/抓取，也不是百科或 AI 输出；翻译同样机器生成、复核状态相同 | SOURCES-AND-INSPIRATION 第一节 |
| 有同行评议吗？ | 没有；事实错误、归属错误、侧重偏差和遗漏都可能存在，错误可能出现在任何节点 | SOURCES-AND-INSPIRATION、LICENSE-CONTENT、[README.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/README.zh-CN.md) |
| 许可对准确性的态度 | CC BY-SA 只授予文字权利，**不保证准确性**；明确要求不要在 academic、legal、journalistic、educational-assessment 场景把它当权威引用 | [LICENSE-CONTENT](https://github.com/lxy0714/human-history-atlas/blob/main/LICENSE-CONTENT) |

### 2. 写作与工程流程（文档自述）

- **AI 辅助写作 → 类型化数据。** 所有内容以 TypeScript 随工程发布；`src/data/history.ts` 保存节点定义，`src/data/bodies/shards/*.ts` 保存长文分片；`src/data/history-index.ts` 是自动生成的索引。SOURCES 称之为“内容即代码”：每处修正都是可评审 diff、每条关联过类型检查。这是**可审计性的工程优势**，并不等于内容已经过学术审稿。
- **作者明确认领的人为编辑决策：** 从最初偏重某些文明改为十个文明，并在开发中专门扩充非洲、中亚、美洲、大洋洲；强制每个节点有长文、无占位词条；找出 76 个孤立节点并补齐关联；`important` 是“什么配进一部 300 万年概览”的编辑判断；博物馆式视觉、不用 emoji 和“游戏化彩带”。这些是人的选择，也公开承认可争论。
- **生成与翻译流程。** 数据格式文档说明 `history-index.ts` 由 `scripts/generate-body-shards.mts` 自动生成，不应手改；长文分片通过 `shardKey` 定位；英文覆盖是 overlay（已译部分才登记），未译处显式回退中文并提示。翻译同样由机器生成、只部分人工复核，贡献指南要求贡献者提交经过复核的内容而非整片机翻。
- **更新日志的定位。** CHANGELOG 把内容扩充、去重、补关联、修正年份显示等都当工程变更记录，并继续承认 AI 内容可能出错；它记录的是开发轨迹，不是内容已被学术验证的证明。

### 3. 哪些内容属于“主语料”，哪些是独立专题数据

| 层 | 位置举例 | 与本页准确性的关系 |
|---|---|---|
| 主节点索引 | `src/data/history-index.ts` 的 `ALL_HISTORY_NODES_INDEX`（763 条） | 若节点带 `disputed`，详情面板会展示“学界争议”警示；神话节点即使无 `disputed` 也会显示“神话传说，非历史记载”的警示 |
| 主节点长文 | `src/data/bodies/shards/*.ts`（当前静态 22 个文件、按汉字计 810,738 字） | AI 辅助生成的主体叙事；中文完整，英文只覆盖 15 个节点 |
| 英文/元数据 overlay | `src/data/i18n/en-node-meta.ts`、`src/data/bodies/en/shards/` | 元数据当前静态核对 763 个标题/摘要均有条目；英文长文只有 15 个节点；翻译不是史实再核校 |
| 结构化专题数据 | `src/data/empires.ts`、`empire-comparison.ts`、`city-history.ts`、`daily-life.ts`、`learning-paths.ts`、`glossary.ts`、`quiz.ts`、`quiz-short-answer.ts`、`achievements.ts` 等 | 独立于 `IHistoryNode`，有自己的形状与测试；其中不少是估算、简化教学口径或类似 AI 辅助生成的文字 |
| 组件内嵌文字/数值 | 瘟疫史 `PLAGUES`、物种传播 `FROM_AMERICA`/`TO_AMERICA`、通信交通速度表、法律史 `MILESTONES`、因果链、排行榜 `RANKINGS` 等 | 直接写在 TSX/常量里，界面通常不附单条出处；其准确性、口径一致性需要单独审视（见第五节） |

> 所以“这个项目有 `disputed` 字段”不等于所有内容都标了不确定性；它只覆盖主节点中的 30 条非空文本。专题内嵌文字、测验解析、名言背景等未必走同一标记机制。

---

## 三、来源披露、引用与责任

### 1. 界面上的“参考与来源”长什么样

专题馆卡片网格下方有一块由 [`SpecialHall.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/SpecialHall.tsx) 渲染的「参考与来源」栏，列出九项通识性资料（依源码）：《全球通史》（斯塔夫里阿诺斯）、《史记》（司马迁）、《资治通鉴》（司马光）、剑桥中国史 / 剑桥世界史、各文明正史记载、维基百科（多语言版）、UNESCO 世界遗产名录、Britannica 大英百科、主要考古发现公开报告。下方声明：部分年代采用通行说法，不同史料与研究文献可能有差异；节点内容为普及性介绍，学术研究请以专业文献为准。

**怎样正确理解这份清单：**

- 它是产品层面的**一般性参考与免责声明**，不是逐节点的脚注系统；点击任何节点不会看到“本句出自某书某页”。
- SOURCES 文档明确说，这些只是内容与通行综述“一致”的方向描述，并非具体撰写/核对时查阅过的书目；不要把界面列出的书名当作已核实的引用来源写进自己的参考文献。
- 项目唯一较具体的出处字段散见于独立数据：例如名言条目的 `source`、历史事件映射注释、Wikimedia 图片的“图片来源：Wikimedia Commons”标注。它们仍不等于针对该条史的完整考证；图库素材的版权还需按单图核对（见 [许可与局限](Licensing-and-Limitations)）。

### 2. 谁负核查责任？

- **作者已在文档与许可中明确拒绝权威性担保。** 内容按“现状”提供，不保证准确、完整或适合特定用途；并特别点名学术、法律、新闻、教育考评不要直接引用。
- **读者/复用者是最后一道核查。** 如果你要把其中一句写进作业、论文、视频脚本、教案、出版物或法律/新闻文本，责任在你去对照一手文献、考古报告、机构出版物或经同行评议的二手研究，而不是把“博物馆风格、测试很多、界面精美”误当史料可信度。
- **翻译者/贡献者也不能把错误洗白。** 贡献指南要求“翻译时不要增删史实信息”；译到一半发现史实错误应另开 issue，而不是顺手改写或沿用未核内容冒充已验证。

---

## 四、数据质量字段与机制（以当前 schema 与数据为准）

### 1. 与质量相关的真实字段

`IHistoryNode` 定义见 [`src/data/history.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/history.ts) 第 38–55 行；生成的索引在 [`src/data/history-index.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/history-index.ts)。静态检查 `ALL_HISTORY_NODES_INDEX` 的 763 条记录，实际出现的键如下（无 `sources`、`references`、`url`、`confidence`、`lastVerified`）：

| 字段 | 出现情况（静态核对） | 质量含义与限制 |
|---|---|---|
| `year` | 763/763，单个整数；负数为公元前 | 仅一个排序用年份，不能表达区间、起止或误差范围 |
| `yearDisplay` | 763/763，人类可读字符串 | 可含“约”“前”“传说时代”“约前2,700年”等；它提醒近似性，但底层仍被压成单一年份参与排序 |
| `disputed` | 38 条有这个键，其中 **30 条非空**、8 条为空字符串 | 可选的自由文本“学术争议说明”；只有非空才触发详情警示；没有结构化争议类型、立场或置信度 |
| `important` | `true` **576** 条、`false` 15 条、未出现 172 条 | 编辑重要性/放映机筛选，不是准确性或共识度；缺失按假处理 |
| `keyPoints`（节点内联） | 仅 **8** 条，全部是神话节点、各 4 条 | 核心记忆点候选；另见下面单独的 `NODE_KEY_POINTS` 外部映射 |
| `summary` / `categories` / `type` / `eraId` / `civilization` | 763/763；`type` 实际分布 event 377、person 169、dynasty 128、artifact 54、myth 35 | 编辑分类、检索与显示用，不是证据等级；`categories` 可多选 |
| `relatedNodeIds` | 763/763 非空，原始引用共 2,511 条 | 表示编者/生成者建立的主题链接，不是“观点已被该文献支持”的引证 |
| `description` / `imageEra` / `location` | 763/763（长文另在分片；索引另有 `hasBody`、`shardKey` 各 763） | `hasBody=true` 只说明有正文，不说明质量高低；`location` 是展示坐标 |
| `id` | 763 个唯一 | 纠错时用它精确指认节点 |

> 生成器还生成 235 条的 `HISTORY_NODES_INDEX` 精选子集；**不要**把两个数组相加当节点数（会得到 998/1005 等假数）。这里只统计 `ALL_HISTORY_NODES_INDEX`。

### 2. `disputed`：怎么工作、现在标了什么

**界面机制：** [`DetailPanel.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/DetailPanel.tsx) 约第 1002–1026 行：若 `node.disputed` 为非空真值，在正文下方显示带警告图标的「学界争议 / Scholarly Dispute」提示框，正文即该字符串；若是 `type === 'myth'` 且没有 `disputed`，则显示紫色「神话传说」提示（内容为“非历史记载”）。泳道视图的小标记也会对非空 `disputed` 给出“存在争议”提示。数据格式文档要求：更正有争议的年代时，优先补充 `disputed` 而不是用另一个笃定结论替换。纠错 issue 模板也专门问“学界是否存在分歧（建议改用 `disputed`）”。

**当前统计（直读生成索引）：**

| 指标 | 数值 |
|---|---:|
| 全库节点 | 763 |
| 含 `disputed` 键 | 38 |
| `disputed` 非空（界面会显示争议框） | **30**（约占 3.93%） |
| `disputed` 为空字符串 | 8（`myth-ra`、`myth-osiris`、`myth-gilgamesh`、`myth-maya`、`myth-veda`、`myth-zeus`、`myth-odin`、`myth-sun-wukong`；它们仍由神话提示兜底） |

非空的 30 条按文明分布：中国 20、欧洲 5、中东 2、非洲 1、南亚 1、美洲 1；中亚、东亚其他、大洋洲、全球为 0。**这不是“其他文明没有争议”的证据**，只说明该字段的标注高度不均衡且稀疏。

**这 30 条实际在说什么（示例，均为转述字段原文）：**

| 节点 id / 标题 | `disputed` 关注点 |
|---|---|
| `myth-pangu` 盘古；`myth-nuwa` 女娲；`myth-huangdi` 黄帝；`myth-yao` 尧；`myth-shun` 舜 | 明说属神话/古史传说、后世文献所述，非信史或非历史人物；提示不要把神话当史实 |
| `xia-dynasty` 夏朝建立 | 夏朝存在与否、二里头文化归属国际学界有争议，缺直接文字证据 |
| `moses` 摩西出埃及与犹太教；`jesus` 耶稣诞生；`trojan-war` 特洛伊战争；`myth-norse` 北欧神话体系 | 宗教文献/史诗的史实性、历史真实性与文学叙事边界有讨论 |
| `laozi` 老子；`confucius` 孔子 | 老子其人其书年代/作者有不同看法；《论语》部分章句作者与成书年代有讨论（并非否认孔子或经典地位） |
| `event-zhenghe` 郑和下西洋 | 宝船尺寸、航线与到达范围存在争议 |
| `gutenberg` 古腾堡活字印刷术 | 更侧重技术传统与历史影响的评价差异，并承认东亚更早的活字传统 |
| `columbus` 哥伦布发现美洲 | 指出“发现”是欧洲中心视角，美洲原住民早已在此；建议用“首次到达/开启大规模接触” |
| `newton` 牛顿 | 苹果落地故事是后世传说、象征意义大于史实；地心引力理论是长期研究结果 |

**使用时注意字段的不统一：** 它并非严格的“这个年代有争议”标签。例如 `qin-unification` 的文本谈的是对秦始皇功过的评价争议，`qin-fenshu-kengru` 谈“焚书坑儒”具体内容与规模，`yuan-dynasty`（元朝建立）的文本却在讨论“马可·波罗是否到过中国”，`newton` 谈的是苹果故事。因此看到一个节点没有 `disputed` 不能推断其年代/归属无争议；看到一个节点有 `disputed` 也要读正文才知道争的是什么。

### 3. `important`：编辑权重，不是真值分数

- 当前 `important === true` 的节点 **576** 个；另有 15 条显式 `false`、172 条省略该键；数据格式文档说省略默认 false，驱动更大的圆点与放映机事件流。
- **实际放映机事件流：** [`HistoryProjector.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/components/HistoryProjector.tsx) 约第 162–174 行，只取 `n.important && n.year <= currentYear && 文明过滤匹配` 的节点，按年份降序截取前 30 条。所以播放到某年时日志出现的是“编者选进概览的节点”，不是当年全部事件，更不是客观历史重要性测量。
- SOURCES 明说这是关于“什么配进 300 万年概览”的编辑判断，可以争论。因此不要用 `important` 数量证明某文明更重要，也不要用作学术样本筛选。

### 4. 核心记忆点：内联 `keyPoints` 与外部 `NODE_KEY_POINTS`

项目有两条并存的记忆点数据：

| 存放处 | 规模（静态核对） | 怎么被用 |
|---|---|---|
| 节点内联字段 `node.keyPoints` | **8 条**神话节点（如 `myth-zeus`、`myth-odin`、`myth-ra`、`myth-osiris` 等，各 4 条），来自 `src/data/phase16-myth.ts` | 字段在 schema 中存在，但当前 `DetailPanel` 与 `PathDetail` 的读取只针对外部映射；未发现其他业务组件读取 `node.keyPoints`，静态看这 8 条处于未展示状态 |
| 外部映射 [`NODE_KEY_POINTS`](https://github.com/lxy0714/human-history-atlas/blob/main/src/data/key-points.ts) | **113 个节点**的短句数组；与上面的 8 条无重叠，合计 **121 / 763** 个节点（约 15.9%）可从两条路径之一取得记忆点 | `DetailPanel` 查 `NODE_KEY_POINTS[selectedNode.id]`，有则显示可折叠的「核心记忆点（N 条）」；`PathDetail` 取每条数组的第一条作节点卡提示；`LearningHall` 的宣传语“373 个节点记忆要点”其实统计的是路径节点引用次数，不是 373 个都有记忆点 |

- 外部 113 条中有 96 个节点 `important=true`、17 个非 `important`；文件头注释说“覆盖 important=true 全部节点 + 学习路径核心节点，约100个”，与实际 576 个重要节点、113 条映射明显不一致。**不要把“核心记忆点”当成已核事实或官方要点；它同样是辅助生成的文本，可能继承或放大正文错误。**（示例：`australopithecus` 条目含“已知最早的人科动物”“露西 1974 年发现”等需要随考古学更新核对的表述。）

### 5. 没有的东西也很重要

- **没有逐条引用链接、来源摘录、页码、查证日期或审校人字段。** 无法从单条节点追溯“这句话是谁核的、根据什么版本”。
- **没有结构化置信度、争议类型或时间区间。** `disputed` 只有一段自然语言，`year` 只有一个数字。
- **没有内容版本号/勘误台账在节点层。** 修改史实在 Git 提交里，但节点不显示“上次核对时间”。
- **没有学术审稿流程。** 工程测试检查的是计数、字段、引用完整性、构建体积等，不会判断“秦始皇统一于前 221 年”这类史实以外的解释是否准确，更不能证明全部历史叙述正确。

---

## 五、已知系统性偏差与局限

### 1. 仓库文档自己承认的五类偏差

| 偏差 | 仓库文档的说明 | 使用时的做法 |
|---|---|---|
| **年代不确定性被抹平** | 史前与青铜时代早期，学界给的是区间，这里写成单一年份；`year` 只是排序用整数 | 前 1000 年及更早的年份一律当近似值；不要用排序精确到年做统计推断 |
| **欧洲中心的分期** | “中世纪”本是欧洲分期，却被全球套用；“古代/古典/中世纪/大航海与近代/工业/现代”是导航色带，不是对全世界历史的统一分期主张 | 把时代归属视为检索框架，不把某一文明的“中世纪”当当地实际历史阶段；写比较史时说明分期来源 |
| **共识滞后** | 较新的考古修订可能未反映 | 尤其史前、早期文明、争议遗址与年代，自行查最新学术综述 |
| **在争议问题上语气可能笃定** | 行文未必给出应有保留；结构化 `disputed` 仅覆盖少数 | 涉及归属、年代、规模、因果处交叉核对；不要因为正文语气肯定就信 |
| **深度不均** | 中国 270 对 大洋洲 15；文档说深度反映资料可得性，不是历史重要性 | 不把节点数量/专题曝光量当文明重要性排名；需要全球均衡视角时主动补外部资料 |

### 2. 用当前数据看这些偏差

**文明分布（静态核对，合计 763）：**

| 文明 | 节点数 | 占比约 | 文明 | 节点数 | 占比约 |
|---|---:|---:|---|---:|---:|
| 中国 china | 270 | 35.4% | 东亚其他 eastAsia | 39 | 5.1% |
| 欧洲 europe | 226 | 29.6% | 全球 global | 25 | 3.3% |
| 美洲 america | 50 | 6.6% | 中亚 centralAsia | 23 | 3.0% |
| 中东 middleEast | 47 | 6.2% | 南亚 southAsia | 22 | 2.9% |
| 非洲 africa | 46 | 6.0% | 大洋洲 oceania | 15 | 2.0% |

中国＋欧洲合计 496/763 ≈ **65.0%**；大洋洲 15 条，占约 2.0%。项目已比早期版本更均衡（文档承认这是后来补的），但阅读时仍要主动意识到哪些地区的声音主要来自少量节点。

- **时代分布：** 史前 10、古代文明 80、古典时代 173、中世纪 246、大航海与近代 108、工业时代 70、现代 76。史前只有 10 条却要覆盖数百万年，且每条压成单一年份；越靠近现代节点越密，既受史料可得性影响，也受编者选材影响，不能直接解读为“历史真的在加速”。
- **单一年份/约数的可见性：** `yearDisplay` 中含“约”的节点静态有 **132** 个、含“前”的 201 个；这只能说明部分条目在显示层保留了约略/公元前提示，更多区间可能已压缩成一个年份或一个起止文字。例如某些人物 `yearDisplay` 是区间，而 `year` 只有一个代表值。
- **西方术语与分类框架：** “宗教/思想/帝国/封建”等标签本身有语境；`ranking`、`disputed` 的措辞也反映编者视角，需要读者自行去中心化。

### 3. 语言与翻译带来的信息损耗

| 层 | 当前静态/文档口径 | 风险 |
|---|---|---|
| 中文节点元数据与正文 | 763 个标题/摘要；763 个 `hasBody=true`；22 个中文正文分片按汉字计 810,738 字 | 中文也非学术审校；工程数字会漂移，但数量完整不代表质量完整 |
| 英文节点标题/摘要 | 静态核对 `en-node-meta` 与 763 个索引 id 一一对应（763/763） | 翻译是机器生成、只部分人工复核；英文读者同样不能把界面的完整当准确 |
| 英文长文 | 只有 **15 / 763** 节点（约 2.0%）：`prehistoric-others` 10、`ancient-others` 5；官方记录 7,649 个英文词 | 其余 748 个回退中文。英文用户若不能读中文，等于绝大多数长文的论证、限定、细节都看不到；只能读摘要极容易断章取义 |
| 专题内部 | 27 张卡片有英文标题/简介，但 33 个实质子组件中 14 个没有引入 `useI18n`，且内部未逐个做英文态 DOM 实测 | 英文读者进入专题后仍会看到大量中文；“界面双语”不等于全部内容双语 |

> 文档旧数提醒：README/ABOUT/SOURCES 等处仍出现“261 万字”“29 分片”“133 条英文元数据”“教学 154 单测”等旧口径；当前源码静态计数与较新的 TRANSLATION-STATUS/CHANGELOG 已变为约 810,738 汉字、22 中文分片、763 条元数据、171 个测试用例。Wiki 的 [Home](Home) 与 [许可与局限](Licensing-and-Limitations) 有完整冲突表，引用时不要混用。

### 4. 独立专题数据里已能静态看到的额外风险

这些不一定是“史实错误”，但都是引用前应该知道的准确性与一致性问题：

- **同一指标跨表不一致：** 例如明朝人口，「历史排行榜」写 0.9 亿，而「帝国疆域」的 `EMPIRE_DATA` 写 `population: 16000` 万人即 1.6 亿。两处都未在该条旁注明取哪个峰值口径；读者不应把任一数当定论。
- **名次与数值不单调：** 「历史排行榜」的 `rank` 字段由数据手写，当前存在排名与值不一致，例如“在位最久”神武天皇 75 年标第 7、乾隆 60 年标第 6；“人口最多”宋朝 1.2 亿标第 3、蒙古帝国 1.1 亿标第 2；还有“年（传说）”“年（传说至今）”“亿人（含殖民地）”等混合口径。
- **用单值条形图表现区间估计：** 「瘟疫史」的死亡人数比较以 `deaths` 标量排序画条，而显示值是“约 7500 万– 2 亿”等宽区间；条形适合建立顺序感，不适合拿来精读倍数。
- **简化估算与启发式：** 「文明图鉴」的文明兴衰曲线用时代上限和默认存续跨度估王朝终点，事件密度是分桶核扩散而非严格统计；「时间胶囊」的“在该年存在”依赖人物/事件代表年启发式；「六度空间」只是现有关系边的最短路径；「科技发明」用固定单年代表“约 100 万年前”“约前 3,500 年”等。都应读作教学可视化，而非研究数据。
- **内嵌科普数字未附脚注：** 通信速度、物种交换死亡/贩运估计、日常生活中的寿命/税率、瘟疫死亡数、法律史“最早/首次”等都在组件或数据中直接断言；本 Wiki 没有逐项核验，也不能替它们背书。
- **测验/记忆点的自洽不等于正确：** 选择题解析、简答题关键词答案、`keyPoints`、带年代的榜单同样来自项目编写过程；答对系统题只说明与内置答案一致。已发现的数据/键名不一致（如简答题错题本写入键与成就面板读取键不同）也说明辅助功能需独立验证。

这些例子说明：**工程上“内容即代码、可评审、有测试”提高的是可维护性与可审计性，不能把数据质量、口径一致性与学术正确性混为一谈。**

---

## 六、怎样正确使用这座图谱

### 1. 不同场景的建议

| 场景 | 可以怎么用 | 不应怎么做 |
|---|---|---|
| 个人兴趣、通勤浏览 | 用时间轴/地图/专题建立同时性与联系感，看到感兴趣处点开正文、术语与图鉴 | 不要把刷完节点/徽章当作系统掌握了经考证的历史 |
| 学生预习、复习、自测 | 先记框架与时间位置，再用「史实纠错」或外部教材核对年代、人物归属；把内置测验当形成性练习 | 不把内置解析/选择题满分直接写进正式作业当引用；不把简答题关键词命中当严谨阅卷 |
| 教师备课、课堂展示 | 用放映机、时间胶囊、对比卡、文明图鉴做问题情境；提前自行核对史实与口径 | 不把排行榜/兴衰曲线/瘟疫死亡条直接当客观统计课件；不把神话节点当史实讲 |
| 论文、新闻、出版、法律、正式考评 | 把它当线索索引，回到一手文献、考古报告、机构统计或同行评议研究，逐条建立可追溯引文 | 不把本项目文字或 AI 生成内容列为核心论据；不以 “CC BY-SA 开源”推断内容经过同行评议 |
| 引用/复用其文字（非事实） | 按 CC BY-SA 4.0 署名、给许可链接、注明是否修改；衍生文字沿用同许可；核对第三方图片/字体/瓦片条款 | 不把事实不受版权保护误解为可以原样搬运其受保护的表达而不署名 |

### 2. 引用前的“四步核查”

1. **定位到节点 id，而非凭页面标题猜。** 同名人物/事件可能有多条（例如数据里存在 `lincoln` 与 `person-lincoln`、`darwin` 与 `person-darwin` 的“双条”映射）；纠错或引用要明确 id。
2. **看它是什么类型的陈述。** 是 `type: 'myth'`？有非空 `disputed` 吗？是正文还是专题内嵌估算？是 `important` 编辑挑选还是实测数量？
3. **核对年代口径。** 看清 `yearDisplay` 是否有“约/前/传说时代”，不要把公元前负数当公历纪年公式直接套用；不要把单一年份当学界精确共识，尤其前 1000 年以上。
4. **回查原始/权威来源并写明引文。** 学术著作需给作者、版本、页码/章节；一手文献查校注本；考古/统计用官方或机构发布。若学界有分歧，写清两种立场，而不是在互相矛盾的笃定句里二选一。

---

## 七、贡献史实纠正的完整流程

### 第 1 步：确认并选择渠道

- **首选 Issue：** 使用 [`.github/ISSUE_TEMPLATE/factual-correction.yml`](https://github.com/lxy0714/human-history-atlas/blob/main/.github/ISSUE_TEMPLATE/factual-correction.yml)，标题格式 `[fact] <node-id>: `，模板自动带 `factual-correction`、`content` 标签。它问：节点 id、当前文字、更正文字、来源、该来源为何权威、学界是否有分歧。
- **也可直接开 PR：** 贡献指南允许“用史实纠错 issue 模板，或直接开 PR”，但无论哪种都必须带来源；PR 模板「来源 / Sources」一节注明史实更正必填，commit body 也应写来源。若拿不准，先开 issue 与维护者确认更稳。

**可直接复用的 issue 草稿：**

```text
标题：[fact] <节点 id>: <一句话问题>

节点 id：<例如 qin-unification，必须在 ALL_HISTORY_NODES_INDEX 中存在>
当前文字：<原样摘录有问题的句子，包含所在字段：summary / description / 正文 / 专题数据>
更正文字：<给出可直接替换的文字；如属流传说法，写清应加何种限定>
来源：<作者、版本、页码/章节/DOI/URL；一手文献、考古报告、机构出版物或同行评议研究>
该来源为何权威：<一两句说明，例如基于某考古报告的直接测年证据>
学界是否存在分歧：否／是（建议补充 disputed 并列出不同立场）／不确定
```

- **什么算来源：** 学术著作、一手文献、考古报告、机构出版物（SOURCES/CONTRIBUTING 与模板一致）。**不算来源：** 另一部百科、另一个 AI 的输出、无出处博客、“众所周知”。如果分歧真实存在，正确修法可能是补充/修改 `disputed`、加保留措辞并同时引用两种立场，而不是把一个年份换成另一个笃定年份。

### 第 2 步：定位数据修改位置

| 问题所在 | 应查看/修改的位置 | 提醒 |
|---|---|---|
| 节点标题、摘要、年份等主数据 | `src/data/history.ts`；部分节点在 `phase*.ts` 等数据模块中定义后再汇总 | 按字段语义改：`year` 整数排序键、`yearDisplay` 展示串要一致；不要顺手改无关字段 |
| 长文正文/争议说明/记忆点 | 正文在各 `src/data/bodies/shards/*.ts` 分片；争议字段在节点 `disputed`；外部记忆点在 `src/data/key-points.ts` | 正文分片按 `shardKey` 对应；修改 `history.ts` 后按文档重新生成索引与分片；大改注意 `medieval-china-a` gzip 余量只有文档记录的 666 字节，可能需要先拆分片而不是抬阈值 |
| 生成的索引 | `src/data/history-index.ts` 由 `scripts/generate-body-shards.mts` 生成，文件头写“不要手动编辑” | 修改源数据后运行 `npx tsx scripts/generate-body-shards.mts` 并提交生成结果；不要只手改生成物 |
| 同一条的英文译文/元数据 | `src/data/i18n/en-node-meta.ts`（标题/摘要）、`src/data/bodies/en/shards/` 与 `en-shard-body-map.ts`（长文） | 若更正中文史实而英文仍保留旧误，应同步核对；翻译本身不新增史实信息；如需重新生成翻译覆盖率数字，看 `scripts/translation-progress.ts` 文档说明（本次未运行） |
| 专题内嵌文字/数值 | 对应组件或独立数据文件：如 `src/data/empire-comparison.ts`、`city-history.ts`、`daily-life.ts`、`glossary.ts`、`quiz.ts`、`quiz-short-answer.ts`、`learning-paths.ts`、`src/data/specials.ts`、`src/data/specials/inventions.ts`，或 `specials/*.tsx` 内常量 | 专题数据不在 `disputed` 体系内；如果是口径或名次逻辑问题，在 issue/PR 说明是史实数据还是呈现逻辑，必要时补相应测试 |

> 对主节点的**新增或合并**、id 迁移、长文写作规范等更完整字段规则见 [数据与时间线](Data-and-Timeline) 与 [开发与贡献](Development-and-Contributing)；本页不重复整份字段手册。

### 第 3 步：本地验证（文档指定命令，本 Wiki 未运行）

仓库当前 `package.json` 的脚本与贡献指南/PR 清单给出的顺序：

```bash
npm run lint        # typecheck + eslint（文档说必须通过）
npm test            # vitest run；当前快照静态 171 用例、19 个测试文件；旧 PR 模板仍写 ≥154
npm run build       # 生成产物，退出码应为 0
npm run test:gate   # 17 个构建/体积门禁（本次未跑）
```

- 改了 `history.ts`：已按文档重新运行生成器，连索引/分片一起提交。
- 数据测试覆盖的是字段完整性、id 唯一、关联不悬空、学习路径节点存在、统计数字、i18n 等**机器可检规则**；它们不能替代史料审校，也不应为了让改动通过而放宽门禁或删测试。
- 若修改涉界面，PR 模板还要求：浏览器实看 1280px 与 390px、两套主题、两种语言；文档改动同步中英两版；动到放映机要真实点击退出验证。本 Wiki 执行者没有源码写权限，以上只是贡献流程说明。

### 第 4 步：审稿与合并会发生什么

- **维护者评审：** 这是个人项目、按余力维护、没有 SLA；延迟回复不等于拒绝。贡献指南说“带来源的更正会被合并；不带来源的会被讨论”，并称优先欢迎带来源的纠错。快速被拒的情形包括无来源史实改动、删测试/放宽门禁、整片未复核机翻、编造数据、范围蔓延等。
- **评审者会看：** 问题是否确实存在、来源是否支持该具体改动、是否只改了必要位置、中文与英文/相关专题是否一致、是否应写入 `disputed` 而非选边；如果你改动的是有争议叙述，同时给出双方立场比硬改更有价值。
- **不要抄袭：** 贡献指南要求你确保有权提交；不要粘贴受版权保护的书、付费墙文章或另一部百科的文字。事实本身不受版权保护，但别人的文字受保护；转述也要用自己的话并给出出处。

### 第 5 步：贡献的许可

- 提交**代码**贡献按 [MIT](https://github.com/lxy0714/human-history-atlas/blob/main/LICENSE) 许可；提交**内容与翻译**按 [CC BY-SA 4.0](https://github.com/lxy0714/human-history-atlas/blob/main/LICENSE-CONTENT) 许可，衍生内容须沿用同许可并署名。
- 纠错被接受不等于获得任何准确性担保；你的更正也会进入同一 AI 辅助、非同行评议的语料。许可与第三方素材边界详见 [许可与局限](Licensing-and-Limitations)，更完整贡献规则见 [开发与贡献](Development-and-Contributing)。

### 第 6 步：其他类型的贡献渠道

- **界面/无障碍 Bug：** 用 [`.github/ISSUE_TEMPLATE/bug-report.yml`](https://github.com/lxy0714/human-history-atlas/blob/main/.github/ISSUE_TEMPLATE/bug-report.yml)，需写清做了什么/期望/实际、视口宽度、主题（museum/ink/parchment/xuanzhi/bamboo）、语言、浏览器与系统、控制台输出及是否干净重载仍复现；视觉问题附截图。
- **翻译：** 用 `translation.yml`，说明层（界面/元数据/长文/接线 nameEn）与范围，并确认无占位条目、回退提示完好、未增删史实、若用机翻已逐句复核。

---

## 八、核查口径：哪些是实测、哪些是静态、哪些仍矛盾

### 1. 本 Wiki 编写时静态核对过的关键数字

| 项目 | 静态结果 | 方法/范围 |
|---|---|---|
| 主节点总数 | 763 个唯一 id，`HISTORY_NODES_INDEX` 235 条子集 | 解析 `ALL_HISTORY_NODES_INDEX` JSON 数组并去重 |
| 有长文标记 | 763/763 `hasBody=true`，均有 `shardKey` | 同上；未打开每个分片逐篇阅读 |
| 中文正文体量/分片 | 22 个文件，汉字字符（CJK 统一表意）出现 810,738 次 | 正则计数 `bodies/shards/*.ts`，与较新翻译进度一致 |
| 英文元数据/英文长文 | 元数据 763 条；英文正文 2 分片共 15 个节点 id | 正则/文件清点；官方词数 7,649 为文档口径 |
| `important` / `disputed` | `important=true` 576；`disputed` 键 38、其中非空 30 | 解析真实索引对象 |
| 记忆点 | 内联 8（皆为 myth）；外部 `NODE_KEY_POINTS` 113 个键；并集 121 | 静态解析键名与交集 |
| 文明/时代分布 | 见第五节表；合计 763 | 逐条聚合 |
| 关系键数 | 类型化无序对 664；显式 `relatedNodeIds` 归一去重对 2,048；重叠 316；并集 2,396 | 按 `relations.ts` 的 `ID_LEGACY_MAP` 与 `computeRelationStats` 逻辑复算 |
| 专题卡 | `SPECIAL_TOPICS` 27 项；各专题数字见 [专题馆全景参考](Special-Topics-Reference) | 静态解析源码/数据 |

### 2. 本 Wiki **没有**做/不能替你保证

- 没有运行 `npm test`、`npm run test:gate`、`npm run build`、`npm run lint`、对比度脚本或浏览器页面；凡“浏览器实测零中文”“154/171 测试通过”“WCAG 3:1”等均是仓库文档/作者的记录，见相应页面。
- 没有逐条核验任何历史主张的真实性。本页举例的偏差与矛盾只是从结构、字段、内置数值一致性看出的风险线索，不能扩大成“这些就是全部错误”，也不能反推其他条目一定正确。
- 没有对 AI 生成过程做溯源审计；无法从仓库确认哪一句由哪个模型在何时生成、哪些被人工改过，只能依据仓库披露。

### 3. 目前值得维护者留意的文档/数据口径差异

| 位置 | 现状 | 建议口径 |
|---|---|---|
| SOURCES/ABOUT/README 说“261 万字”“29 分片”“没人逐条读过”，而翻译进度/CHANGELOG 未发布项说约 81 万汉字、22 分片 | 旧稿与更新稿并存 | 以较新页与源文件为准；更新 SOURCES/ABOUT 中旧数字，保留“未经逐条复核”的诚实声明 |
| DATA-FORMAT 说 `important` “576 个节点带它” | 实际 `true` 576，但键出现于 591 条（另有 15 条 false） | 改述为“576 个为 true”；缺失默认 false |
| `NODE_KEY_POINTS` 注释“覆盖 important=true 全部节点 + 路径核心，约100个” | 实际 113 键，其中 96 个 important=true、17 个非 important，全库 important=true 有 576 个 | 修正注释或生成脚本，不要让读者以为全部重点节点都有记忆点 |
| `key-points.ts` 注释称无 `keyPoints` 的节点详情不显示区块 | 详情面板实际只查外部 `NODE_KEY_POINTS`，节点内联 8 条 myth `keyPoints` 未被该处读取 | 明确两套数据关系，考虑合并或删除废弃内联字段，避免重复维护 |
| 排行榜/帝国表/瘟疫/历史上的今天等说明与数据不自洽 | 见第五节与 [专题馆全景参考](Special-Topics-Reference) | 给独立数据集加来源/年份/口径字段与一致性测试；修正卡面过期数字与名次 |
| 文档称 `document.documentElement.lang` 不更新 | 当前 `src/i18n/index.tsx` 已有 `useEffect` 同步 `zh-CN`/`en` | 作者更新 CHANGELOG/ABOUT；本 Wiki 在 [可访问性与响应式设计](Accessibility-and-Responsive-Design) 标注为“源码已写、运行待验、文档滞后” |

---

## 九、继续阅读与参与

- 想先看项目亮处与局限的全景：[Home](Home)、[许可与局限](Licensing-and-Limitations)
- 想了解内容字段、分片、关联与如何新增/修订条目：[数据与时间线](Data-and-Timeline)
- 想读本地验证、代码规范、翻译规则与完整 PR 清单：[开发与贡献](Development-and-Contributing)
- 想了解专题内部每个应用实际展示了什么：[专题馆全景参考](Special-Topics-Reference)
- 想查键盘、读屏、动效、主题对比度的源码核查：[可访问性与响应式设计](Accessibility-and-Responsive-Design)
- 原始依据：[README.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/README.zh-CN.md)、[ABOUT.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/ABOUT.zh-CN.md)、[SOURCES-AND-INSPIRATION.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/SOURCES-AND-INSPIRATION.zh-CN.md)、[CONTRIBUTING.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/CONTRIBUTING.zh-CN.md)、[DATA-FORMAT.zh-CN.md](https://github.com/lxy0714/human-history-atlas/blob/main/docs/DATA-FORMAT.zh-CN.md)、[LICENSE-CONTENT](https://github.com/lxy0714/human-history-atlas/blob/main/LICENSE-CONTENT)、[事实纠错 issue 模板](https://github.com/lxy0714/human-history-atlas/blob/main/.github/ISSUE_TEMPLATE/factual-correction.yml)
