# Flutter 分支（app-design 正文迁入）

### Flutter 分支

#### 主题系统
- `MaterialApp` → `ThemeData`；需 iOS 原生控件时用其 `cupertinoTheme` 参数（配 `MaterialBasedCupertinoThemeData` 可调和两套主题）。纯 iOS 风格应用可用 `CupertinoApp` + `CupertinoThemeData`
- 颜色：`ColorScheme` 命名 Token（primary/secondary/surface/background/error + 自定义命名色）
- 字体：`TextTheme` 配置 Display/Body/Utility 角色，`GoogleFonts` 或自定义 asset
- 圆角/阴影/间距：统一在主题系统（`ThemeData` 或 `CupertinoThemeData`）中定义，不硬编码到 Widget

#### 签名元素库（至少选一个作为全屏记忆点）
- **Hero 动画**：`Hero` 跨屏过渡，配合 `animations` 包（`SharedAxisTransition`/`FadeThroughTransition`）承载主题叙事
- **SharedAxis 转场**：页面切换的轴向运动，暗示信息层级
- **CustomPainter**：自定义绘制（签名图形、分隔线、背景纹理）
- **CustomPainter 定制插图**：按哲学层 §贴图规范 槽位生成（仅限氛围类槽位：hero/空态插画/品牌故事页/引导页，禁 emoji 当图标），回退单位按角色
- **Haptic 反馈**：关键操作配合 `HapticFeedback`，触觉即签名
- **Shimmer/渐变环境光**：克制的背景氛围动画

#### Flutter 俗套清单（Brief 明示要才用，否则换自由轴）

| 俗套 | 特征 | 何时可用 |
|------|------|----------|
| Material3 紫 | 紫色 primary + 浮动按钮 + 卡片列表 | 内部工具/B 端且 Brief 点名要 |
| 默认 Scaffold | 蓝色 AppBar + ListView + 白色背景 | 原型验证阶段且 Brief 点名要 |
| 圆角卡片堆砌 | 全页 16px 圆角卡片 + 灰色背景 | 电商/社交且 Brief 点名要 |

#### Flutter 质量自检（在哲学层通用清单之上）
- [ ] 主题系统统一（`ThemeData`/`CupertinoThemeData`）：无硬编码颜色/字号/间距
- [ ] 暗色模式：走**语义重映射**（哲学层色彩映射表），**不是 `brightness` 反转**；不自造纯黑纯白
- [ ] 无障碍：`Semantics` 包裹关键交互、`ExcludeSemantics` 去除装饰
- [ ] 性能：避免不必要 rebuild（`const` Widget、`RepaintBoundary`）
- [ ] 表单：错误态以文本 + `FocusNode` 驱动焦点，占位符不作标签（回指 3.3.1/3.3.2）
- [ ] 平台适配：单屏内不混两种设计语言（App 根主题经 `cupertinoTheme` 调和不算混用）
- [ ] 安全区：`SafeArea` 处理刘海/底部横条
- [ ] 对齐与栅格：padding 全走栅格；单对齐轴；数值列右对齐；无逐屏 magic number
- [ ] 组件唯一：控件只有一处定义；`control-size` 与命中区合规；状态集齐（含 empty/loading/error）
- [ ] 跨页与衔接：Scaffold 槽位一致；当前态同位；转场走系统；返回恢复状态
- [ ] 按钮位/标准单：主 CTA 唯一常驻，层级按位序/间距/字号
- [ ] 色号字号：标准单存在且全页同值，色号/字号/控件档未超单
- [ ] 图标/插图：按哲学层风格生成分支（白名单生成/黑名单固定/角色级回退），16px 三判据见哲学层 §图标规范·风格生成分支
- [ ] AI：涉及生成式 AI 的界面已过哲学层 §交互规范 · 生成式 AI 交互基线（标识 / 可编辑·撤销·重试 / 不可逆先确认 / 不确定标注 / 等待 / 多版本 / 隐私）；无 AI 功能则跳过
- [ ] AI 指纹与排印：无 Brief 依据时未命中 chrome 级指纹；标题无单词级强调、标签非全大写、行长符合 §排印 treatment（含衬线例外）、双 family 可辨（回指哲学层 §AI 指纹 / §字体规范 · 排印 treatment）
- [ ] 首跑与落点：图标无占位、启动屏无白闪、引导可跳过；主操作在拇指可达区（哲学层 §交互规范 · 首跑与冷启动 / §布局与对齐）
