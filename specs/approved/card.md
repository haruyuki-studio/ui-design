# Card — 组件规格（approved）

- **状态**：approved
- **批准依据**：MKACG-1063 人工批准（lxz，2026-12-24，issue `01a2a781-0a74-73a5-9a18-dc2d7a473c22`）。批准范围 = `default` 变体（`flat` / `interactive` 未批准，见「变体」节）。
- **来源**：shadcn Dashboard 提取（截图抓取 2026-12-24）· Tokens 引用见 `tokens/approved/shadcn-dashboard.md`
- **本规格覆盖**：Card 作为布局容器（视觉外壳 + 内部排版槽位）。**不含**卡片标题排版规则（见「待确认项」）。

## 1. 变体

| 变体 | 状态 | 说明 |
|---|---|---|
| `default` | ✅ approved | 1px 边框卡片，bg-card 底（明白 / 暗 #171717），无阴影 |
| ~~`flat`~~ | ❌ 未批准（2026-12-24）| 无边框仅靠背景差。原因：暗色下 sunken 与 card 同为 #171717，无实际区分；且本系统已确立「暗色 card 与 base 拉开一档」原则，不需要第二档容器 |
| ~~`interactive`~~ | ❌ 未批准（2026-12-24）| 可点击卡片。原因：参考站 Dashboard 未出现，无视觉证据；若未来需要整卡点击，需重新走「先设计后实现」流程并补充 hover/focus 实测 |

## 2. 尺寸与结构

| 属性 | 值 | Token |
|---|---|---|
| 圆角 | 8px | `--radius-lg` |
| 边框 | 1px solid | `--color-border`（装饰档）|
| 背景 | 卡片表面 | `--color-bg-card` |
| 阴影 | 无 | `--shadow-none` |
| 内 padding | 24px（四边等值）| `--space-6` |
| 卡片间最小间距 | 32px | `--space-8` |
| 内部槽位间距 | 标题区→内容区 16px；内容区→页脚区 24px | `--space-4` / `--space-6` |

**子结构（推荐槽位，非强制 DOM）**：

```
┌─ Card ─────────────────────────┐
│  [header]                      │  ← 可选：标题行（18px semibold 时见「待确认项」）
│    ── 16px gap ──              │
│  [content]                     │  ← 主体内容（图表、表格、列表…）
│    ── 24px gap ──              │
│  [footer]                      │  ← 可选：辅助操作/元信息
└────────────────────────────────┘
```

卡片自身只提供「外壳 + padding」；header/content/footer 是布局约定，不做成独立子组件 props，由使用方自由组合（避免组件过度 API 化）。若需要可复用标题排版，走「待确认项」流程。

## 3. Tokens 引用（完整映射）

| 用途 | Token | 明色值 | 暗色值 |
|---|---|---|---|
| 背景 | `--color-bg-card` | #FFFFFF | #171717 |
| 边框 | `--color-border` | #E4E4E7 | #262626 |
| 边框宽度 | `--border-width` | 1px | 1px |
| 圆角 | `--radius-lg` | 8px | 8px |
| 阴影 | `--shadow-none` | none | none |
| padding | `--space-6` | 24px | 24px |

**禁止**：卡片背景不使用 `--color-bg-sunken`（sunken 是页面/容器底色，非卡片色）；不使用阴影表达层级（深度靠暗色下 card/base 明度差 + 边框）。

## 4. 状态矩阵

Card 是非交互容器（approved 范围），自身状态变化仅限视觉承载：

| 状态 | 表现 | 依据 |
|---|---|---|
| default | 见 §2–§3 | [截图测量] |
| hover | 不适用——卡片无交互，参考站 KPI/图表/表格卡片无 hover 变化 | [截图测量] |
| focus-visible | 不适用——卡片不进入 Tab 序列（无 `tabindex`，不接收键盘焦点）| [决策] |
| active | 不适用 | — |
| disabled | 不适用——禁用语义由卡片**内部**控件表达，卡片本身不置灰 | [决策] |
| error | 不适用——错误由卡片**内部**元素（表单控件、错误文字）表达，卡片不整体变红 | [决策] |
| loading | 骨架屏：在内容区用 `--color-bg-sunken` 填充等尺寸灰块，结构（header/footer）保持，禁止在卡片内放 spinner（容器级 loading 语义不明）| [决策] |

## 5. 无障碍要求

| 项 | 规格 |
|---|---|
| 焦点顺序 | 卡片**不进入** Tab 序列（非交互容器）；卡片内的交互元素按 DOM 顺序进入 |
| 对比度 | 卡片边框为装饰档（`--color-border` vs base 1.27/1.31），**不依赖边框识别卡片**——暗色下靠 card/base 明度差，明色下边框为辅助、内容层级靠留白与字号。这符合 WCAG 非文本对比例外（装饰性边框）|
| ARIA | 无强制 role。当卡片承载独立内容单元（如一张报表）时建议 `<section aria-labelledby="卡片标题id">`；纯分组容器可用中性 `<div>` |
| 语义分组 | 多张卡片并列表达并列信息（如 KPI 行），不应嵌套（见约束 3）|

## 6. API 建议

```ts
interface CardProps extends React.HTMLAttributes<HTMLDivElement> {
  // 无自定义 props——Card 是纯容器，所有样式通过 tokens + className 扩展
}
```

- **默认值**：无（无 props）。
- **受控/非受控**：不适用（无状态）。
- **扩展方式**：`className` / `style`（实现层可用 `class-variance-authority` 或 CSS Modules；不引入运行时 variant 系统，因为只有 default 一个变体）。
- **禁止的 props**：`variant`、`flat`、`interactive`、`clickable`、`hoverable` 等（对应未批准变体，防止实现时偷跑）。

**实现层注意事项**：
- 不要用 `useState` 管理任何卡片内部视觉状态（卡片无状态）。
- 骨架屏由使用方组合（Card + Skeleton 灰块），不把骨架做成 Card 的内建 prop。

## 7. 约束与用法

1. 卡片不做阴影；深度靠暗色下 card 与 base 的明度差 + 边框。[决策]
2. 同一行 KPI/图表卡片等宽、间距 32（`--space-8`）。[截图测量]
3. 卡片内**不嵌套**卡片；分组用 `--color-separator` 分隔线。[决策]
4. 同一屏 primary 实底按钮 ≤1 个的规则**作用于卡片内部**——若卡片内有 primary 按钮，全屏仍只允许一个。[决策]

## 8. 待确认项

1. **卡片标题排版**：参考站卡片标题为 18px semibold + 14px muted 副标题。本批准未包含 `--text-lg` token（无消费方），若实现时卡片需要内建标题排版（如 `CardHeader` 子组件），需先补 `--text-lg` 进 tokens 并更新本规格。当前建议：标题用 `--text-base`（16px）semibold 凑，或实现方自定义（不纳入 tokens）。
2. **卡片最大宽度/响应式行为**：参考站为流体网格，未测单列断点。建议 1024 视口下 KPI 卡片 2×2、图表卡片全宽，具体由页面模式层决定，不进组件规格。
