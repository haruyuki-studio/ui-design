# Tokens 候选 — 中性面 + 单色强调 + 4/8 间距节奏（基于 shadcn Dashboard 提取）

- **状态**：candidate
- **提取来源**：https://ui.shadcn.com/examples/dashboard（截图抓取 2026-12-24）+ shadcn 公开 neutral 主题变量（https://ui.shadcn.com/r/themes/neutral.json，读取日期 2026-12-24）
- **适用范围**：桌面端优先的管理后台 / 数据密集型界面。基础视口 1280×800，容差 1024 / 1440。
- **设计决策**：取 shadcn 的结构规律（分层方法、间距刻度、状态色点睛），具体色值校准自其公开主题变量但**替换为我们自己的角色定义**，并修正其已知缺陷（边框对比度、卡片辨识度）。不复制成品观感。

每个值标注证据来源：`[截图测量]` / `[公开主题变量]` / `[推断]` / `[决策]`（决策 = 基于产品目标的取舍，非来自参考站点）。

---

## 1. 颜色 Tokens

### 明色（light）

| Token | 值 | 证据 |
|---|---|---|
| `--color-bg-base` | `#FFFFFF` | [公开主题变量] background 0 0% 100% |
| `--color-bg-sunken` | `#F5F5F5` | [公开主题变量] secondary/muted 0 0% 96.1%（截图实测侧栏 #F9F9F9，抗锯齿混色，取变量值）|
| `--color-bg-card` | `#FFFFFF` | [公开主题变量] card 0 0% 100%。[决策] 与 base 同色、靠边框分层——但本候选允许卡片下陷一档（用 sunken 当卡片底）以适配更复杂页面 |
| `--color-fg-primary` | `#0A0A0A` | [公开主题变量] foreground 0 0% 3.9% = #0A0A0A（截图实测 #0D0D0D 为抗锯齿混色）|
| `--color-fg-muted` | `#6B6B6B` | [决策] 公开主题变量 muted-foreground = #737373，但其在 sunken 背景 (#F5F5F5) 上对比度仅 4.35:1（<4.5），不达标；加深一档至 #6B6B6B（5.33:1 vs base，4.89:1 vs sunken）|
| `--color-fg-onPrimary` | `#FAFAFA` | [公开主题变量] primary-foreground 0 0% 98% |
| `--color-primary` | `#171717` | [公开主题变量] primary 0 0% 9% ≈ #171717（截图实测一致）|
| `--color-border` | `#E4E4E7` | [公开主题变量] border 0 0% 89.8% ≈ #E4E4E7（截图实测 #E1E1E1，同档）|
| `--color-border-strong` | `#7A7A7A` | [决策] 参考站无此档。控件边界用独立档位。首算 #A1A1AA 仅 2.56:1 不达标，加深至 #7A7A7A = 4.29:1 ✅。参考站把所有边框都做成装饰级（1.31:1），弱视用户会丢失控件边界——本候选修正此缺陷 |
| `--color-separator` | `#F0F0F0` | [截图测量] 行分隔 #EFEFEF |
| `--color-status-success` | `#00A63E` | [决策] 参考站绿点 #00C247 对比度 2.38:1 不达标；加深至 #00A63E（实测 3.22:1 ≥3:1 ✅）。**状态点必须伴随文字**（muted 色）或本身达 3:1 |
| `--color-status-danger` | `#DC2626` | [公开主题变量] destructive 0 84.2% 60.2%（red-600 类值），语义错误/破坏性操作 |
| `--color-focus-ring` | `#0A0A0A` | [公开主题变量] ring = foreground（2px，用于 focus-visible）|
| `--color-selection` | `#E4E4E7` | [推断] 选中态背景用 border 档灰色 |

### 暗色（dark）

| Token | 值 | 证据 |
|---|---|---|
| `--color-bg-base` | `#0A0A0A` | [公开主题变量] background 0 0% 3.9%（截图实测 #0D0D0D 同档）|
| `--color-bg-sunken` | `#171717` | [公开主题变量] secondary/muted 0 0% 14.9% = #262626；[决策] 截图实测侧栏 #171717 更深（bg 与 card 拉开一档），暗色下卡片辨识度更重要，取截图档 #171717 |
| `--color-bg-card` | `#171717` | [公开主题变量] card 0 0% 3.9% ≈ #0A0A0A；[决策] 截图实测 #171717，与 base 拉开一档弥补无投影的卡片辨识度 |
| `--color-fg-primary` | `#FAFAFA` | [公开主题变量] foreground 0 0% 98% |
| `--color-fg-muted` | `#A1A1AA` | [公开主题变量] muted-foreground 0 0% 63.9% = #A1A1AA（7.72:1 vs base，7.0:1 vs card，均达标；截图实测 #969696 同档）|
| `--color-fg-onPrimary` | `#171717` | [公开主题变量] primary-foreground 0 0% 9% |
| `--color-primary` | `#FAFAFA` | [公开主题变量] primary 0 0% 98%（暗色强调 = 近白实底黑字，与明色完全反相）|
| `--color-border` | `#262626` | [公开主题变量] border 0 0% 14.9% = #262626（截图实测 #2E2E2E 同档）|
| `--color-border-strong` | `#61616B` | [决策] 控件边界档。首算 #52525B 仅 2.56:1 不达标，提亮至 #61616B = 3.23:1 ✅ |
| `--color-separator` | `#212121` | [截图测量] 行分隔 #252525 同档 |
| `--color-status-success` | `#4ADE80` | [决策] 暗色下提亮绿（参考站 #09DB67 对比度 9.68:1 已达标，但为保证与 muted 文字层级关系一致，取 red-400/green-400 亮度档）|
| `--color-status-danger` | `#EF4444` | [决策] 暗色 destructive 提亮一档（red-500）保持可读 |
| `--color-focus-ring` | `#D4D4D8` | [公开主题变量] ring 0 0% 83.1% ≈ #D4D4D8（暗色 ring 提亮避免与背景同色）|
| `--color-selection` | `#262626` | [推断] 选中态背景用 border 档灰（data-table.md 引用的暗色选中值）|

### 颜色角色规则（使用约束）

1. **表面只用三档**：base / sunken / card。不允许第四档灰色表面。暗色下 card 必须与 base 拉开至少一档明度。**暗色已知问题：sunken 与 card 同值（#171717）**——这是有意决策（参考站实测如此，侧栏 sunken 与卡片同用一档灰），语义上 sunken=「页面级下陷容器」（侧栏、工具栏），card=「内容容器」；两者不会出现在同一表面上下文中（sunken 容器内不嵌 sunken，card 内不嵌 card），同值不产生实际混用冲突。若实现中发现需要区分（如卡片内嵌工具栏），走 tokens 待确认项。|[决策]
2. **强调色只有一个**：primary（明色近黑/暗色近白）。页面同一屏内 primary 实底按钮 ≤1 个（主操作）。|[截图测量]（参考站 Quick Create 是唯一实底按钮）+ [决策]
3. **语义色不参与层级**：success/danger 只用于状态点、行内错误文字、趋势数字；不做大面积背景。|[截图测量] + [决策]
4. **文字层级只有两级**：fg-primary / fg-muted。不允许第三级灰。|[截图测量]（参考站两级）+ [决策]（两级足够，第三级灰容易失控）
5. **边框双轨制**：`--color-border`（装饰层，卡片/分隔）与 `--color-border-strong`（控件边界，≥3:1）分开使用，不混用。|[决策]（修正参考站缺陷）
6. **状态不得只靠颜色**：语义色点必须伴随文字标签或形状差异。|[决策]

## 2. 字体 Tokens

| Token | 值 | 证据 |
|---|---|---|
| `--font-family-body` | 系统字体栈（UI 中文环境：`"Inter", "SF Pro Text", "PingFang SC", "Microsoft YaHei", system-ui, sans-serif`）| [决策] 参考站用 Inter + 系统回退；不照抄字体栈，中文环境必须含中文字体回退 |
| `--font-family-numeric` | 同 body + `font-variant-numeric: tabular-nums` | [推断] KPI 数值与表格数字列需等宽数字对齐（参考站 KPI 数值未显式开启，为可改进点）|
| `--text-xs` | 12px / 1.33（分组标签、徽标数字）| [截图测量] |
| `--text-sm` | 14px / 1.43（正文、表格、标签、导航）| [截图测量] |
| `--text-base` | 16px / 1.5（页标题）| [截图测量] |
| `--text-lg` | 18px / 1.33（卡片标题）| [截图测量] |
| `--text-xl` | 20px / 1.2 | [推断]（预留档，参考站未使用）|
| `--text-2xl` | 24px / 1.2（KPI 数值）| [截图测量] |
| `--font-weight-regular` | 400 | [截图测量] |
| `--font-weight-medium` | 500（标签、状态行、趋势行）| [截图测量] |
| `--font-weight-semibold` | 600（卡片标题、页标题）| [截图测量] |
| `--font-weight-bold` | 700 | [推断]（KPI 数值参考站用 text-2xl font-bold）|

### 字体规则

1. 尺寸档之间 ≥2px 递进；正文行高 ≥1.5，标题行高 1.2–1.33。|[决策]
2. 页面同一屏内字号档 ≤4 种（本 Tokens 共 6 档，单屏内最多同时出现 4 档）。|[截图测量] + [决策]
3. 中文正文行高需要 ≥1.6（CJK 字高高于拉丁）——本表行高为拉丁基准，中文实际渲染需按 +0.1 调整或单列规格。|[决策]

## 3. 间距 Tokens（4/8 刻度）

| Token | 值 | 证据 |
|---|---|---|
| `--space-1` | 4px | [截图测量]（元素内小间隙）|
| `--space-2` | 8px | [截图测量]（图标-文字间距）|
| `--space-3` | 12px | [截图测量]（Segmented 段内 padding）|
| `--space-4` | 16px | [截图测量]（表格 cell padding 推断）|
| `--space-5` | 20px | [推断]（预留档）|
| `--space-6` | 24px | [截图测量]（卡片 padding，shadcn 默认 px-6；截图实测 18–19.5 存在缩放误差）|
| `--space-8` | 32px | [截图测量]（区块间距 34 实测 → 32 规范；主内容左右边距）|
| `--space-10` | 40px | [推断]（预留档，页面级大间隔）|
| `--space-12` | 48px | [截图测量]（Header 高、大区块间隔）|

### 间距规则

1. **区块间距 > 区块内 padding**：页面主区块之间用 `--space-8`（32），卡片内部用 `--space-6`（24）。|[截图测量] + [决策]
2. **所有间距必须落在刻度上**，禁止 5px/7px/13px 等杂值。|[决策]
3. 组件内部（图标-文字、标签-输入框）用 1–3 档小间距，不越过 `--space-4`。|[决策]

## 4. 圆角 Tokens

| Token | 值 | 证据 |
|---|---|---|
| `--radius-none` | 0 | [决策] |
| `--radius-sm` | 4px（小控件：badge、checkbox）| [推断]（主题 `--radius: 0.625rem` 派生体系 sm = radius-2px，实测截图 badge 圆角 ≈4，取 4）|
| `--radius-md` | 6px（按钮、输入框）| [推断]（同上派生 md = radius-4px；shadcn 派生偏小，本候选取 6 适配桌面密度）|
| `--radius-lg` | 8px（卡片、下拉）| [截图测量] 卡片实测 7.5–8 |
| `--radius-full` | 9999px（pill、状态点）| [截图测量] |

### 圆角规则

1. 全页圆角档 ≤3 种同时出现；pill 容器（Tabs）与卡片同用 `--radius-lg`。|[决策]
2. 圆角不叠加强调——圆角大小不表达层级，层级靠背景/边框/字号。|[决策]

## 5. 边框与阴影 Tokens

| Token | 值 | 证据 |
|---|---|---|
| `--border-width` | 1px | [截图测量] |
| `--shadow-none` | none | [截图测量]（参考站卡片零阴影）|
| `--shadow-overlay` | `0 4px 12px rgba(0,0,0,0.08)` | [决策] 仅浮层（下拉、弹窗、popover）用；卡片与内嵌元素禁用阴影 |
| `--ring-width` | 2px | [公开主题变量] focus ring 2px |

### 边框规则

1. 内嵌元素（卡片、分隔线、表格行）只用 1px 装饰边框（`--color-border`）。|[截图测量]
2. 可交互控件（输入框、select 触发器）边界用 `--color-border-strong` 或背景差，对比度 ≥3:1。|[决策]
3. 浮层（popover/dialog/dropdown）必须有 `--shadow-overlay` + 边框，因为它们悬浮于内容之上，不能只靠边框。|[决策]

## 6. 布局 Tokens

| Token | 值 | 证据 |
|---|---|---|
| `--sidebar-width` | 256px | [截图测量] |
| `--header-height` | 48px | [截图测量] |
| `--content-max-width` | 无上限（流体），最小内容宽 640px | [截图测量] + [决策] |
| `--content-padding-x` | 32px（1024 视口降到 24px）| [截图测量] + [决策] |

### 断点

| 名称 | 值 | 行为 |
|---|---|---|
| `--bp-md` | 1024px | 最小支持视口；content-padding-x 降 24px |
| `--bp-lg` | 1280px | 基准视口（设计稿按此出）|
| `--bp-xl` | 1440px | KPI 卡片保持 4 列；再宽时主内容区流体拉伸 |

## 7. 交互状态 Tokens（全局）

| Token | 值 | 证据 |
|---|---|---|
| `--state-hover-bg-shift` | 背景明度 -4%（明）/ +4%（暗）| [推断]（参考站 hover 状态截图未捕获；按 neutral 主题 accent 同档规律推断）|
| `--state-active-bg-shift` | 背景明度 -8%（明）/ +8%（暗）| [推断] |
| `--transition-fast` | `150ms ease`（颜色、背景）| [决策] |
| `--transition-normal` | `200ms ease`（尺寸、位置）| [决策] |
| `--focus-visible-style` | `outline: 2px solid var(--color-focus-ring); outline-offset: 2px` | [决策] |

### 交互规则

1. 所有可交互元素必须有可见 focus-visible（2px ring，offset 2px）。|[决策]
2. 状态变化不得只靠颜色——hover 至少改变背景或边框之一。|[决策]
3. 动效只用于颜色/背景/透明度（150ms）与进出场（200ms）；禁止 `transition: all`；遵循 `prefers-reduced-motion`。|[决策]

## 8. 已知限制

1. Segmented control 高度实测 35，规范取 36（h-9）——参考站自身也可能用 h-9 + 边框内缩。
2. 卡片 padding 截图实测 18–19.5 与 shadcn 默认 24 不符，疑似截图缩放误差，取 24 并标注。
3. hover/active 色值未从截图捕获（需要交互态截图，本任务未采集），状态值标注为推断。
4. 中文行高补偿规则（+0.1）需要真实中文渲染验证后才能定稿。
5. 参考站绿点 #00C247 明色下 2.38:1 不达标；本候选加深为 #00A63E，需真实渲染验证观感。
