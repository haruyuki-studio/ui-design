# Status Indicator（状态指示器）— 组件规格（approved）

- **状态**：approved
- **批准依据**：MKACG-1063 人工批准（lxz，2026-12-24，issue `01a2a781-0a74-73a5-9a18-dc2d7a473c22`）。批准范围 = `dot` + `spinner` 两个变体（完整语义集）。
- **来源**：shadcn Dashboard 表格 Status 列提取（截图抓取 2026-12-24）· Tokens 引用见 `tokens/approved/shadcn-dashboard.md`
- **本规格覆盖**：状态点 + 文字 + spinner 三种视觉形态，及其语义映射。

## 1. 变体

| 变体 | 状态 | 说明 |
|---|---|---|
| `dot` | ✅ approved | 语义色圆点 + 14px muted 文字 |
| `spinner` | ✅ approved | 旋转指示图标 + 14px muted 文字（替代圆点位置）|

## 2. 尺寸与结构

| 属性 | 值 | Token |
|---|---|---|
| 圆点直径 | 8px | —（无 token，固定尺寸）|
| spinner 尺寸 | 16px × 16px | — |
| 圆点/spinner 与文字间距 | 8px | `--space-2` |
| 文字 | 14px / 1.43，fg-muted | `--text-sm` / `--color-fg-muted` |
| 垂直对齐 | 圆点/spinner 与文字第一行中线对齐 | — |

**结构**（flex 行，间距 `--space-2`）：

```
[●] Done            [◌ spinner] In Process      [●] Error
 8px gap                8px gap                     8px gap
```

## 3. 语义映射（状态 → 视觉）

| 语义 | 圆点颜色 | 明色值 | 暗色值 | 对比度（vs card 底）|
|---|---|---|---|---|
| `success` | 绿点 | `--color-status-success` #00A63E | #4ADE80 | 3.22 / 10.29 ✅ |
| `error` | 红点 | `--color-status-danger` #DC2626 | #EF4444 | 4.83 / 4.76 ✅ |
| `in-progress` | spinner（非颜色，形状+动态）| — | — | 动画替代颜色信号 |
| `pending` / `draft` / 其他中性 | **无点**，仅 muted 文字 | — | — | 文字本身即状态（无颜色信号）|
| `warning` | ❌ **本系统不设 warning 档** | — | — | [决策] 警告色（黄/橙）在明色下与成功绿、危险红同时存在时三色竞争，参考站亦无 warning；需要时用文字标签表达 |

**注意**：明色 `#00A63E` 仅在卡片/表格底（bg-card/bg-base，白底）上使用；若状态点出现在 `--color-bg-sunken`（#F5F5F5）上，对比度降至 2.95 < 3:1，需改用加深一档或仅文字（无点）表达。

## 4. Tokens 引用（完整映射）

| 用途 | Token | 明色 | 暗色 |
|---|---|---|---|
| 成功点 | `--color-status-success` | #00A63E | #4ADE80 |
| 错误点 | `--color-status-danger` | #DC2626 | #EF4444 |
| 文字 | `--color-fg-muted` | #6B6B6B | #A1A1AA |
| 文字字号 | `--text-sm` | 14px/1.43 | 14px/1.43 |
| 点-文字间距 | `--space-2` | 8px | 8px |

**禁止**：点色不得硬编码；不得使用第三级灰文字（如 #999）替代 fg-muted。

## 5. 状态矩阵（组件自身交互状态）

| 状态 | 表现 | 依据 |
|---|---|---|
| default | 见 §2–§3 | [截图测量] |
| hover / focus-visible / active | 不适用——纯展示组件，无交互、不进 Tab 序列 | [决策] |
| disabled | 不适用（无输入语义）| — |
| error（组件级）| 不适用（语义即内容；组件本身无错误态）| — |
| loading | **由语义映射承担**：`in-progress` 即加载/进行中，用 spinner 变体 | [决策] |

## 6. 无障碍要求

| 项 | 规格 |
|---|---|
| 焦点顺序 | 不进入 Tab 序列（无 `tabindex`）；若父级列表行可交互，焦点落在行而非指示器上 |
| 对比度 | 点色 vs 背景 ≥3:1（§3 已核验）；文字 fg-muted vs 背景 ≥4.5:1（5.33/7.00 ✅）|
| **非颜色信号（强制）** | 圆点必须伴随文字——颜色是冗余信号而非唯一信号（明色绿点独立对比度不达标）。spinner 用形状+动态与静态点区分 |
| ARIA | 组件根：无 role（纯视觉）。**必须**向辅助技术暴露语义：推荐 `<span role="status">` 包裹（in-progress 时 aria-live="polite"）；或由使用方传入 `aria-label="Done"`（当文字本身可读时可省略）|
| 屏幕阅读器 | spinner 形态必须能被读出（如 `aria-label="处理中"`）；纯视觉动画不构成信息 |

**ARIA 实现要点**：

```html
<!-- dot 形态，文字可读 -->
<span class="status-indicator">
  <span class="status-indicator__dot" aria-hidden="true"></span>
  <span class="status-indicator__label">Done</span>
</span>

<!-- spinner 形态，动态 announce -->
<span class="status-indicator" role="status" aria-live="polite">
  <span class="status-indicator__spinner" aria-hidden="true"></span>
  <span class="status-indicator__label">In Process</span>
</span>
```

## 7. API 建议

```ts
type StatusIndicatorStatus =
  | 'success'
  | 'error'
  | 'in-progress'
  | 'neutral';  // 无点，仅文字

interface StatusIndicatorProps {
  /** 状态语义，必填 */
  status: StatusIndicatorStatus;
  /** 状态文字，必填——颜色不得为唯一信号 */
  label: string;
  /** spinner 动画是否播放。默认 true；父级整页 loading 冻结动画时传 false */
  animated?: boolean;  // default: true
  className?: string;
}
```

- **默认值**：`animated: true`。
- **受控/非受控**：不适用（无内部状态；spinner 动画由 CSS 动画自动播放，`animated` 是静态开关非受控属性）。
- **必填 `label`**：强制文字与点同时存在，API 层面禁止「只有颜色点」的用法（对应无障碍要求）。
- **禁止的 props**：`color`（禁止绕过语义映射自定义点色）、`hideLabel`（禁止纯点形态）。

**实现层注意事项**：

- spinner 用 CSS 动画（`@keyframes rotate`），遵循 `prefers-reduced-motion: reduce` 时改为静态图标（如半圆环）+ 保留文字。
- `neutral` 状态不渲染点/spinner，只渲染文字（保持行内高度一致：无点时文字前保留 8px 空位，避免列表抖动——待确认项 2）。

## 8. 约束与用法

1. **状态点必须伴随文字**。[决策]
2. "进行中"用 spinner（形状+动态）而非颜色区分——与 done/error 形成形状差异。[截图测量]
3. 圆点不承载交互（不可点击）；需要可点击状态筛选时，用带 chip 形态的独立组件（不在本规格范围）。[决策]
4. 同一列表内状态语义 ≤4 种；超过时改为文字标签 + 边框组合（如 badge）。[决策]
5. spinner 在表格内使用时必须遵守表格行的 `prefers-reduced-motion`（静态替代）。

## 9. 待确认项

1. **spinner 静态替代图标**：`prefers-reduced-motion` 下 spinner 换成什么静态形状（半圆环 / 虚线圈 / 沙漏）需实现时视觉验证后定稿。
2. **`neutral`（无点）形态的占位**：无点时是否保留 8px 前置空位（防抖动）还是文字直接对齐（视觉更干净）。建议保留空位，实现后看表格列对齐效果。
3. **点在 sunken 背景上的降级方案**：明色下 #00A63E vs sunken 仅 2.95:1。若实现时发现状态点必须出现在 sunken 背景（如工具栏内嵌状态），需加深一档（如 #008A34）或改为无点纯文字，具体值需实测后补充进 tokens。
