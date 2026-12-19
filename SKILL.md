---
name: app-design
description: App 端视觉设计（Flutter / SwiftUI / Compose 原生 UI 的视觉重塑、美化、去模板化）：独特艺术方向、签名元素、平台原生质感，拒绝模板化 AI 风。仅做视觉层；不用于 PRD→原型全流程（用 product-prototype-generation）、不用于无障碍专项审计（用 accessibility）、不用于 Web 端视觉设计（用 frontend-design）。
license: MIT
metadata:
  version: "1.8.4"
  platforms: "flutter,ios,android"
  last-updated: "2026-12-17"
---

# App Design V1.8.4（App 端）

## 触发条件
- 用户要求**重塑/美化/去模板化** App 端 UI：Flutter Widget、SwiftUI View、Compose UI、iOS 设计、Android 设计、移动端原生界面
- 关键词：移动端设计、App 美化、Flutter 主题、SwiftUI 样式、Compose 主题、原生 UI、屏幕视觉
- **仅做 App 视觉层**；Web 端 → 用 `frontend-design`
- **不接 PRD 流水线、后端、部署**；从零产品想法→PRD→原型 → 用 `product-prototype-generation`

## 哲学层引用（开工前必读者）
- **执行本 Skill 前，先读取 `~/.config/opencode/design-spec/references/ui-design-philosophy.md`**，获取设计立场、设计原则、两遍工作法、通用自检清单 + 跨端系统自检清单、输出模板与纪律。
- 本文件只负责 **App 平台实现层**（Flutter / iOS / Android），哲学层内容不在此重复。

### 加载分层（省 token，禁止全量读取哲学层）
- **L0 常驻**：快速决策树 + 四层模型（每次必读；任何任务都须对照俗套校准表）
- **L1 任务相关**：新建界面读 栅格与对齐（含主操作落点） / 组件基线落地 + Token/色彩/字体/间距 + 排印 treatment（跨端条）+ AI 指纹（chrome 级）+ 交互（表单与校验 / 性能预算）；改造读俗套表 + AI 指纹 + 排印 treatment（跨端条）+ 交互（含边界状态 / 表单与校验 / 性能预算）；多端/大屏读自适应布局；多页/衔接读跨页骨架 + 页面衔接；形态/输入读形态与共存；首跑/冷启动读首跑与冷启动；语言/RTL 读国际化与 RTL；涉及 AI 生成 / 改写则读生成式 AI 基线；兼容/机型读兼容与系统下限；图标读图标规范；贴图读贴图规范+合规清单；交付前读交付闸门（记录项回填）
- **L2 参考**：无障碍完整条款 / 额度 / 版本演进 / 反面案例库（仅冲突或审计时读）

## 步骤0：推断优先，不阻断
- 能推断直接采用，不要追问：主题/受众/任务、技术栈（按下方检测规则）、交付形态（单屏/多屏/组件）。
- 仅当缺失会显著跑偏时追问 1 个最关键的。
- 推断假设在最终交付开头 `假设` 一行显式标注。
- **步骤-1（先定标准单）**：`<WORKSPACE>` = 项目根；已有 `<WORKSPACE>/docs/design-standard.md` 直接引用；没有则先出单再画屏，标准单字段见哲学层 §两遍工作法第一遍。

## 技术栈检测（按优先级）
1. **Flutter**：检测到 `pubspec.yaml` → Flutter 分支 → 读 [references/flutter.md](references/flutter.md)
2. **iOS 原生**：检测到 `*.xcodeproj` / `Package.swift` / `*.swift`（无 Flutter）→ SwiftUI 分支 → 读 [references/apple.md](references/apple.md)
3. **Android 原生**：检测到 `build.gradle` / `build.gradle.kts`（无 Flutter）→ Compose 分支（Compose-first；XML Views 仅维护模式）→ 读 [references/android.md](references/android.md)
4. **混合项目**（Flutter + 原生插件）：以 Flutter 为主分支，原生代码跟随 Flutter 主题色/字体
5. **无项目上下文**：追问用户目标平台

## 平台实现层（跨端通用）

跨端通用细则（栅格与对齐 / 组件基线落地 / 跨页骨架 / 页面衔接 / 兼容与系统下限 / 三层 Token 映射 / 字号单位 / Elevation / 暗色语义重映射 / 平台设计语言硬规则 / 跨端 AI 基线 / 自适应布局 / 形态与共存 / 国际化与 RTL / 边界状态 / 触达尺寸）全文见 [references/cross-platform.md](references/cross-platform.md)；三大平台分支（主题系统 / 签名元素库 / 俗套清单 / 质量自检）按上面的技术栈检测选读对应 references。

### App 俗套表（消费哲学层「俗套校准表 · App」）
Expressive 形状滥用 · Liquid Glass 用在内容层（**禁用**）· 渐变胶囊按钮 · Emoji 当图标（**禁用**）· AI 默认 Material 紫。Brief 明示要才用属前者。

## App 端字体加载策略
- **Flutter**：`pubspec.yaml` 声明 `assets/fonts`，`GoogleFonts` 包可运行时加载
- **SwiftUI**：`Info.plist` 声明 `UIAppFonts`，Asset Catalog 注册
- **Compose**：`res/font` 目录声明，`FontFamily` 引用

## 与其他 Skill 边界
- 要走 `PRD→模板渲染` 流水线（多页原型）→ 用 `product-prototype-generation`。
- 要定制视觉身份、单屏/组件级打磨、去 AI 味 → 用本 Skill。两者不混调。
- Web 端视觉设计（HTML/CSS/React）→ 用 `frontend-design`，本 Skill 不覆盖。
- 无障碍专项审计/修复 → 交 `accessibility`，本 Skill 只保底线。
- 视觉产出评审→本 Skill 自检章节；技术方案/架构评审→`design-review`。

## 使用示例
- `美化这个 Flutter 设置页，要有质感` → 检测 pubspec.yaml → Flutter 分支 → 定主题+Token+签名（如 CustomPainter 分隔线）→ 主题系统统一
- `SwiftUI 首页视觉重塑，别像默认模板` → 检测 xcodeproj → SwiftUI 分支 → matchedGeometryEffect 签名+自定义 Shape
- `Compose 列表页去模板化` → 检测 build.gradle → Compose 分支 → AnimatedVisibility 签名+自定义 ColorScheme

## 原型验收条款（消费哲学层 §交付闸门）

App 记录项 5 条（**记录项**，非硬禁令，交付时自检回填）与 Web 淘汰闸门 11 项（无 Brief 依据时命中即淘汰）见哲学层 §交付闸门；本文件不重复。`PRD 即 Brief`。

首跑与落点：首跑三段（图标 / 启动屏 / 引导）与主操作落点为交付自检项，条目名与数值判据见哲学层 §交互规范 · 首跑与冷启动、§布局与对齐（本文件不重复阈值）。

AI：涉及生成式 AI 的界面须过哲学层 §交互规范 · 生成式 AI 交互基线（标识 / 可编辑·撤销·重试 / 不可逆先确认 / 不确定标注 / 等待 / 多版本 / 隐私）；无 AI 功能则跳过。

## 维护说明
- 版本：1.8.4（2026-12-17），哲学层共享 `design-spec/references/ui-design-philosophy.md`（配套 v2.11.1）
- 完整变更历史（v1.1.0 → v1.8.4）见 [references/changelog.md](references/changelog.md)；锚语义与校验（`design-spec/scripts/check-design-spec.py --only anchors`）见该文件与哲学层 §维护说明。
