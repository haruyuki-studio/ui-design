# Header（页头）— 组件规格（candidate）

- **状态**：candidate · **来源**：shadcn Dashboard 提取（截图抓取 2026-12-24）

## 变体

| 变体 | 说明 | 证据 |
|---|---|---|
| `default` | 左标题 + 右动作区，1px 底边框 | [截图测量] |

## 尺寸与结构

- 高 `--header-height` 48px [截图测量]
- 底边框 1px `--color-border` [截图测量]
- 标题 16px semibold [截图测量]
- 动作区：`Quick Create` 按钮（primary 实底，h=28/h-7，w≈110）[截图测量]

## 状态矩阵

| 状态 | 表现 | 证据 |
|---|---|---|
| default | 见上 | [截图测量] |
| hover | **未获取**（Header 本身不可交互；参考站无 hover）| — |
| focus-visible | 不适用（Header 非交互元素）| — |
| active | 不适用 | — |
| disabled | 不适用 | — |
| error | 不适用 | — |
| loading | 标题骨架条 | [决策] |

## 约束与用法

1. Header 右侧 primary 实底按钮同一屏 ≤1 个（主操作）。[决策 + 截图测量]
2. Header 不滚动隐藏（sticky），保持上下文锚定。[决策]
3. 若含面包屑，面包屑用 14px muted，标题降为 16px semibold 不变。[决策]
