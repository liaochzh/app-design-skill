# SwiftUI 分支 · apple（app-design 正文迁入）

### SwiftUI 分支

#### 主题系统
- 自定义 `ViewModifier` + `Environment` 注入主题 Token
- 颜色：`Color` 扩展命名色（`Color.brandPrimary`）+ Asset Catalog 支持 Dark Mode
- 字体：`.font(.custom(...))` 注册自定义字体，Dynamic Type 兼容
- 间距/圆角：统一在 `Theme` 结构中定义

#### 签名元素库
- **matchedGeometryEffect**：跨视图几何过渡，承载主题叙事
- **自定义 Shape**：签名图形/分隔线/背景纹理
- **自定义 Shape 定制插图**：按哲学层 §贴图规范 槽位生成（仅限氛围类槽位：hero/空态插画/品牌故事页/引导页，禁 emoji）
- **SensoryFeedback**（iOS 17+）：触觉反馈即签名
- **Phase Animator / Keyframe**：克制的首屏/转场动画
- **Canvas / TimelineView**：环境氛围动画

#### SwiftUI 俗套清单

| 俗套 | 特征 | 何时可用 |
|------|------|----------|
| 系统蓝白 | 系统蓝 + 白色背景 + 默认 List | 原型验证且 Brief 点名要 |
| 默认 NavigationStack | 系统导航栏 + List + NavigationLink | 工具类 App 且 Brief 点名要 |
| 全圆角卡片 | 16px RoundedRectangle + 灰色背景 | 社交/内容类且 Brief 点名要 |

#### 折叠（iPhone Duo）

- 分栏用 `NavigationSplitView`（或 `UISplitViewController`）：内屏常规宽走列表-详情，外屏 compact 回单栏；尺寸类别与机型禁令见「跨端系统落地」小节，不在此重述
- 折痕避让：**页面不自绘折痕带**（跨端条见「跨端系统落地 · 形态与共存」）；优先系统组件（sheet / alert / contextMenu / split view 自动让位），自定义锚定控件用 `ReservedRegion`（iOS 27.1+，以 SDK 为准）
- 跨折痕网格用偶数列 + 外层边距；跨折痕连续内容保持连续滚动（后者为本仓引申，依据见哲学层 §iPhone Duo 的归因行）
- **系统栏竖排在持握侧**：外屏竖持时状态栏 / 灵动岛 / TabBar / toolbar 同处一条侧栏，横持随持握侧换边、内屏竖持无侧栏（哲学层 §Apple · iPhone Duo）。内容按 `safeAreaInsets` **逐边**避让，不写死右侧留白、不按机型判断栏在哪边；侧栏是系统保留区，不放自有控件 / 浮层
- 内屏被 Split View 分成两半时按当前可用宽度降级布局，不假设恒为双栏

#### SwiftUI 质量自检（在哲学层通用清单之上）
- [ ] 主题统一：无硬编码颜色/字号，全部走 Environment/ViewModifier
- [ ] Dark Mode：Asset Catalog 或 `Color(light:dark:)` 双模式
- [ ] Dynamic Type：`.font(...)` 支持系统字号缩放，不硬编码固定 size
- [ ] VoiceOver：`.accessibilityLabel` / `.accessibilityHint` 覆盖关键交互
- [ ] 表单：错误态以文本 + `@FocusState` 驱动焦点，占位符不作标签（回指 3.3.1/3.3.2）
- [ ] iOS HIG：遵循 Human Interface Guidelines，不混 Android 风格
- [ ] 安全区：`.safeAreaInset` / `.ignoresSafeArea` 正确处理
- [ ] SF Symbols：渲染模式显式且同界面单一，状态变化仍走填充度
- [ ] 折叠：无机型判断、无写死折痕宽度；开合与内屏半宽态下分栏不溢出、选中 / 滚动位置不丢
- [ ] 竖排系统栏：外屏竖持时按 `safeAreaInsets` 逐边避让侧栏、无写死右侧留白；侧栏内无自有控件 / 浮层（哲学层 §Apple · iPhone Duo）
- [ ] 对齐与栅格：padding 全走栅格；单对齐轴；数值列右对齐；无逐屏 magic number
- [ ] 组件唯一：控件只有一处定义；`control-size` 与命中区合规；状态集齐（含 empty/loading/error）
- [ ] 跨页与衔接：Scaffold 槽位一致；当前态同位；转场走系统；返回恢复状态
- [ ] 按钮位/标准单：主 CTA 唯一常驻，层级按位序/间距/字号
- [ ] 色号字号：标准单存在且全页同值，色号/字号/控件档未超单
- [ ] 图标/插图：按哲学层风格生成分支（白名单生成/黑名单固定/角色级回退），16px 三判据见哲学层 §图标规范·风格生成分支
- [ ] AI：涉及生成式 AI 的界面已过哲学层 §交互规范 · 生成式 AI 交互基线（标识 / 可编辑·撤销·重试 / 不可逆先确认 / 不确定标注 / 等待 / 多版本 / 隐私）；无 AI 功能则跳过
- [ ] AI 指纹与排印：无 Brief 依据时未命中 chrome 级指纹；标题无单词级强调、标签非全大写、行长符合 §排印 treatment（含衬线例外）、双 family 可辨（回指哲学层 §AI 指纹 / §字体规范 · 排印 treatment）
- [ ] 首跑与落点：图标无占位、启动屏无白闪、引导可跳过；主操作在拇指可达区（哲学层 §交互规范 · 首跑与冷启动 / §布局与对齐）
