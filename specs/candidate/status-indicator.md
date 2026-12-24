# Status Indicator（状态点）— 组件规格（candidate）

- **状态**：candidate · **来源**：shadcn Dashboard 表格 Status 列提取（截图抓取 2026-12-24）

## 变体

| 变体 | 说明 | 证据 |
|---|---|---|
| `dot` | 语义色圆点 + 14px muted 文字（"Done"）| [截图测量] |
| `spinner` | spinner 图标 + 14px muted 文字（"In Process"）| [截图测量] |

## 尺寸与结构

- 圆点直径 8px（16 物理 @2x）[截图测量]
- 圆点与文字间距 8px（`--space-2`）[截图测量]
- 文字 14px，fg-muted [截图测量]
- spinner 替代圆点位置，16px [截图测量]

## 状态映射（语义）

| 语义 | 明色点色 | 暗色点色 | 证据 |
|---|---|---|---|
| done/success | `--color-status-success` #00A63E（本候选修正值；参考站 #00C247 不达标）| `#4ADE80` | [决策] |
| in-process | spinner（非颜色）| spinner | [截图测量] |
| error/failed | `--color-status-danger` #DC2626 | `#EF4444` | [决策] |

## 状态矩阵（组件自身）

| 状态 | 表现 | 证据 |
|---|---|---|
| default | 见上 | [截图测量] |
| hover / focus-visible / active / disabled / loading | 不适用（纯展示组件，无交互） | — |

## 约束与用法

1. **状态点必须伴随文字**——颜色是冗余提示而非唯一信号（明色下绿点对比度 2.38:1 不可独立使用）。[决策]
2. "进行中"用 spinner（形状+动态）而非颜色区分——与 done/error 形成形状差异。[截图测量]
3. 圆点不承载交互（不可点击）；若需要可点击状态筛选，用带 chip 形态的独立组件。[决策]
4. 同一列表内状态语义 ≤4 种；超过时改为文字标签 + 边框组合。[决策]
