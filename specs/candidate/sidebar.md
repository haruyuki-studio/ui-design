# Sidebar（侧栏）— 组件规格（candidate）

- **状态**：candidate · **来源**：shadcn Dashboard 提取（截图抓取 2026-12-24）

## 变体

| 变体 | 说明 | 证据 |
|---|---|---|
| `default` | 固定宽侧栏（无折叠，桌面端）| [截图测量] |
| `collapsible` | 可折叠为图标栏（参考站无；1024 视口需要）| [决策] |

## 尺寸与结构

- 宽 `--sidebar-width` 256px [截图测量]
- 背景 `--color-bg-sunken`（#F9F9F9/#171717）[截图测量]
- 右边框 1px `--color-border` [截图测量]
- nav 项：高 36（h-9），间距 8，文字 14px，圆角 6 [截图测量]
- 分组标签：12px fg-muted（Home / Documents）[截图测量]
- 底部用户行：头像 + 名字 + 邮箱，与最后一组 nav 间距 24 [截图测量]

## 状态矩阵

| 状态 | 表现 | 证据 |
|---|---|---|
| default | 见上 | [截图测量] |
| hover（nav 项）| **未获取**（静态截图）。规格：背景 bg-selection（#E4E4E7/#262626） | [推断] |
| focus-visible | **未获取**。规格：2px ring，offset 2px | [推断] |
| active（当前页）| **未获取**。规格：背景 bg-selection + 文字 fg-primary + 左侧无指示条（背景差已足够）| [推断] |
| disabled | 文字 fg-muted 50% 透明，不可聚焦 | [决策] |
| error / loading | 不适用（导航静态）| — |

## 约束与用法

1. 侧栏不滚动（内容多时内部滚动，底边框用户行固定）。[决策]
2. 分组标签只一级——不做二级导航；深层级用页面内 Tabs 或面包屑。[决策]
3. 1024 视口下优先压主内容区 padding，侧栏保持 256 不变；<1024 才启用 collapsible。[决策]
4. active 态靠背景差识别，禁止再加左侧指示条（与表格 selected 的指示条语义区分：表格行选中是一次性状态，导航 active 是持续状态，两者视觉手段不同）。[决策]
