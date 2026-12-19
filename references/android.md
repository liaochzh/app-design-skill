# Compose 分支 · android（app-design 正文迁入）

### Compose 分支

#### 主题系统
- `MaterialTheme` / 自定义 `CompositionLocal` 注入主题 Token
- 颜色：自定义 `ColorScheme`（primary/secondary/surface/background + 自定义命名色）
- 字体：`Typography` 配置 Display/Body/Utility 角色
- 形状/间距/阴影：统一在 `Shape` / `Spacing` 对象中定义

#### M3 平台事实（2026）
- **Compose-first**：新 Android 项目默认 Compose；Material Views 1.14 为**最后一个 stable 发布**（官方 "all in on Compose"），此后仅维护。Material Compose **1.5.0 已于 2026-11-18 转 stable**（2026-12-17 核读：稳定版 1.5.0 / alpha 1.6.0-alpha03）：Expressive theming 毕业、多数 Expressive 组件（TopAppBar 家族、ButtonGroup、SplitButton、ToggleButtons、expressive 按钮 / menu / FAB、FloatingToolbar 系列、list item、motion scheme 等）已转 stable 可作默认位；仍标 experimental 的（`LoadingIndicator` / `ContainedLoadingIndicator` / `LoadingIndicatorDefaults` / `PullToRefreshDefaults.LoadingIndicator` / `MaterialShapes` + `toShape`/`toPath` / `AppBarWithSearch` / `AppBarWithSearchColors` / `Modifier.carouselParallaxScrollEffect` / 独立静态 `BottomSheet`）仍不得作默认位；新增 `material3-ripple` 工件 + inset focus rings。Nav3 最新 stable `1.2.2`（2026-11-18）；`1.3.x` 仍 alpha（1.3.0-alpha07，2026-12-16 核 androidx releases）；Material3 Adaptive 最新 stable `1.3.0`（2026-08-12）。
- **spacing token**：M3 Expressive layout system 提供 8dp 基准 spacing token，可编程适配设备/密度；自定义 `Spacing` 应与 8dp 基准对齐。
- **Type scale**：支持按语言文字高度类别自适应行高；不要用固定行高覆盖，除非 Brief 明确要求。
- **Styles API**（Compose `@Experimental`；foundation 1.12+ / BOM 2026.04.01 起可用，Material 组件原生 style 参数官方称 future releases、截至 2026-10-26 未点名版本，2026-12-17 复核 1.5.0 release notes 仍未点名）：`StyleState` 驱动按压 / 选中 / 悬停态，替代样式参数（padding / 颜色）并避免重组；**不替代 modifiers**（布局 / 手势 / 语义仍归 modifier），实验期不挤掉 stable 默认位（边界见哲学层 §平台设计语言硬规则·M3）。

#### 签名元素库
- **AnimatedVisibility + Enter/ExitTransition**：克制的显隐动画
- **Custom Composable + Canvas**：签名图形/分隔线/背景纹理
- **Canvas 定制插图**：按哲学层 §贴图规范 槽位生成（仅限氛围类槽位：hero/空态插画/品牌故事页/引导页，禁 emoji）
- **HapticFeedback**：触觉反馈即签名
- **Shared Transition**（Compose 1.7+）：跨屏共享元素过渡
- **InfiniteTransition**：环境氛围动画

#### Compose 俗套清单

| 俗套 | 特征 | 何时可用 |
|------|------|----------|
| Material3 紫 | 紫色 primary + FAB + 卡片列表 | 内部工具/B 端且 Brief 点名要 |
| 默认 Scaffold | TopAppBar + LazyColumn + 白色背景 | 原型验证且 Brief 点名要 |
| 全圆角卡片 | 16dp RoundedCornerShape + 灰色背景 | 电商/社交且 Brief 点名要 |

#### Compose 质量自检（在哲学层通用清单之上）
- [ ] 主题统一：无硬编码颜色/字号/间距，全部走 MaterialTheme/CompositionLocal
- [ ] Dark Theme：走**语义重映射**（哲学层色彩映射表），**不是 `darkColorScheme` 反转**
- [ ] 无障碍：`contentDescription`、`semantics` 覆盖关键交互
- [ ] 表单：错误态以文本 + `focusRequester` 驱动焦点，占位符不作标签（回指 3.3.1/3.3.2）
- [ ] 性能：`remember` / `derivedStateOf` 避免不必要 recomposition
- [ ] Material3 规范：遵循 M3 指南，不混 iOS 风格
- [ ] 系统栏与键盘：`enableEdgeToEdge` + insets 避让，细则见「形态与共存」小节
- [ ] Predictive Back：返回走系统回调，不消费返回事件做业务逻辑
- [ ] Dynamic Color：仅作可选系统层，关掉后品牌识别仍成立
- [ ] Styles API：选用时样式参数走 Style，布局 / 手势 / 语义仍走 modifier；不作 stable API 的默认替代
- [ ] 对齐与栅格：padding 全走栅格；单对齐轴；数值列右对齐；无逐屏 magic number
- [ ] 组件唯一：控件只有一处定义；`control-size` 与命中区合规；状态集齐（含 empty/loading/error）
- [ ] 跨页与衔接：Scaffold 槽位一致；当前态同位；转场走系统；返回恢复状态
- [ ] 按钮位/标准单：主 CTA 唯一常驻，层级按位序/间距/字号
- [ ] 色号字号：标准单存在且全页同值，色号/字号/控件档未超单
- [ ] 图标/插图：按哲学层风格生成分支（白名单生成/黑名单固定/角色级回退），16px 三判据见哲学层 §图标规范·风格生成分支
- [ ] AI：涉及生成式 AI 的界面已过哲学层 §交互规范 · 生成式 AI 交互基线（标识 / 可编辑·撤销·重试 / 不可逆先确认 / 不确定标注 / 等待 / 多版本 / 隐私）；无 AI 功能则跳过
- [ ] AI 指纹与排印：无 Brief 依据时未命中 chrome 级指纹；标题无单词级强调、标签非全大写、行长符合 §排印 treatment（含衬线例外）、双 family 可辨（回指哲学层 §AI 指纹 / §字体规范 · 排印 treatment）
- [ ] 首跑与落点：图标无占位、启动屏无白闪、引导可跳过；主操作在拇指可达区（哲学层 §交互规范 · 首跑与冷启动 / §布局与对齐）
