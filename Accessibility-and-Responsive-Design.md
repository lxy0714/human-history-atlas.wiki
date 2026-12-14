# 可访问性与响应式设计

> **核查范围与限制：** 本页基于提交 `82a6506` 的源码、样式与仓库文档静态整理，**没有启动页面、没有用读屏软件、没有做真实键盘走查、没有做多设备视觉验收，也没有复跑作者的无障碍测量**。因此下文严格区分三类陈述：
>
> - **【源码】**：在仓库文件中可直接读到的结构、属性、样式或事件处理；只证明“写了”，不证明所有浏览器/读屏下的最终效果。
> - **【文档】**：仓库 README、PRODUCT、ARCHITECTURE、CHANGELOG、ABOUT 中作者记录的设计口径或实测结论；本 Wiki 只转述，未独立复现。
> - **【风险/待实测】**：静态阅读发现的覆盖缺口、可能冲突或文档与源码不一致处；不等于已确认缺陷，更不是 WCAG 合规认证。改进建议统一标为“建议”，不代表项目已实现。

项目涉及的主要文件：[`index.html`](https://github.com/lxy0714/human-history-atlas/blob/main/index.html)、[`src/index.css`](https://github.com/lxy0714/human-history-atlas/blob/main/src/index.css)、[`src/tailwind-theme.css`](https://github.com/lxy0714/human-history-atlas/blob/main/src/tailwind-theme.css)、[`src/typography.css`](https://github.com/lxy0714/human-history-atlas/blob/main/src/typography.css)、[`src/pages/HomePage/`](https://github.com/lxy0714/human-history-atlas/tree/main/src/pages/HomePage) 以及 `src/components/`。产品侧叙述另见 [功能与设计](Features-and-Design)。

---

## 一、结论速览

| 维度 | 源码里确实有的 | 仍需留意/实测的 |
|---|---|---|
| 语义与 ARIA | `header`/`main`/`aside` 地标，底部 `role="tablist"`，Radix 对话框、两个完整 `role="menu"` 菜单、大量 `aria-label`/`aria-expanded`/`aria-checked` | 无跳转到主内容的 skip link；详情面板无焦点陷阱；底部 Tab 未实现方向键 roving；无显式 `aria-live` |
| 键盘 | `/`、`R`、`Space`、`Esc`、`←`/`→` 全局快捷键；主题/语言菜单方向键、Home/End、Esc；放映机 Tab 焦点陷阱 | 顶栏提示“按 P 键”但无 P 处理；时间滑块把手不可键盘操作；全局快捷键不避开按钮/下拉触发器等交互控件；放映机无 Esc；多个 `div onClick` |
| 焦点 | 全局 `:focus-visible` 金色 2px 轮廓；菜单选中项聚焦与关闭后回焦；放映机开闭焦点保存/恢复 | 浅色主题下硬编码金色轮廓对背景的估算对比度偏低；详情面板未发现初始聚焦/回焦；缺跳转链接 |
| 动效 | 两处 `prefers-reduced-motion` CSS；3 个 JS 模块读取同一媒体查询；无应用内动效开关 | 大量 Framer Motion 动画未统一接入减弱动态；播放/翻牌/弹层弹簧等很可能仍动，需实测 |
| 主题与文字 | 五套主题 CSS 变量；主文字对比度高；有中文排印字阶、行高、竖排模式 | 部分 muted/primary 小字对比度估算不足 4.5:1；9–11px 零碎小字多；`viewport` 禁止用户缩放；无字号设置 |
| 响应式 | 768px 移动判定、桌面侧栏折为窄轨、移动底部 Tab、左侧抽屉、多个移动版 Sheet/底部弹层、部分安全区适配 | 768–1023px 之间疑无可见主视图切换入口；若干控件小于 44px；安全区只在两处显式使用 |

---

## 二、语义化与 ARIA

### 1. 地标、标题与页面结构【源码】

- **顶部地标：** [`Header.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/Header.tsx) 最外层为 `<header>`，含桌面搜索、视图切换、筛选、语言、主题、放映机、随机、快捷键帮助、播放按钮。
- **主内容地标：** [`HomePage.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/HomePage.tsx) 中主视图区为 `<main>`；视图标题多为 `h1`–`h4`，但各子应用标题层级并不统一，个别视图直接以 `h2` 或小字标签起头。
- **侧栏地标：** [`Sidebar.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/Sidebar.tsx) 在桌面端是 `<aside aria-label="时代目录">`；移动端改用 Radix `Sheet`，内部 `SheetHeader` 用 `sr-only` 提供可见标题「时代目录」，外加一个 `sr-only` 的关闭控件。
- **底部导航：** [`BottomTabBar.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/BottomTabBar.tsx) 只在移动端渲染：`<nav role="tablist" aria-label="视图切换">`，四个按钮 `role="tab"`、`aria-selected`、`aria-label`，激活态还换字体/字重/位移与顶线，不只靠颜色。
- **缺失或有限的语义：** 未发现 `footer` 地标、跳转到主内容的 skip link、面包屑或 `aria-current="page"`（顶栏当前视图按钮只有 `aria-label` 与视觉下划线，没有 `aria-current` 或 `aria-pressed`）。`ViewErrorBoundary`、`LoadingScreen` 为普通 `div`/标题；`HomePage` 加载失败提示有 `role="alert"`。页面只有一个主标题的情况并不严格。

### 2. 已实现的无障碍名称与状态【源码】

| 区域/控件 | 实际写法（示例） |
|---|---|
| 主题/语言切换 | 触发器 `aria-haspopup="menu"`、`aria-expanded`、`aria-controls`；弹出面板 `role="menu"`、`aria-label`（语言随界面翻译；主题写“选择主题”）；选项 `role="menuitemradio"`、`aria-checked`；触发器带当前值名称 |
| 侧栏时代组 | 组标题按钮 `aria-expanded`、`aria-controls="era-group-…"`，`aria-label` 含时代名、节点数、已展开/已收起；展开区 `role="group"` 与 `aria-label`；节点按钮 `aria-label="标题，年份"` |
| 侧栏折叠/筛选 | 折叠按钮 `aria-label="展开目录/收起目录"` 并带 `aria-expanded`；筛选按钮 `aria-expanded`；注意窄轨折叠按钮的 `aria-expanded` 写死为 `false`，展开态写死为 `true` |
| 移动顶部按钮 | 菜单、搜索、更多、筛选均有 `aria-label`（“目录”“搜索”“更多”“筛选”）；语言与主题有完整名称 |
| 详情面板 | 四个图标按钮 `aria-label` 随状态切换（标记/取消已掌握、收藏/取消收藏、切换竖/横排、关闭）；上一个/下一个节点按钮 `aria-label`，禁用时 `disabled`；弹层 `role="dialog"`、`aria-modal="true"`、`aria-label="节点详情"` |
| 放映机 | 根节点 `role="dialog"`、`aria-modal="true"`、`aria-label="历史放映机"`；重置、上一时代、播放/暂停、下一时代、退出都有 `aria-label`；文明筛选是 Radix `Select` |
| 其他 | `aria-pressed` 用于时间轴布局按钮与泳道显隐按钮；`aria-label` 用于筛选清除、地图全屏/关闭、全屏图片关闭、测验图标按钮等；正文图片有 `alt`（详情头图用节点标题） |
| 读屏隐藏文本 | Radix 包装器 [`dialog.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/components/ui/dialog.tsx)、[`sheet.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/components/ui/sheet.tsx) 的关闭按钮含 `<span class="sr-only">Close</span>`（未本地化）；侧栏 `SheetTitle` 为 `sr-only`；部分装饰元素 `aria-hidden` |

> 静态用词扫描（非运行时无障碍树）在非 `components/ui` 的 TSX 中看到 `aria-label` 约 71 处、`aria-expanded` 7 处、`aria-pressed` 3 处、`aria-modal` 3 处、`sr-only` 2 处、`aria-live` 0 处。数字只作覆盖面提示，不代表读屏体验好坏。

### 3. 弹层、Dialog 与焦点管理【源码＋风险】

| 层 | 来源与语义 | 焦点/关闭的静态情况 |
|---|---|---|
| 快捷键帮助、术语词条、重置进度、答题确认等 | Radix `Dialog` / `AlertDialog` 的 shadcn 包装 | 焦点循环、Esc 关闭、回焦触发器由 Radix 封装承担；仓库未写额外焦点陷阱。术语词条 `DialogTitle` 存在；快捷键帮助有 `DialogTitle`/`DialogDescription` |
| 移动搜索、移动侧栏、地图图例、部分详情/帝国弹层 | Radix `Sheet`（同样是 Dialog 原语）或 vaul `Drawer` 包装 | 依赖库的模态焦点管理；`SheetContent` 自动附带的关闭按钮 `sr-only` 文本是英文 “Close”。移动搜索 Sheet 顶部另有一个自写的 X 关闭按钮只有图标、没有 `aria-label`，与触发器上的“搜索”标签不一致 |
| 主题/语言菜单 | `createPortal` 到 `document.body`，`role="menu"` | 打开后把焦点放到当前选项；ArrowUp/Down 循环、Home/End 首尾、Tab 关闭让焦点自然移出、Esc 关闭并回到触发器；document 捕获阶段 Esc 阻止冒泡，避免同时关掉详情。未实现左右方向键/首字母键入检索。选项 `tabIndex={-1}` 依赖手动聚焦 |
| 历史放映机 | 自写 `motion.div`，Portal 到 `body`，`role="dialog"` + `aria-modal="true"` | 有完整自写焦点陷阱：打开保存 `activeElement`，50 ms 后聚焦第一个可交互元素；Tab/Shift+Tab 在首尾循环；关闭时 `focus({preventScroll:true})` 回到原元素。**未实现 Escape 关闭**（组件监听只处理 Tab），需点退出按钮；事件流条目为 `div onClick`，不可 Tab/Enter |
| 节点详情面板 | 自写 `motion.div`（桌面侧栏/移动底部抽屉两分支），`role="dialog"`、`aria-modal="true"`、`aria-label` 节点详情 | 未发现初始焦点移入、焦点陷阱、关闭后回焦或背景 `inert`；遮罩与自身均有 Esc 关闭（全局 hook 也监听）。关闭可用按钮；其余键盘操作可能 Tab 到背景内容。【风险/待实测】 |

### 4. 动态内容与读屏【源码＋待实测】

- 应用代码没有显式 `aria-live`、`aria-atomic` 或 `role="status"`（UI 基元 `spinner` 有 `role="status"`，但业务组件未直接用）。加载失败有 `role="alert"`；Sonner toast 自带何种 live region 本 Wiki 未审。
- 筛选结果数量、放映机年份游标与事件流、答题对错/得分、翻牌答案、时间胶囊年份等都是视觉即时更新；是否被读屏主动播报，静态代码没有保证。**建议**给关键动态结果加受控 live region，并为纯视觉进度另提供文本。
- ECharts 图表用 Canvas 渲染；关系图谱全量图依赖颜色、形状、大小与悬停 tooltip，SVG 局部图依赖悬停题注；没有找到数据表/可下载替代文本。地图使用 Leaflet + 自定义 `divIcon` 标记，仅以颜色区分文明且无明显文本等价物。【风险/待实测】
- 图标按钮多数有名称，但并非全部：例如地图图层控制的关闭按钮 `h-6 w-6` 只有图标、放映机底部时代跳转点在移动端只显示小圆点且仅靠 `title`、历史事件流条目不是按钮。**建议**统一做可访问名称审计。

---

## 三、键盘可达性

### 1. 全部全局快捷键（逐项对照 [`useKeyboardShortcuts.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/useKeyboardShortcuts.ts)）

全局监听挂在 `window` 的 `keydown`；约 2 秒后首次访问会 toast 提示快捷键（标记存 `history-shortcut-hint-shown`）。顶栏快捷键帮助对话框在**桌面 `md+`**显示，只列下面五项。

| 按键 | 实际动作 | 作用域/前提 | 静态边界与可能冲突 |
|---|---|---|---|
| `/` | `preventDefault`，派发 `FOCUS_SEARCH`；HomePage 找到页面第一个 `input[type="search"]`，`focus()` + `select()` | 不在 ctrl/meta/alt 组合中，且焦点不在 `INPUT`/`TEXTAREA`/`contentEditable` | 不区分视图，打开专题内部搜索时也先聚焦顶栏搜索；移动端顶栏搜索框在 `hidden md:block` 容器里，`/` 很可能聚焦不到，需改走搜索 Sheet【待实测】 |
| `R` / `r` | 调 `randomExplore()`（随机打开一个节点，并带推荐理由 toast） | `e.key.toLowerCase()==='r'`，排除 ctrl/meta/alt 和文本输入 | 未限制 `viewMode`，在专题馆、放映机打开时也会触发底层随机探索；若焦点在按钮/链接/下拉上同样生效，可能干扰键盘操作 |
| `Space` | `preventDefault()`，`togglePlay()`：主时间轴/长河的播放-暂停 | `e.code === 'Space'` 且 `viewMode !== 'special'`，非文本输入；专题馆内不触发 | 不检查焦点是否在按钮/滑块上；在时间轴/地图/列表里用空格激活一个按钮时，全局逻辑可能抢先切播放。它**不控制放映机内部播放状态**。需真实键盘实测 |
| `Escape` | 若有 `selectedNode` 先 `closeDetail()`；否则若全局 `searchQuery` 非空则清空搜索 | 在判断 `isInput` 之前处理，所以在输入框内也生效 | 不清空专题内部搜索；不直接关闭放映机；Radix 菜单/Dialog 的 Esc 由各自处理，主题/语言在 document 捕获阶段优先拦截并阻止冒泡。详情面板自身另挂了一个 Esc 监听 |
| `←` / `→` | `scrollToNode(prevNode.id)` / `scrollToNode(nextNode.id)` | 仅当 `selectedNode` 存在且 `viewMode !== 'special'`，非文本输入 | 作用于详情打开时的相邻节点，方向键不是全局切换视图；若焦点在时间滑块/单选等控件上，可能与其原生方向键冲突。详情面板头部的上一个/下一个按钮是等价鼠标/键盘入口 |
| `P` | **没有处理器** | — | 顶栏放映机按钮的 `title` 写“历史放映机（按 P 键）”，但仓库按键监听中找不到 `p`；以实际按钮/“更多”菜单打开为准，【文档/UI 文字与源码不一致】 |

> 详情面板与移动端顶部控件还能用 Tab 逐项到达；上表之外的“组件级键盘交互”如下。

### 2. 组件级键盘支持【源码】

- **主题与语言菜单：** 触发器可 Tab 聚焦，`Enter/Space` 原生点击开合，`ArrowDown/ArrowUp` 从触发器直接打开；面板内上下方向键循环、`Home/End` 到首尾、`Esc` 关闭并回触发器、`Tab` 关闭随浏览器移出；打开时自动聚焦当前选中项。这是仓库里键盘实现最完整的自定义组件，README 所称“分层 Escape”在代码中有 `stopPropagation` 体现。
- **Radix 组件族：** 标签页（专题内的服饰、关系图谱、经济等）、Select、Switch、Slider（放映机进度）、AlertDialog、Dialog、Popover、DropdownMenu 等均是对应 Radix 原语的包装，理论上自带键盘交互；本 Wiki 未逐个运行验证，不能把“用了 Radix”当成所有场景已通过键盘测试。
- **放映机：** Tab/Shift+Tab 焦点陷阱与回焦已写；退出按钮、重置、上一/下一时代、播放、速度 Select 均可聚焦；进度 Slider 为 Radix，通常可方向键调值。**但 Esc 不退出**；事件流卡片是 `div onClick` 而非按钮，无法 Tab 到；右侧/底部事件列表不能直接键盘打开详情。
- **时间轴底部滑块 [`TimeSlider.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/TimeSlider.tsx)：** 两个拖拽把手是带 `onPointerDown/Move/Up` 的普通 `div`，外层轨道只有 `onMouseMove`/`onClick`，未见 `role="slider"`、`tabIndex`、`aria-valuenow` 或键盘事件。**鼠标/触摸可拖动，键盘不能调时间范围**，这是静态可确认的键盘缺口。移动端“展开/收起”按钮与缩放按钮本身可键盘触发。
- **其他原生控件：** 时间胶囊与纪年对照表用的是原生 `input[type=range]`/`number`，通常可键盘操作；专题馆的搜索框、按钮、Select 可 Tab；但许多自绘卡片（如冷知识翻牌 `motion.div onClick`、法律筛选之外的纯展示卡、帝国比较条目 `motion.div onClick`、人物关系图 SVG 节点 `g onClick`、放映机事件条）是通过指针点击，未补键盘/按钮语义。【风险】

### 3. 焦点可见性与跳转【源码＋估算】

- 全局样式 [`src/index.css`](https://github.com/lxy0714/human-history-atlas/blob/main/src/index.css) 末尾：
  `:focus-visible { outline: 2px solid hsl(40 45% 61%) !important; outline-offset: 2px !important; }`。即所有可聚焦元素都有统一的 2px 金色轮廓；滚动条伪元素禁用 outline。部分组件另有 `focus-visible:ring-*`、`focus:ring-*` 或边框高亮。
- **没有找到“跳到主要内容”skip link**；也没有给 `main` 加 `tabIndex={-1}`/路由切换后聚焦主标题的逻辑。键盘用户每页需经过顶栏与侧栏控件才能到主体。**建议**增加 skip link 与视图切换后的焦点管理。
- **焦点环颜色风险：【源码静态估算】** 全局轮廓色固定为 `hsl(40 45% 61%)`，换算约 `#c8aa6f`，不随主题变。对两套浅色主题的背景对比度按 WCAG 相对亮度公式估算约为羊皮纸 1.88:1、宣纸 2.00:1（对纸面底色；对卡片色约 2.05–2.18:1），低于非文本对比 3:1 参考阈值；而主题 CSS 变量 `--ring` 在浅色主题是较深的金棕（估算对背景约 3.47/4.14:1）。有些组件同时画 `ring-ring`，但全局 `outline !important` 仍可能成为主要/额外可见指示。属**源码估算**，不是浏览器截图判定；建议把全局 outline 改为 `var(--ring)` 并逐主题实拍核验。

---

## 四、动效与减弱动态

### 1. 已实现部分【源码】

- [`src/index.css`](https://github.com/lxy0714/human-history-atlas/blob/main/src/index.css) 的 `@media (prefers-reduced-motion: reduce)`：`.node-enter` 直接 `opacity:1; transform:none; transition:none`；并对 `*`、`*::before`、`*::after` 设 `transition:none !important; animation:none !important`。
- [`src/tailwind-theme.css`](https://github.com/lxy0714/human-history-atlas/blob/main/src/tailwind-theme.css) 的同名媒体查询：所有元素 `animation-duration:0.01ms !important`、`animation-iteration-count:1 !important`、`transition-duration:0.01ms !important`、`scroll-behavior:auto !important`。两处均**只在操作系统/浏览器偏好为 reduce 时生效**。
- 三个 JS 模块显式读取 `window.matchMedia('(prefers-reduced-motion: reduce)')`：
  - [`hooks/useEnterAnimation.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/hooks/useEnterAnimation.ts)：减弱动态时直接可见，不建 IntersectionObserver 淡入。
  - [`components/RelationGraphModal.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/components/RelationGraphModal.tsx)：注释说明减弱时直接分配静态位置，不播力导向动画。
  - [`components/RoutePanel.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/pages/HomePage/components/RoutePanel.tsx)：减弱时直接显示完整路线，不做路径动画。
- **没有应用内“减少动效”设置项**；本 Wiki 搜到的开关只有主题/语言/学习等。导航、测验、专题没有独立偏好存储。

### 2. 覆盖缺口【源码＋待实测】

- 项目大量使用 Framer Motion：非 `ui/` TSX 中 `framer-motion`/`<motion.` 匹配约 **178 处**（含 import，仅作规模参考）。未发现 `MotionConfig`、`useReducedMotion` 或全局 `reducedMotion="user"` 配置。
- 因此 CSS 规则无法阻止 JS 驱动的动画：如专题卡片入场淡入上移、列表 stagger、`FunFacts` 0.5 秒 `rotateY` 翻牌、`DetailPanel` 的弹簧底部抽屉、`Rankings` 条形宽度增长、`HistoryProjector` 的年份推进/解说卡淡入淡出，以及许多 `whileHover`/`whileTap` 缩放。Framer Motion 通过 rAF/内联 style 改 transform，并不依赖 CSS transition/animation 才动；**推断**在系统开启 reduce 后这些仍可能播，需实测。CSS 的“全局 `animation:none`”可以压住纯 CSS 脉冲、Skeleton、入场等，但对 Framer Motion 与放映机播放循环作用有限。
- **建议：** 在应用根部使用 Framer Motion 的 `MotionConfig reducedMotion="user"` 或自行封装 `useReducedMotion`；减弱动态时取消位移/弹簧/旋转/缩放，只保留瞬时状态切换；放映机可提供“直接跳到下一时代/立即完成”的替代；同时给切换、加载等非关键动效提供关闭选项。用户主动启动的放映机是否属于“必要动效”可讨论，但应有可预测的降级。

---

## 五、主题、颜色对比与文字可读性

### 1. 五套主题是什么【源码】

[`ThemeSwitcher.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/components/ThemeSwitcher.tsx) 定义 `THEMES` 五项，写入 `html[data-theme]`，主题变量实际位于 [`src/tailwind-theme.css`](https://github.com/lxy0714/human-history-atlas/blob/main/src/tailwind-theme.css)（注：ARCHITECTURE 文档仍说在 `src/index.css`，文件已迁移，属文档漂移）。菜单项有中文名/英文名与一句描述：

| id | 名称 | 类型与描述 |
|---|---|---|
| `museum` | 博物馆 | 深色木质展柜，默认 |
| `ink` | 墨夜 | 纯黑 OLED，黑金高对比 |
| `parchment` | 羊皮纸 | 浅色暖调复古阅读 |
| `xuanzhi` | 宣纸 | 浅色素白长读 |
| `bamboo` | 竹简 | 深色青墨绿、汉简质感 |

### 2. 文档声称与静态估算【文档＋源码计算】

- **【文档】** README 写“五套主题的细线与顶栏边框全部达到 WCAG 3:1”；CHANGELOG 写“五套主题的细线与焦点环对比度至 WCAG 3:1，用 alpha 合成实测”；ARCHITECTURE 写“半透明色先与背景 alpha 合成再算，顶栏下边框实测 3.21”。仓库还有 [`scripts/measure-theme-contrast.mjs`](https://github.com/lxy0714/human-history-atlas/blob/main/scripts/measure-theme-contrast.mjs)，注释称从构建产物 CSS 取主题变量计算。**本 Wiki 未运行该脚本，也未做浏览器渲染采样。**
- **【源码计算】** Wiki 编写时直接从 `tailwind-theme.css` 取不透明主题 token，用 sRGB 线性化与相对亮度公式 `(L1+0.05)/(L2+0.05)` 静态计算（保留两位小数，未合成组件里更复杂的渐变/半透明叠层）。`bg`=页面背景，`card`=卡片底，`fg`=主前景，`muted`=次要文字，`primary`=主题主色，`border`=边框 token，`ring`=主题焦点环变量，`gold`=全局 hardcoded outline `hsl(40 45% 61%)`≈`#c8aa6f`：

| 主题 | 正文 fg/bg | 次要 muted/bg | muted/card | 主色 primary/bg | 边框 border/card | 主题 ring/bg | 全局 gold/bg |
|---|---:|---:|---:|---:|---:|---:|---:|
| 博物馆 museum | 13.96 | 6.21 | 5.55 | 8.05 | 2.87 | 8.05 | 8.05 |
| 墨夜 ink | 16.84 | 4.95 | 4.60 | 8.94 | 3.07 | 8.94 | 8.94 |
| 羊皮纸 parchment | 11.21 | 4.39 | 4.79 | 3.47 | 3.70 | 3.47 | 1.88 |
| 宣纸 xuanzhi | 13.54 | 5.45 | 5.94 | 4.14 | 3.72 | 4.14 | 2.00 |
| 竹简 bamboo | 12.88 | 4.62 | 4.09 | 5.65 | 2.93 | 5.65 | 7.88 |

**怎样读这张表（均为源码估算，非视觉审计结论）：**

- **好消息：** 五套主题的正文主色对页面底都有 11:1 以上的估算对比度，深色三套与浅色两套各有清晰的主文字。`--ring` 变量五套估算都高于 3:1。
- **小字风险：** `muted-foreground` 用在大量 10–13px 说明、年份、脚注上；估算羊皮纸 `muted/bg` 4.39、竹简 `muted/card` 4.09 未达到普通文本 4.5:1 的常用 AA 阈值，其余多数在 4.6–6.2 之间余量不大；页面上还有大量 `text-foreground/60`、`/70`、`/45`、`text-muted-foreground/80` 等透明度修饰，实际合成后通常更低，不能只看 token 原色。`primary` 被用作链接、标签、小号强调字时，羊皮纸对底 3.47、对卡片 3.78，宣纸对底 4.14（对卡片 4.51），对普通小字偏紧，仅达大字号 3:1。建议逐组件合成背景重测，尤其小字、占位符、禁用态和浅色主题。
- **边框口径差异：** 本表 `border/card` 在博物馆 2.87、竹简 2.93 低于 3；文档说作者经 alpha 合成后全部 ≥3:1、顶栏边框 3.21。差异可能来自测量对象（顶栏边框 vs 卡片边框 token）、实际叠加背景、透明度与是否把边框视作装饰。不能据本表断言作者测量错误，也不能据文档忽略卡片边界在复杂背景上的可见性；建议用统一脚本复测组件实际渲染色。
- **焦点环：** 全局 `:focus-visible` 硬编码金色在浅色主题对底仅约 1.88–2.00:1；带 `ring-ring` 的组件另有深金棕环。建议统一改成主题变量并实拍验证。

### 3. 字体、字号与放大【源码】

- 字体：UI 无衬线 `Noto Sans SC` 等；展示标题 `ZCOOL XiaoWei`/Noto Serif SC；正文衬线 Noto Serif SC；等宽 Source Code Pro。Google Fonts 经外链加载（离线回退系统字体，见 Deployment）。
- 字阶 token：display 32px、h1 24px、h2 20px、h3 17px、body 15px、caption 13px、note 12px；正文行高 1.8，标题 1.45，note 1.5。竖排 `.vertical-para` 桌面 15px/行高 2/高 480px、移动 15px/行高 1.8/高度 `calc(100dvh − 280px)`。`.prose-cn p` 15px、行高 1.8、最大行宽 720px，适合长读。
- **小字偏多：** 非 `ui/` TSX 中静态统计到 `text-[9px]` 20 处、`text-[10px]` 118 处、`text-[11px]` 99 处、`text-[12px]` 2 处、`text-[13px]` 4 处（匹配次数，含类名字符串，不是去重元素）。这些散落在图谱、图表坐标轴（ECharts 9–12px、关系弹层 7–11px）、时间轴、专题脚注、徽章中。9px/10px 对汉语字形偏小，在手机上更难读。
- **没有找到** 应用内字号缩放、放大正文、减对比/高对比开关、行距/字距偏好或阅读障碍友好字体。仅能依赖浏览器缩放；但 [`index.html`](https://github.com/lxy0714/human-history-atlas/blob/main/index.html) 的 viewport 是 `width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover`，**禁止移动端双指缩放**，对低视力用户不友好，属于明确可改进点。桌面浏览器 Ctrl+加号可能仍可用，本 Wiki 未测 200% 重排。
- **建议：** 移除 `maximum-scale=1.0`/`user-scalable=no`，至少允许到 200% 缩放并验证不裁切；把高频注记提高到 12px 左右，图表移动端用更少标签/可展开数据表；提供应用内字号预设（正文/标题同比例）并用 `rem`；不用纯视觉截断隐藏完整信息（可加 title/展开）。

### 4. 颜色不是唯一信息【源码】

- **做得好的：** 底部 Tab 有文字+图标+红色顶线+位移+`aria-selected`；侧栏当前时代有左边框+背景+`aria-current` 缺失但文本可辨；文明筛选激活用背景/边框变化；题库对错有文字、颜色、解析；筛选计数用数字；标签多带文字；全量关系图用形状+大小+颜色并支持图例（未验证读屏）。
- **仍偏依赖颜色：** 地图节点与图例主要用 10 种文明颜色，底图复杂；缩放/图例面板中的小圆点没有图案/形状区分；排行榜条与“金银铜”角主要靠颜色；部分专题激活标签只剩文字变金/加亮。**建议**为文明叠加不同形状/纹理或字母、图表提供数值标注与图例排序、确保色觉缺陷模拟下仍可区分。

---

## 六、响应式布局与移动端

### 1. 断点与判定【源码】

| 机制 | 值 | 使用处 |
|---|---|---|
| JS 移动判定 | `window.innerWidth < 768`；媒体查询 `(max-width: 767px)` | [`hooks/use-mobile.ts`](https://github.com/lxy0714/human-history-atlas/blob/main/src/hooks/use-mobile.ts)，驱动侧栏 Sheet、底部 Tab、地图/放映机/详情等移动分支 |
| Tailwind 变体 | 默认 `sm:` 640px、`md:` 768px、`lg:` 1024px、`xl:` 1280px（未见自定义 breakpoint token） | 全站类名：非 `ui/` TSX 中 `md:` 出现约 230 处，`sm:`约 20，`lg:`约 12，`xl:`约 1；主要是 `md` 切换 |
| 自定义 CSS | `@media (max-width: 768px)` | `tailwind-theme.css`：竖排正文高度、地图 attribution 上移、Leaflet 缩放按钮放大到 44×44 |

> 边界：恰为 768px 时 JS `useIsMobile` 为 false（当桌面），但 Tailwind `md:` 已生效、自定义 `max-width:768px` 也仍生效。一像素宽的断言窗口可能让某些自定义移动规则与桌面分支同时成立，建议统一为 `max-width:767px` 或 Tailwind 变量。

### 2. 桌面 → 平板 → 手机

| 区域 | 桌面/宽屏 | 平板（768–1023px，静态推断） | 手机（<768px） |
|---|---|---|---|
| 顶栏 | 左侧 Logo，桌面搜索 `md+`；主视图导航 `lg+`；筛选、语言、主题、放映机、随机、快捷键图标、播放等 `md+` | 搜索、筛选、图标按钮出现；主视图导航仍 `hidden lg:flex` | 汉堡菜单、搜索 Sheet、筛选 Popover、语言、主题；其余收进“更多”下拉（播放、速度 0.5/1/2x、随机、放映机）。可点区域有 `h-11 w-11`、`h-10 w-10` 混用 |
| 主视图切换 | `lg+` 顶栏四项 | **同时缺少顶栏导航（需 ≥lg）与底部 Tab（仅 isMobile）**；源码中唯一 `setViewMode` 的导航调用在顶栏按钮，另只有随机探索、搜索节点、图鉴跳转等间接切换。疑为 768–1023px 的导航缺口，需真机/模拟实测确认 | 底部固定 Tab 四项，`h-12` 内部行＋底部安全区 padding；顶栏“更多”负责放映机等 |
| 左侧时代目录 | `<aside>` 常驻，展开 `w-60`（240px）或折叠窄轨 `w-14`（56px）；折叠状态持久化 `history-sidebar-collapsed`；每时代展开后最多列 20 个节点，其余显示“还有 N 个” | 同桌面 | 默认不占位；点顶栏目录或筛选等打开左侧 `Sheet`，宽 `w-72`（288px），列满高度，选节点后自动关侧栏；目录头有筛选折叠、关闭按钮 |
| 底部时间滑块 | 单行：播放、当前范围、自定义双把手轨道、缩放；固定在底部 `z-30` | 按桌面布局（`md+`），但主视图导航缺失问题同上 | 默认折叠为一行（播放图标、当前时代、起止年、展开箭头）`min-h-[44px]`；展开出现缩放按钮 `h-10 w-10` 和轨道；`sticky bottom-[72px]` 浮在 Tab 上方；点击外部收起；展开时 padding-bottom 为 `8px+56px` |
| 主内容与滚动 | `main` padding `md:p-5 lg:p-6`，高度受视口约束 `overflow-hidden`，各视图内部滚动 | 桌面 padding | `main p-3 pb-0`；ListView 底部留白 `pb-36`，专题馆 `pb-44`＋`scrollPaddingBottom: calc(56px + env(safe-area-inset-bottom))` 防底部遮挡 |
| 详情节点 | 桌面自写侧面板；含微型纵向标尺、竖排切换等 | 同桌面 | `isMobile` 改为底部抽屉 `h-[85vh]`、圆角顶部、拖动条只是装饰；内容内部滚动；抽屉 `z-50` 在底部 Tab 之上盖住 |
| 地图 | 顶部有图例/路线按钮在面板内展开；标记点击弹窗；侧边图层/路线面板 | 桌面分支（按 isMobile 判断） | 图例改为左侧 `Sheet`；该移动分组不再渲染顶部的「路线」按钮（路线动画仍可由图层控制开关开启）；节点/聚合弹窗改为底部上滑面板（`max-h-[70vh]/[75vh]`）；attribution 设 `font-size:10px`、`opacity:.65`、`max-width:60vw`、`margin-bottom:128px` 避让；缩放按钮 CSS 放大到 44px。地图容器有 `isolation:isolate` 防层叠逃逸 |
| 历史放映机 | 全屏 Portal；左上大年号，右上文明 Select 与退出；右侧 `w-72` 竖向事件流（最高 45vh，最多近 30 条）；底部控制条（进度 Slider、重置/上一时代/播放/下一时代/速度、7 个时代跳转点） | 桌面分支；仍是全屏地图叠层 | 隐藏右侧事件流，改在底部控制条上方显示**横向可滑动事件条**，只显示最新 5 条；控制条全宽、控件 `h-11 w-11`；顶部年号 `text-4xl md:text-5xl`；时代跳转点在手机只显示小圆点（文字 `hidden md:inline`），全屏控件密集但作者记录了控件放大到 44px；实际遮挡/安全区未实测 |
| 各专题 | 多为响应式网格 `sm`/`md`/`lg` 列数变化；宽表用横向滚动；对比 A/B 桌面并排 | 随容器宽度由 md 决定；若主视图导航确实缺失，打开后仍可内部操作 | 比较页改成 A/B 两个文字按钮切换正文；图谱容器 `h-[60vh] min-h-[400px]`；ECharts 画布固定高度由容器决定；部分图表文字仍按桌面字号 9–12px，易拥挤 |

### 3. 安全区（safe-area）与底部遮挡【源码】

- `viewport-fit=cover` 已开启，为刘海/圆角屏扩展绘制区。
- 显式读取 `env(safe-area-inset-bottom)` 的只有两处：`BottomTabBar` 的外层 padding（`calc(8px + env(safe-area-inset-bottom))`）与 `SpecialHall` 容器的滚动内边距（`calc(56px + env(safe-area-inset-bottom))`）。`TimeSlider` 的移动 padding 用固定 `56px`、`ListView` 用固定 `pb-36`，详情抽屉底部、放映机底部、地图移动弹窗未直接加安全区变量。【风险/待实测】在带 Home 指示条的设备上，底部控件可能贴边或与横条重叠。**建议**抽出统一的 `--safe-bottom` 并用于所有固定/粘性底栏与弹层。

### 4. 触控目标与手势【源码】

- **已见 ≥44px 的例子（按类名静态读取，不是实测像素）：** 顶栏移动端菜单/搜索/更多 `h-11 w-11`（44）、语言/主题触发器 `h-11 w-11`（md 缩小）、筛选按钮同；底部 Tab 高 48px 的拉伸按钮；放映机主要控制按钮 `h-11 w-11`、文明 Select `h-11`；Leaflet 缩放按钮 CSS `44×44`；TimeSlider 拖拽热区 `h-11 w-11`。
- **同时存在明显更小的目标：** 侧栏文明/分类筛选胶囊 `px-2 py-0.5 text-[10px]`；移动抽屉里筛选折叠按钮 `h-7`、关闭/收起 `size-8`（32px）；搜索清除 `h-9 w-9`（36px）；地图/详情关闭按钮可见 `h-9 w-9`/`size-8`；时间滑块展开后的缩放按钮 `h-10 w-10`（40px）；放映机移动端 7 个时代跳转点只有 8px 圆点目标；图层控制关闭 `h-6 w-6`（24px）；大量专题标签、小按钮 `text-[10px]`/`py-0.5`/`py-1`；冷知识整卡与多条 `div onClick` 可点但没有按钮最小尺寸约束。
- **文档口径：** README/PRODUCT 写“移动端热区 ≥44×44”，CHANGELOG 写“扩大热区至 ≥44×44，靠 padding 不放大图标”；但 ABOUT「尚未完成」与 CHANGELOG「已知待办」明确说**全站移动端 <44px 热区普查未完成**。两句话并不完全冲突——作者可能指重点控件已扩大，全站尚未审完；读者不应把“≥44”理解为已逐控件验收。本 Wiki 的类名抽查也只说明“有达标也有未达标候选”，精确尺寸需浏览器量测。
- **手势：** `TimeSlider` 使用 Pointer Events 并 `touch-none`；时间轴双指捏合缩放用 `touchstart/move`（`passive:false`）；`RelationshipGraph` SVG 支持单指拖动与双指缩放；地图由 Leaflet 拖拽/触摸缩放；放映机进度用 Radix Slider；这些指针手势均无单击替代？部分有缩放按钮、键盘可通过原生控件。**建议**统一移动端热区至少 44×44 CSS px 并留 8px 间隔，尤其图谱节点、底部 Tab、弹层关闭与时间滑块。

---

## 七、源码、文档、未验证事项一览

| 事项 | 源码/文档现状 | 归类与建议 |
|---|---|---|
| `<html lang>` 随语言切换 | **源码已经实现**：[`src/i18n/index.tsx`](https://github.com/lxy0714/human-history-atlas/blob/main/src/i18n/index.tsx) 约第 201–205 行 `useEffect` 把 `document.documentElement.lang` 设为 `zh-CN` 或 `en`。但 ABOUT.zh-CN 与 CHANGELOG 未发布待办仍写“切到英文后 lang 停在 zh-CN，尚未修复” | 【文档滞后＋运行待验】不要照抄旧文档为现状；建议作者同步文档并浏览器确认 effect 在切换后即时更新。另语言代码用 `en` 而非 `en-US`，符合 HTML 但若读屏词库细分可考虑 `en-US` |
| 跳转主内容链接 | 源码搜索未见 skip link/“跳到主内容” | 【源码缺口】建议在 DOM 首部加可视焦点跳转链接，目标 `main` 可聚焦 |
| 全局焦点轮廓 | 有全局金线；浅色主题估算低于 3:1；components 另带 ring | 【风险】建议改用 var(--ring) 并实测五主题 |
| 减弱动态 | CSS 两处＋3 个 JS 模块；Framer Motion 未统一接入；无设置项 | 【部分实现】建议 MotionConfig、动效开关与手动验证 |
| 全站 44px 热区 | 重点控件有；文档承认普查未完成；类名抽查发现大量小目标 | 【部分实现/待改进】建议跑自动量测并修小目标 |
| 屏幕阅读器与读屏实测 | 仓库无测试直接断言 a11y 树；本 Wiki 也未做；翻译进度/CHANGELOG 明说专题内部、详情长文区、移动底部 Tab 尚未逐个英文态 DOM 实测 | 【未实测】不能声称通过；建议人工 NVDA/VoiceOver/TalkBack 抽测主流程 |
| 键盘快捷键完整工作流 | 全局 hook 可读；P 不存在；Space/R 不避交互控件；TimeSlider 无键盘；详情焦点管理缺 | 【源码缺口/风险】见下清单 |
| 对比度作者实测 | 文档自称 alpha 合成实测 3:1，有测量脚本 | 【文档声称】本 Wiki 未运行，仅做 token 静态估算，结果在某些配对偏低，建议复测并公开明细 |
| 移动 Safari/旧浏览器等兼容 | 依赖 `env()`、`100dvh`、动态视口、Web Animations 等现代特性 | 【未实测】本次无多设备验证 |

---

## 八、改进建议清单（全部为建议，非已实现）

1. **缩放与字号：** 移除 `user-scalable=no`/`maximum-scale=1.0`，目标 200% 缩放不丢内容；为 `.text-[9px]/[10px]/[11px]` 做清单，正文/说明不低于可读下限；提供“字号：标准/大/特大”设置，持久化到本地，并测试 ECharts/Leaflet/固定高度容器的重排。
2. **键盘化自定义控件：** 将 `TimeSlider` 把手改为真正的双滑块（`role="slider"`、`tabIndex=0`、`aria-valuemin/max/now/valuetext`、方向键/Home/End/PageUp/Down），或直接采用 `input[type=range]`/Radix Slider；把可点击 `div` 改为 `button` 或补 `role="button"`、`tabIndex`、Enter/Space；SVG/ECharts 图谱提供可键盘浏览的邻接表或搜索列表。
3. **修快捷键边界：** 仅在 `e.target` 非交互元素（`button/a/input/select/textarea/summary/[role=button]` 等）或使用组合键规则时触发 R；Space 在按钮/滑块/输入上不劫持；放映机打开时暂停全局快捷键或由放映机自己接管（Esc 关闭，Space 控内部播放）；在帮助框加入真实范围说明；为移动端提供快捷键帮助或从 toast 移除隐藏按钮指引；删除不实的 P 提示或真正实现 P。
4. **模态焦点一致性：** 给节点详情面板加初始焦点、Tab 陷阱、关闭回焦与背景 `inert`/滚动锁；给放映机加 Esc；移动端搜索 Sheet 的按钮补 `aria-label`，本地化库生成的 sr-only “Close”；给表单/Select 完善可见 label。
5. **对比度：** 全局 outline 使用主题 `--ring` 或更醒目的双环；逐主题实测 muted/primary/禁用/占位符/半透明叠加色；浅色主题避免用低对比金色做小号正文；图表配色不要只靠细线。
6. **动效：** 全局接入减少动态偏好；为纯 CSS 动画和 Framer Motion 写回归检查；为选择在系统 reduce 下的用户提供手动覆盖；放映机、翻牌、弹簧抽屉在 reduce 用无位移替代。
7. **响应式补洞：** 在 768–1023px 提供可见主视图切换（可让底部/顶栏导航在 `md` 出现或调整 `lg` 断点）；统一 768px 的 JS/CSS 边界；给 320px 窄屏、横屏手机、平板竖屏做真实检查；底部固定层统一安全区；把放映机移动端小圆点热区扩到 44px 并保留文字或 `aria-label`。
8. **读屏动态：** 为加载失败之外的保存成功、答题结果、测验得分、年份变化摘要、翻牌展开、筛选结果数量加适度 `aria-live`（避免年份高速播放时刷屏）；给图例/图表提供文字摘要或数据表；检查标题层级。
9. **建立验证基线：** 引入 axe-core 等自动扫描（只能抓部分问题）＋人工键盘走查（关闭鼠标，完成切换视图、开详情、关详情、拖动时间、搜索、测验、开合菜单、放映机进出）＋NVDA/VoiceOver/TalkBack 试读＋五主题×中英×五个宽度（如 390/768/1024/1280/1440）矩阵；记录真实结果而非只列功能。

---

## 九、相关页面

- 产品视觉与主题语境：[功能与设计](Features-and-Design)
- 快捷键的游客视角与四种视图：[四种阅读方式](Four-Ways-to-Explore)
- 专题内部组件逐项说明：[专题馆全景参考](Special-Topics-Reference)
- 已知项目的诚实边界与作者声明：[许可与局限](Licensing-and-Limitations)、[史实准确性、内容来源与纠错流程](Accuracy-and-Sources)
