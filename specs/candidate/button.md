# Button — 组件规格（candidate）

- **状态**：candidate · **来源**：shadcn Dashboard 提取（截图抓取 2026-12-24；交互态未捕获）

## 变体

| 变体 | 说明 | 证据 |
|---|---|---|
| `primary` | 近黑实底白字（明）/ 近白实底黑字（暗）——页面唯一主操作 | [截图测量]（Quick Create）|
| `ghost` | 无背景无边框，文字 + 可选图标（表格行内操作 "Assign reviewer"）| [截图测量] |
| `outline` | 1px border-strong 边框，透明底 | [推断]（参考站 Dashboard 未出现；shadcn 标准变体，输入类控件邻近动作需要）|

## 尺寸与结构

- 高 28（h-7，参考站 header 内）/ 36（h-9，默认档）[截图测量 + 推断]
- padding 左右 `--space-4`（16px）[推断]
- 文字 14px medium [截图测量]
- 圆角 `--radius-md` 6px [推断]
- ghost 变体图标与文字间距 8px [截图测量]

## 状态矩阵

| 状态 | primary | ghost | outline | 证据 |
|---|---|---|---|---|
| default | bg-primary 实底，fg-onPrimary，无边框 | 透明底，fg-primary | 透明底，1px border-strong，fg-primary | [截图测量]（default 态）|
| hover | **未获取**。规格：背景明度 -4%（明）/ +4%（暗）| **未获取**。规格：背景 bg-sunken | **未获取**。规格：背景 bg-sunken | [推断] |
| focus-visible | **未获取**。规格：2px ring，offset 2px | 同左 | 同左 | [推断] |
| active | **未获取**。规格：背景明度 -8%（明）/ +8%（暗）| 同左 | 同左 | [推断] |
| disabled | 降不透明度 50%，cursor not-allowed，保持色相 | 同左 | 同左 | [决策] |
| error | 不适用（按钮不承载错误态；错误由相邻消息表达）| — | — | [决策] |
| loading | spinner（14px）前置 + **原文字保留**，间距 `--space-2`；锁定按钮宽度（spinner 不得使按钮变宽）；禁用点击但不降不透明度（spinner 转动即状态信号）；`aria-busy="true"` | 同左 | [决策] |

> **修正记录（2026-12-24）**：本文件原矩阵行写「文字换 spinner+原文字」与约束 4「spinner 占位保持宽度」口径冲突，已统一为「spinner 前置 + 原文字保留 + 宽度锁定」。详见 `specs/approved/button.md` §4。

## 约束与用法

1. 同一屏 primary 实底按钮 ≤1 个；次要操作用 ghost/outline。[决策 + 截图测量]
2. 破坏性动作（删除）单独场景可用 destructive 色实底，但同一屏同样 ≤1 个。[决策]
3. 图标按钮（无文字）最小热区 36×36；ghost 行内按钮热区 ≥44×44 若在触屏场景。[决策]
4. loading 时保持按钮宽度（spinner 前置 + 原文字保留，见状态矩阵修正记录），避免布局跳动。[决策]
