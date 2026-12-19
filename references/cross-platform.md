# App 平台实现层 · 跨端通用（app-design 正文迁入）

### 栅格与对齐
- 栅格：8pt 基准 + 4pt 半档；同屏 padding 只用栅格值。
- 同容器单对齐轴；左右边界对齐 `layout/gutter`；跨字号并排按文本基线；数值列右对齐（`tabular-nums` 等价：数字等宽字形）。
- 列表/卡片用统一 `contentPadding`，不逐屏写 magic number；Compose 用 `Arrangement.spacedBy`，SwiftUI 用 `spacing:`，Flutter 用 `SizedBox`/`gap` 统一值。
- 主操作落点：主 CTA 与关键操作落在拇指可达区，不得只放在顶部角落；判据与命中区口径见哲学层 §布局与对齐（本文件不重复数值）。

### 组件基线落地
- 一类控件只有一处定义（`ThemeExtension` / 自定义 `ViewModifier` / Flutter `ThemeData` 组件主题）；页面只组合与选变体。
- `control-size`：44 / 48 / 56（pt / dp）；命中区域 ≥ §触达尺寸 取最严值，视觉小于命中区时补 padding。
- 圆角角色 surface / control / pill，取值来自主题，不在 Widget/View 内写字面值。
- 状态集按适用：default / hover（指针设备）/ focus / pressed / disabled / loading / error；数据视图另需 empty / loading / error。
- 语义固定写法：表单 → 字段 + 可见标签；选项集 → 分段控件；危险操作 → 确认弹窗；空数据 → 空态 + 下一步。

### 跨页骨架
- Scaffold 槽位固定（topBar / content / bottomBar|rail），高度与内边距入主题；不使用逐页自定义高度。
- 导航形态随宽度切换（bottomBar → rail → drawer），当前态同位置同视觉。
- 跨页不变量：品牌标识、主导航、主 CTA、帮助入口，同位同尺寸同顺序。

### 页面衔接
- 层级模型 push / modal / replace / reveal；转场用系统默认（`NavigationStack` / Compose Navigation），不自造参数。
- 共享元素每次 1 个（`matchedGeometryEffect` / Shared Transition）；无转场时信息完整。
- 返回恢复滚动、筛选、已填输入；Predictive Back 走系统回调。
- Reduce Motion / 移除动画时降为瞬时。

### 兼容与系统下限
- 下限声明：iOS 17+ / Android 10+；低于下限只保可用不保视觉。
- API 分支用 `#available` / `Build.VERSION`，不用型号或屏宽判断。
- 验证矩阵：360dp / iPhone SE / 标准 / 大屏 / 平板 × 系统字号 130% / 200% × 深色 / 浅色；未测写 N/A + 理由。
- 真机取证交 `debug-loop`，交付只贴预览/模拟器抽样截图清单。

### 跨端系统落地（消费哲学层系统层，先于分支选择读）

#### 三层 Token 映射到主题系统
- Primitive → 主题系统内的原始数值（不进组件）
- Semantic → `ColorScheme` / `Color` 命名色 / `MaterialTheme.colorScheme`（`surface`/`onSurface`/`error` 等角色名）
- Component → Widget 只消费角色名，**禁止硬编码色值/字号/间距**
- 全局层 Token 一次定；产品层覆盖须说明

#### 字号单位（最易错）
- iOS 正文 **17pt**（不是 16）；支持 Dynamic Type，不锁死字号
- Android 单位必须用 **`sp`**（不是 `dp`）；支持 Font Scale
- 移动端**不使用** `clamp()` 视口缩放

#### 高度（Elevation）
- Android M3：`tonalElevation`（改**表面色**）与 `shadowElevation`（改**投影**）**分离**，M3 方向是 tonal

#### 暗色 = 语义重映射，不是反转
- 走哲学层「色彩规范」的语义映射表；**禁止**把亮色 token 直接反转
- 本 skill 三分支（Flutter/SwiftUI/Compose）的自检项已同步为「语义重映射」

#### 平台设计语言硬规则（消费哲学层，不可违反）
- **iOS Liquid Glass（iOS 26+）**：玻璃只用于导航层，**禁止内容层、禁止玻璃嵌套玻璃**（例外：内容层的滑块 / 开关等瞬态交互控件仅在操作瞬间呈现玻璃外观，非常驻——细则见哲学层 §平台设计语言硬规则 · Apple）；文字永远在实色层，不压玻璃；Reduced Transparency / Increased Contrast / Reduced Motion 自动生效
- **iOS 全屏背景（iOS 26+）**：铺满屏的背景图延伸到 sidebar / toolbar / tab bar 之下；被压住关键内容时用系统 `backgroundExtensionEffect`（SwiftUI `.backgroundExtensionEffect()` / UIKit `UIBackgroundExtensionView`），**不自绘镜像 / 模糊 / 渐变遮罩**（判据与场景区分见哲学层 §平台设计语言硬规则 · Apple）
- **Android Material 3 Expressive**：形状**克制使用**（官方警告滥用致混乱）；弹簧物理动效取代标准 easing
- **iOS SF Symbols**：渲染模式显式且同界面单一（monochrome / hierarchical / palette / multicolor），状态变化仍走填充度
- **触觉（iOS/Android）**：只做结果确认 / 警告 / 选择三类，不绑装饰动画（签名靠位置与节奏，不靠震动时长）

#### 跨端 AI 基线（消费哲学层 §交互规范）
- 明确标识 AI 参与、结果可编辑 / 撤销 / 重试、不可逆操作先确认、可能出错的内容不作确定事实呈现、意图模糊给多版本、等待用具体进度文案、隐私端侧优先（完整 7 条见哲学层 §交互规范 · 生成式 AI 交互基线，本文件不重述）；无 AI 功能则跳过

#### 自适应布局（消费哲学层 §自适应布局）
- 分支按**窗口尺寸类**而非机型或物理屏宽：Android `WindowSizeClass`（compact / medium / expanded，桌面另有 large / extra-large）、iOS size class（compact / regular；`horizontalSizeClass` / `traitCollection.horizontalSizeClass`）；读窗口宽用 `MediaQuery.sizeOf` / `LayoutBuilder`（Flutter）、`WindowSizeClass`（Compose）；布局分支禁用 `Build.MODEL` / `UIScreen.main.bounds` / UA 判断；窄窗与分屏下主操作不被遮挡、无横滚
- **先选模式再画**：list-detail（主从）/ supporting pane（主 + 辅）/ feed（单列流）择一；导航形态随宽度切换（bottom bar → rail → drawer）——Compose `NavigationSuiteScaffold`（M3 Nav3）/ Flutter `NavigationRail` + `Drawer` / SwiftUI `NavigationSplitView`，**不手写尺寸分支与返回动画**；宽度到 medium 但高度 compact（横屏手机）时不做双栏
- **iOS 不按宽度换导航**：iPhone 全宽都是 TabBar（折叠 iPhone Duo 的系统栏竖排在持握侧，属系统行为，不手写）；iPadOS 18+ 顶部 Tab 条可变形为侧栏——**不做「左侧常驻 rail + 列表 + 内容」旧式三列**；导航形态按平台决定，宽度只决定有没有空间换（Android bottom bar → rail → drawer；iOS 仍 TabBar，iPadOS 18+ 顶部 Tab 条；判据见哲学层 §自适应布局）
- **尺寸类是两维，不挂在方向/机型上**：判定用宽高两个尺寸类，**不读 `UIDevice.orientation` / `Configuration.orientation` 做布局分支**；折叠内屏可能不响应方向请求（只有 bounds 变化），iOS 上按 `horizontalSizeClass` / `verticalSizeClass` 或容器 bounds 判定（Apple Tech Talk 111461）；Android 16（API 36）起 sw≥600dp 窗口忽略 `screenOrientation` / `resizeableActivity` / `min|maxAspectRatio`，别再以锁方向作为大屏策略
- **平板不是放大的手机**：加列 / 加信息 / 加同屏任务（列表 + 详情常驻、侧栏导航），禁止把手机稿等比拉满或只做居中留白；iPadOS 26 自由窗口下 1/3–2/3 宽度不得塌陷，可在 sidebar ↔ tab bar 间变形（`NavigationSplitView` / `TabView` 的新版能力），**布局变更非破坏式**（不重建子树）
- 大屏**加列不加字号**；Dynamic Type / Font Scale 放大时不得靠加大间距补偿（一屏两行即超限）；除显式横向画廊外，`overflow-x` 须在交付说明写出用途
- 滚动驱动动效（`animation-timeline` 等）与 `@supports` 属 Web-only 条款，本文件（App 端）不适用；Web 端渐进取舍见 `frontend-design`（须在 `@supports` 内并保留无动画可读态）

#### 形态与共存（消费哲学层 §形态与共存）
- 键盘与安全区：Android 用 `WindowInsets.safeDrawing` / `imePadding` + `android:windowSoftInputMode="adjustResize"`（edge-to-edge 自 targetSdk 35 强制）；iOS 用 `keyboardLayoutGuide`（`followsUndockedKeyboard` 自 iOS 15；`usesBottomSafeArea` 自 iOS 17）；Flutter 用 `viewInsets` 收键盘
- **安全区逐边读取，不从一侧推另一侧**：四边独立取（`WindowInsets` 各边 / `safeAreaInsets`），折叠机外屏竖持是「右栏 + 底手势条」、内屏竖持是「顶栏 + 底手势条」，两侧数值不对称；侧栏换边时只改避让，不反转内容顺序（数值 owner 见 `product-prototype-generation/constants.js`）
- **安全区分层，不整页内缩**：背景 / 出血层延伸到安全区外（System 背景 / `ignoresSafeArea` / 负 margin）；前景可点元素与文字逐边内缩到安全区内；系统栏 / 手势条区域不参与内容布局、不拿它当间距（判据见哲学层 §形态与共存）
- 折叠按姿态：Compose Material 3 Adaptive `collectFoldingFeaturesAsState()` + `FoldingFeature`（`state` / `orientation` / `isSeparating` / `bounds`）；**无铰链角度**，不写角度分支
- **形态变化不换页、保完整状态项**：旋转 / 分屏拖动 / 窗口缩放 / 折叠开合后滚动位置、已填输入、选中项、播放进度、导航栈保持，不重放首屏动画、不丢焦点；**布局切换不得重建元素树**（跨尺寸类只改容器与排布，不把内容从原父节点摘出再包新容器）；实现载体：Compose `rememberSaveable`、Flutter `PageStorageKey` / `RestorationMixin`、SwiftUI `@SceneStorage`（判据见哲学层 §形态与共存）
- **位移不是重排**：优先调整既有元素 frame（位移）而非改结构——可独立自适应的元素单独位移、协同工作的元素整体位移，**连续滚动内容（文章 / 信息流 / 列表）不位移**；系统容器（action sheet / alert / menu / popover）由系统自动避让，**不手写避让偏移**
- **不 letterbox**：折叠开合 / 旋转 / 窗口缩放后按新可用区域重排，不保留旧比例的上下黑边
- **页面不自绘折痕避让**：系统已内建「半折时把交互元素推离中央」，页面只按 safe area / 保留区（division / occlusion region）逐边内缩；除连续滚动内容外交互元素远离折痕；自定义锚定控件用系统 API（SwiftUI / UIKit `ReservedRegion`，iOS 27.1+ 以 SDK 为准）；折痕带只允许出现在外壳预览层（原型），不写死铰链宽度、不自绘遮罩
- 输入：hover / 笔不承载唯一反馈；无指针设备的关键操作与焦点按 `accessibility/platforms/*` 判定
- **共存不抢**：分屏 / 多窗口失焦时不弹模态、不自动播放音视频、不抢输入焦点（后台恢复口径见哲学层 §交互规范 · 边界状态）
- **IME 组合态**：组合期间回车只确认候选，不触发提交 / 搜索 / 校验（行为判据，细则见哲学层 §形态与共存）

#### 国际化与 RTL（消费哲学层 §国际化与 RTL）
- 镜像：iOS 前缘 / 后缘（`leading` / `trailing`）+ `semanticContentAttribute`；Android `start` / `end` + `android:supportsRtl`；Flutter `EdgeInsetsDirectional` / `Directionality`；媒体进度、时间轴等固有方向元素不镜像
- 文案：不写死宽高与按字符截断；标签 `min-width` + 换行；截断保留语义完整（可及名称细则交 `accessibility`）
- 排版：`lang` 驱动断行 / 标点 / 字体回退；CJK 与拉丁混排的字距与行高随语言调整
- 格式：数字 / 日期 / 货币 / 复数走系统本地化 API，双向文本用隔离标记

#### 边界状态（消费哲学层「交互规范」）
- 网络三态区分（无网络/弱网超时/服务端错误）；**空数据 vs 无权限必须区分**
- 低电量检测：iOS `NSProcessInfo.isLowPowerModeEnabled` / Android `PowerManager.isPowerSaveMode()`；触发后禁用非关键动画、动效降到 `motion/fast`，**只减装饰不减功能**
- 后台恢复：iOS `applicationWillEnterForeground` / Android `onResume`（**不阻塞主线程**）；数据新鲜度 5 分钟；**不重放进入动画**
- 长表单草稿本地自动保存；提交/支付**幂等**防重复

#### 触达尺寸（取最严）
iOS 44×44pt / Android 7–10mm / WCAG 24×24px
