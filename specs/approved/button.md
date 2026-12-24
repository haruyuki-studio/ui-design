# Button — 组件规格（approved）

- **状态**：approved
- **批准依据**：MKACG-1063 人工批准（lxz，2026-12-24，issue `01a2a781-0a74-73a5-9a18-dc2d7a473c22`）。批准范围 = `primary` + `ghost` 两个变体（`outline` 未批准，见「变体」节）。
- **来源**：shadcn Dashboard 提取（截图抓取 2026-12-24；交互态未捕获，hover/active 为推断档）
- **Tokens 引用**：见 `tokens/approved/shadcn-dashboard.md`

## 1. 变体

| 变体 | 状态 | 说明 |
|---|---|---|
| `primary` | ✅ approved | 近黑实底白字（明）/ 近白实底黑字（暗）——页面唯一主操作 |
| `ghost` | ✅ approved | 无背景无边框，文字 + 可选图标（表格行内操作）|
| ~~`outline`~~ | ❌ 未批准（2026-12-24）| 1px border-strong 边框透明底。原因：参考站 Dashboard 未出现该形态，无视觉证据。输入类控件邻近动作若需要，走后续规格补充 |

## 2. 尺寸与结构

| 属性 | 值 | Token | 依据 |
|---|---|---|---|
| 高度（默认档）| 36px | —（h-9）| [截图测量 + 推断]（Segmented 容器同高 36）|
| 高度（紧凑档 sm）| 28px | —（h-7）| [截图测量]（header Quick Create 实测 28）|
| padding 左右 | 16px | `--space-4` | [推断] |
| 文字 | 14px / 1.43，weight 500 | `--text-sm` / `--font-weight-medium` | [截图测量] |
| 圆角 | 6px | `--radius-md` | [推断] |
| ghost 图标与文字间距 | 8px | `--space-2` | [截图测量] |
| 最小宽度 | 64px（默认档）；无下限时以内容+padding 为准 | — | [决策] |

**两档高度的取舍**：参考站同时出现 28（header）与隐含 36（分段控件同高体系）两档。为避免高度刻度失控，规格只保留两档：`md`（36，默认）与 `sm`（28，工具栏/表头内嵌）；不提供 `lg`/`xs`。

## 3. Tokens 引用（完整映射）

### primary

| 用途 | Token | 明色 | 暗色 |
|---|---|---|---|
| 背景（default）| `--color-primary` | #171717 | #FAFAFA |
| 背景（hover）| `--color-primary-hover` | #262626 | #E4E4E7 |
| 背景（active）| `--color-primary-active` | #363636 | #D4D4D8 |
| 文字/图标 | `--color-fg-onPrimary` | #FAFAFA | #171717 |
| 圆角 | `--radius-md` | 6px | 6px |
| focus ring | `--color-focus-ring` + `--ring-width` | #0A0A0A 2px | #D4D4D8 2px |

### ghost

| 用途 | Token | 明色 | 暗色 |
|---|---|---|---|
| 文字/图标（default）| `--color-fg-primary` | #0A0A0A | #FAFAFA |
| 背景（hover）| `--color-bg-sunken` | #F5F5F5 | #171717 |
| 背景（active）| 明度再 -4%：#EBEBEB / +4%：#1E1E1E | —（推断档）| —（推断档）|
| 圆角 | `--radius-md` | 6px | 6px |
| focus ring | 同 primary | #0A0A0A 2px | #D4D4D8 2px |

**禁止**：ghost 禁止边框（加边框即变 outline 形态，未批准）；primary 禁止阴影（参考站实底按钮无阴影）。

## 4. 状态矩阵

| 状态 | primary | ghost | 依据 |
|---|---|---|---|
| default | bg `--color-primary`，fg `--color-fg-onPrimary`，无边框无阴影 | 透明底，fg `--color-fg-primary` | [截图测量] |
| hover | bg `--color-primary-hover`（明度 -4% 明 / +4% 暗）| bg `--color-bg-sunken` | [推断]（未捕获；**实现后须实测回填**，回填后把本行依据改为 [实测] 并同步 tokens 待确认项 2）|
| focus-visible | 2px `--color-focus-ring` outline，offset 2px（不换背景色）| 同左 | [推断]（系统级交互规则）|
| active | bg `--color-primary-active`（明度 -8% 明 / +8% 暗）| bg 明度再偏移 4%（见 §3 ghost 表）| [推断]（同上须实测回填）|
| disabled | 降不透明度 50%（含文字），cursor not-allowed，保持色相 | 同左 | [决策] |
| error | 不适用（按钮不承载错误态；错误由相邻消息/表单元素表达）| — | [决策] |
| loading | 见下「loading 态规格」| 同 primary | [决策] |

### loading 态规格（两个变体共用）

- **布局**：spinner（14px）替换图标位（或前置），**原文字保留**，spinner 与文字间距 8px（`--space-2`）。
- **宽度锁定**：进入 loading 前锁定按钮当前宽度（实现：记录 offsetWidth 或用 `min-width` 不可，须实际宽度）——spinner 的引入**不得**使按钮变宽；若 spinner 比原图标宽，压缩 spinner 尺寸而不是按钮。
- **交互**：loading 期间禁用点击（`disabled` 语义）但**视觉上不用 disabled 态**（不降不透明度），保持 100% 不透明度 + spinner 转动即状态信号。
- **可访问性**：`aria-busy="true"`；spinner `aria-hidden="true"`；文字保留可读。

> 修正记录：candidate 版本（`specs/candidate/button.md`）此处自相矛盾（矩阵说「文字换 spinner+原文字」，约束 4 说「spinner 占位保持宽度」）。本 approved 版本统一口径：**spinner 前置 + 原文字保留 + 宽度锁定**。

## 5. 无障碍要求

| 项 | 规格 |
|---|---|
| 焦点顺序 | 原生 `<button>`，Tab 序列自然进入；不设 `tabindex` 覆盖 |
| focus-visible | 2px outline（`--color-focus-ring`），offset 2px；**不得**用背景色变化替代（背景差在 primary 实底上对比不足）|
| 对比度 | primary 文字 vs 背景 17.18 ✅（hover 档 14.50 / active 档 11.58，均 ≥4.5）；ghost 文字 vs base 19.80 ✅、vs hover 背景（sunken）18.16 ✅ |
| 图标按钮 | 无文字时**必须** `aria-label`；热区 ≥36×36（与高度档一致）|
| loading | `aria-busy="true"`；见 §4 |
| disabled | 用原生 `disabled` 属性（非 aria-disabled 覆盖）；屏幕阅读器读出「不可用」|

## 6. API 建议

```ts
type ButtonVariant = 'primary' | 'ghost';
type ButtonSize = 'md' | 'sm';

interface ButtonProps extends Omit<React.ButtonHTMLAttributes<HTMLButtonElement>, 'children'> {
  /** 视觉变体，默认 'primary' */
  variant?: ButtonVariant;   // default: 'primary'
  /** 尺寸档，默认 'md'（36px）；工具栏/表头内嵌用 'sm'（28px）*/
  size?: ButtonSize;         // default: 'md'
  /** loading 态：显示 spinner、禁用点击、锁定宽度。默认 false */
  loading?: boolean;         // default: false
  /** 前置图标（14px/16px stroke 图标）*/
  icon?: React.ReactNode;
  children?: React.ReactNode;  // 文字内容
}
```

- **默认值**：`variant: 'primary'`、`size: 'md'`、`loading: false`。
- **受控/非受控**：不适用（按钮无值语义；`loading` 由父级状态驱动，是普通受控 prop）。
- **`loading` 与 `disabled` 的关系**：`loading=true` 时行为等同 disabled（不触发 onClick），但视觉不降透明度。实现层：`const isDisabled = disabled || loading`。
- **禁止的 props**：`outline`、`variant='outline'`、`color`（绕过语义）、`asChild` 之外的自定义渲染代理（除非实现层框架惯例需要，需注明）。

**实现层注意事项**：
- 用原生 `<button>`，不用 `<div role="button">`（键盘/表单语义免费获得）。
- `type` 属性透传（默认不设；表单内使用方自行传 `type="submit"`）。
- 高度档用 CSS（`height: 36px / 28px`），不用 padding 撑——两档文字同 14px，只有高度与点击热区差异。

## 7. 约束与用法

1. 同一屏 primary 实底按钮 ≤1 个；次要操作用 ghost。[决策 + 截图测量]
2. 破坏性动作单独场景可用 danger 实底（`--color-status-danger`），同一屏同样 ≤1 个；**danger 不进 Button 的 variant**（用独立的 `danger` prop 或未来独立规格，本批准未含——见待确认项 3）。[决策]
3. 图标按钮（无文字）最小热区 36×36；触屏场景（本系统桌面优先，较少见）≥44×44。[决策]
4. loading 时锁定按钮宽度，避免布局跳动（§4）。[决策]
5. ghost 用于「次级、行内、低强调」动作；一屏内 ghost 数量不限，但同一行内 >3 个 ghost 操作应考虑收进 dropdown（参考站表格行内操作模式）。[截图测量 + 决策]

## 8. 待确认项

1. **hover/active 色值为推断档**：`--color-primary-hover/active` 与 ghost 的 active 背景偏移均未实测。实现后截图（明/暗两套）回填，并把 §4 状态矩阵依据从 [推断] 改为 [实测]。
2. **sm 档（28px）内 padding**：28px 高度下左右 padding 是否随高度收缩（16→12，`--space-3`）需实现后视觉确认；参考站 Quick Create 实测 28px 高但 padding 不可测。
3. **danger 按钮**：本批准未含 destructive 实底变体。需要时另行走规格（含 hover/active 档、对比度核验）。
