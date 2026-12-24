# Tabs（pill 容器标签页）— 组件规格（candidate）

- **状态**：candidate · **来源**：shadcn Dashboard 提取（截图抓取 2026-12-24）

## 变体

| 变体 | 说明 | 证据 |
|---|---|---|
| `pill` | 灰色 pill 容器 + 白色激活 pill（参考站所用）| [截图测量] |
| `underline` | 下划线式（参考站未出现，本候选预留）| [决策] |

## 尺寸与结构（pill 变体）

- 容器：高 36，背景 `--color-bg-sunken`，圆角 10px [截图测量]
- 激活 tab：背景 bg-base，1px 边框 `--color-border`，圆角同容器 [截图测量]
- tab 文字 14px medium，激活态 fg-primary，非激活 fg-muted [截图测量]
- 徽标数字：12px，fg-primary，直接排在 tab 文字后（非独立圆形徽标）[截图测量]

## 状态矩阵

| 状态 | 表现 | 证据 |
|---|---|---|
| default | 见上 | [截图测量] |
| hover | **未获取**（静态截图）。规格要求：非激活 tab 文字变 fg-primary，背景不变 | [推断] |
| focus-visible | **未获取**。规格要求：2px ring，offset 2px，在 tab 上 | [推断] |
| active | **未获取**。规格要求：按下时激活 pill 背景明度 -2% | [推断] |
| disabled | tab 文字 fg-muted 50% 透明，cursor not-allowed，不可聚焦 | [决策] |
| error | 不适用（导航无错误语义）| — |
| loading | 不适用（tab 标签静态；内容由面板自身处理 loading）| — |

## 约束与用法

1. pill 容器用于页面内**内容分区切换**（同层级内容的不同切面），非导航层级（导航用侧栏）。[决策]
2. 徽标数字是 tab 的一部分，宽度计入 tab，不独立浮动。[截图测量]
3. 键盘：Tab 聚焦到 tab 组，左右方向键切换，激活即切换内容（无需 Enter）。[决策]
4. 激活 pill 的对比度来自背景差（白 vs 灰容器），非激活项不做边框。[截图测量]
