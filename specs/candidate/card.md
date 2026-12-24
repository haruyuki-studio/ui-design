# Card — 组件规格（candidate）

- **状态**：candidate · **来源**：shadcn Dashboard 提取（截图抓取 2026-12-24）· **证据来源标注同 tokens/candidate/shadcn-dashboard-extraction.md**

## 变体

| 变体 | 说明 | 证据 |
|---|---|---|
| `default` | 1px 边框卡片，白底（明）/ #171717 底（暗）| [截图测量] |
| `flat` | 无边框，仅靠背景差（sunken 页面底 + 白卡片）| [决策]（适配更复杂页面）|
| `interactive` | 可点击卡片（整卡为一个操作）| [推断]（参考站 Dashboard 未出现，管理后台常见需求）|

## 尺寸与结构

- 圆角 `--radius-lg`（8px）[截图测量]
- 边框 1px `--color-border` [截图测量]
- 内 padding `--space-6`（24px）[截图测量 + 推断]
- 卡片间距（KPI 行）`--space-8`（32px）[截图测量]
- 阴影：无（`--shadow-none`）[截图测量]

## 状态矩阵

| 状态 | 表现 | 证据 |
|---|---|---|
| default | 见上 | [截图测量] |
| hover | **未获取**（静态截图未捕获；KPI/图表/表格卡片本身不可点击，参考站无 hover 变化）。`interactive` 变体要求：背景明度 -4% + `border-strong` | [推断] |
| focus-visible | **未获取**（参考站卡片不可聚焦）。`interactive` 变体要求：2px ring，offset 2px | [推断] |
| active | **未获取**（同上） | [推断] |
| disabled | 不适用（卡片为容器，无禁用语义；禁用由内部控件表达）| — |
| error | 不适用（错误状态由卡片内元素表达，卡片本身不变红）| [决策] |
| loading | 骨架屏：结构占位（标题条 + 内容区灰块），用 `--color-bg-sunken` 填充，禁止 spinner（卡片是容器，spinner 语义不明）| [决策] |

## 约束与用法

1. 卡片不做阴影；深度感靠背景层次（暗色下 card 与 base 拉开一档）。[决策]
2. 同一行 KPI 卡片等宽，间距 32。[截图测量]
3. 卡片内不再嵌套卡片；需要分组用分隔线（`--color-separator`）。[决策]
4. `interactive` 变体必须整卡可点（含 cursor、键盘 tabindex），hover 不得只变颜色。
