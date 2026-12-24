# Tokens — 中性面 + 单色强调 + 4/8 间距节奏（approved）

- **状态**：approved
- **批准依据**：MKACG-1063 人工批准（lxz，2026-12-24，issue `01a2a781-0a74-73a5-9a18-dc2d7a473c22`）；批准范围 = Tokens 结构 + 4 个组件（Card default / Status Indicator dot+spinner / Button primary+ghost / Segmented Control default）。本文件从 `tokens/candidate/shadcn-dashboard-extraction.md` 收窄而来，仅保留已批准范围。
- **提取来源**：https://ui.shadcn.com/examples/dashboard（截图抓取 2026-12-24）+ shadcn 公开 neutral 主题变量（https://ui.shadcn.com/r/themes/neutral.json，读取日期 2026-12-24）
- **适用范围**：桌面端优先的管理后台 / 数据密集型界面。基础视口 1280×800，容差 1024 / 1440。
- **版本策略**：0.x 预发布（自 0.1.0 起），允许破坏性变更；接口稳定后升 1.0.0。
- **交付形式**：实现层（ui-library）落地时以 CSS custom properties（`--ui-*` 前缀见 §9）形式交付；本文件为唯一 token 事实源，CSS 变量块与下表一一对应、禁止出现表外值。

每个值标注证据来源：`[截图测量]` / `[公开主题变量]` / `[推断]` / `[决策]`（决策 = 基于产品目标的取舍，非来自参考站点）。

---

## 1. 颜色 Tokens

### 明色（light）

| Token | 值 | 证据 |
|---|---|---|
| `--color-bg-base` | `#FFFFFF` | [公开主题变量] background 0 0% 100% |
| `--color-bg-sunken` | `#F5F5F5` | [公开主题变量] secondary/muted 0 0% 96.1%（截图实测侧栏 #F9F9F9 为抗锯齿混色，取变量值）|
| `--color-bg-card` | `#FFFFFF` | [公开主题变量] card 0 0% 100%。[决策] 与 base 同色、靠 1px 边框分层；更复杂页面允许卡片下陷一档（用 sunken 当卡片底）|
| `--color-fg-primary` | `#0A0A0A` | [公开主题变量] foreground 0 0% 3.9% |
| `--color-fg-muted` | `#6B6B6B` | [决策] 主题值 #737373 在 sunken (#F5F5F5) 上仅 4.35:1，加深至 #6B6B6B（5.33 vs base / 4.89 vs sunken）|
| `--color-fg-onPrimary` | `#FAFAFA` | [公开主题变量] primary-foreground 0 0% 98% |
| `--color-primary` | `#171717` | [公开主题变量] primary 0 0% 9% |
| `--color-primary-hover` | `#262626` | [推断] 明度 -4%（实现后须实测回填）|
| `--color-primary-active` | `#363636` | [推断] 明度 -8%（实现后须实测回填）|
| `--color-border` | `#E4E4E7` | [公开主题变量] border 0 0% 89.8% |
| `--color-border-strong` | `#7A7A7A` | [决策] 控件边界档（4.29 vs base / 3.94 vs sunken ≥3:1 ✅）|
| `--color-separator` | `#F0F0F0` | [截图测量] 行分隔 #EFEFEF 同档 |
| `--color-status-success` | `#00A63E` | [决策] 参考站 #00C247 仅 2.38:1，加深至 3.22（vs base）✅。仅限卡片/表格背景使用 |
| `--color-status-danger` | `#DC2626` | [公开主题变量] destructive（red-600 档）|
| `--color-focus-ring` | `#0A0A0A` | [公开主题变量] ring = foreground |
| `--color-selection` | `#E4E4E7` | [推断] 选中态背景用 border 档灰 |

### 暗色（dark）

| Token | 值 | 证据 |
|---|---|---|
| `--color-bg-base` | `#0A0A0A` | [公开主题变量] background 0 0% 3.9% |
| `--color-bg-sunken` | `#171717` | [决策] 主题值 #262626 与 card 档冲突；取截图实测侧栏 #171717（与 base 拉开一档）|
| `--color-bg-card` | `#171717` | [决策] 主题值 #0A0A0A 与 base 同色；取截图实测 #171717，与 base 拉开一档弥补无投影的卡片辨识度 |
| `--color-fg-primary` | `#FAFAFA` | [公开主题变量] foreground 0 0% 98% |
| `--color-fg-muted` | `#A1A1AA` | [公开主题变量] muted-foreground 0 0% 63.9%（7.72 vs base / 7.00 vs card）|
| `--color-fg-onPrimary` | `#171717` | [公开主题变量] primary-foreground 0 0% 9% |
| `--color-primary` | `#FAFAFA` | [公开主题变量] primary 0 0% 98% |
| `--color-primary-hover` | `#E4E4E7` | [推断] 明度 -4%（实现后须实测回填）|
| `--color-primary-active` | `#D4D4D8` | [推断] 明度 -8%（实现后须实测回填）|
| `--color-border` | `#262626` | [公开主题变量] border 0 0% 14.9% |
| `--color-border-strong` | `#71717A` | [决策] 控件边界档。修正：原 #61616B 仅 vs base 达标（3.23），vs card #171717 只有 2.93 < 3:1，提亮至 #71717A（4.10 vs base / 3.71 vs card）✅ |
| `--color-separator` | `#212121` | [截图测量] 行分隔 #252525 同档 |
| `--color-status-success` | `#4ADE80` | [决策] 暗色提亮一档（11.36 vs base / 10.29 vs card）|
| `--color-status-danger` | `#EF4444` | [决策] 暗色提亮一档 red-500（5.26 vs base / 4.76 vs card）|
| `--color-focus-ring` | `#D4D4D8` | [公开主题变量] ring 0 0% 83.1% |
| `--color-selection` | `#262626` | [推断] 选中态背景用 border 档灰 |

### 对比度核验总表（本轮复算，2026-12-24）

| 配对 | 明色 | 暗色 | 要求 |
|---|---|---|---|
| fg-primary / bg-base | 19.80 | 18.97 | ≥4.5:1 ✅ |
| fg-primary / bg-card | 19.80 | 17.18 | ≥4.5:1 ✅ |
| fg-muted / bg-base | 5.33 | 7.72 | ≥4.5:1 ✅ |
| fg-muted / bg-sunken | 4.89 | —（暗色 muted 不在 sunken 上使用，见规则 1）| ≥4.5:1 ✅ |
| fg-muted / bg-card | —（明色 card=base）| 7.00 | ≥4.5:1 ✅ |
| fg-onPrimary / primary | 17.18 | 17.18 | ≥4.5:1 ✅ |
| fg-onPrimary / primary-hover | 14.50 | 14.13 | ≥4.5:1 ✅（推断档）|
| fg-onPrimary / primary-active | 11.58 | 12.13 | ≥4.5:1 ✅（推断档）|
| border-strong / bg-base | 4.29 | 4.10 | ≥3:1 ✅ |
| border-strong / bg-sunken | 3.94 | 3.25 | ≥3:1 ✅ |
| border-strong / bg-card | 4.29 | 3.71 | ≥3:1 ✅ |
| status-success / bg-card | 3.22 | 10.29 | ≥3:1 ✅（仅卡片/表格底）|
| status-danger / bg-card | 4.83 | 4.76 | ≥3:1 ✅ |
| focus-ring / bg-base | 19.80 | 15.20* | 可辨识 ✅（2px outline）|

*暗色 focus-ring #D4D4D8 vs #0A0A0A = 15.20（同 fg-primary 档）。

### 颜色角色规则（使用约束）

1. **表面只用三档**：base / sunken / card。不允许第四档灰色表面。暗色下 card（#171717）与 base（#0A0A0A）拉开一档；明色 card=base、靠边框分层。[决策]
2. **强调色只有一个**：primary（明色近黑/暗色近白）。同一屏 primary 实底按钮 ≤1 个。[截图测量]（参考站 Quick Create 是唯一实底按钮）+ [决策]
3. **语义色不参与层级**：success/danger 只用于状态点、行内错误文字、趋势数字；不做大面积背景。[截图测量] + [决策]
4. **文字层级只有两级**：fg-primary / fg-muted。不允许第三级灰。[截图测量] + [决策]
5. **边框双轨制**：`--color-border`（装饰层，卡片/分隔，不承诺对比度）与 `--color-border-strong`（控件边界，≥3:1）分开使用，不混用。控件边界也可用背景差替代（如 Segmented 选中段）。[决策]（修正参考站全部 1.31:1 装饰边框的缺陷）
6. **状态不得只靠颜色**：语义色点必须伴随文字标签或形状差异。[决策]
7. **明色 status-success (#00A63E) 只在卡片/表格底上使用**：vs sunken 只有 2.95，不达标；sunken 上的状态展示改用文字（fg-muted）+ 语义色仅作点缀或加深一档。[决策]

## 2. 字体 Tokens

| Token | 值 | 证据 |
|---|---|---|
| `--font-family-body` | `"Inter", "SF Pro Text", "PingFang SC", "Microsoft YaHei", system-ui, sans-serif` | [决策] 参考站 Inter + 系统回退；中文环境必须含中文字体回退 |
| `--font-family-numeric` | 同 body + `font-variant-numeric: tabular-nums` | [推断] KPI 数值与表格数字列需等宽（参考站未显式开启，为改进点）|
| `--text-xs` | 12px / 1.33 | [截图测量]（分组标签、徽标数字）|
| `--text-sm` | 14px / 1.43 | [截图测量]（正文、表格、标签、导航）|
| `--text-base` | 16px / 1.5 | [截图测量]（页标题）|
| `--text-2xl` | 24px / 1.2 | [截图测量]（KPI 数值）|
| `--font-weight-regular` | 400 | [截图测量] |
| `--font-weight-medium` | 500 | [截图测量]（标签、状态行）|
| `--font-weight-semibold` | 600 | [截图测量]（卡片标题、页标题）|
| `--font-weight-bold` | 700 | [推断]（KPI 数值参考站用 text-2xl font-bold）|

**已删除的预留档**：`--text-lg`（18px，卡片标题）与 `--text-xl`（20px，预留）未进本批准表——前者归页面模式参考（卡片标题实际用 18px semibold，但批准的 Card 规格只覆盖容器本身，不含标题排版），后者无消费方（人工批准明确不批）。`--text-lg` 若后续卡片规格需要标题排版，作为待确认项提出（见 §8）。

### 字体规则

1. 尺寸档之间 ≥2px 递进；正文行高 ≥1.5，标题行高 1.2–1.33。[决策]
2. 页面同一屏内字号档 ≤4 种。[截图测量] + [决策]
3. 中文正文行高需 ≥1.6（CJK 字高高于拉丁）——本表行高为拉丁基准，中文渲染按 +0.1 调整（待确认项，见 §8）。[决策]

## 3. 间距 Tokens（4/8 刻度）

| Token | 值 | 证据 |
|---|---|---|
| `--space-1` | 4px | [截图测量]（元素内小间隙）|
| `--space-2` | 8px | [截图测量]（图标-文字间距）|
| `--space-3` | 12px | [截图测量]（Segmented 段内 padding）|
| `--space-4` | 16px | [截图测量+推断]（表格 cell padding、按钮左右 padding）|
| `--space-6` | 24px | [截图测量]（卡片 padding；shadcn 默认 px-6，截图 18–19.5 为缩放误差）|
| `--space-8` | 32px | [截图测量]（区块间距 34 实测 → 32 规范；主内容左右边距）|
| `--space-12` | 48px | [截图测量]（Header 高、大区块间隔）|

**已删除的预留档**：`--space-5`（20px）、`--space-10`（40px）无消费方，人工批准明确不批，已从刻度中删除（4/8 刻度完整性由其余档位保持）。

### 间距规则

1. **区块间距 > 区块内 padding**：主区块之间 `--space-8`（32），卡片内部 `--space-6`（24）。[截图测量] + [决策]
2. **所有间距必须落在刻度上**，禁止 5px/7px/13px 等杂值。[决策]
3. 组件内部（图标-文字、标签-输入框）用 1–3 档，不越过 `--space-4`。[决策]

## 4. 圆角 Tokens

| Token | 值 | 证据 |
|---|---|---|
| `--radius-sm` | 4px | [推断] badge/checkbox 档（实测 ≈4）|
| `--radius-md` | 6px | [推断] 按钮、输入框档（shadcn 派生偏小，取 6 适配桌面密度）|
| `--radius-lg` | 8px | [截图测量] 卡片、分段控件、下拉 |
| `--radius-full` | 9999px | [截图测量] pill、状态点 |

**已删除**：`--radius-none`（0）——无消费方，简化。

### 圆角规则

1. 全页圆角档 ≤3 种同时出现；pill 容器与卡片同用 `--radius-lg`。[决策]
2. 圆角不表达层级；层级靠背景/边框/字号。[决策]

## 5. 边框与阴影 Tokens

| Token | 值 | 证据 |
|---|---|---|
| `--border-width` | 1px | [截图测量] |
| `--shadow-none` | none | [截图测量]（卡片零阴影）|
| `--shadow-overlay` | `0 4px 12px rgba(0,0,0,0.08)` | [决策] 仅浮层（下拉、弹窗、popover）；卡片禁用 |
| `--ring-width` | 2px | [公开主题变量] focus ring |

### 边框规则

1. 内嵌元素（卡片、分隔线、表格行）只用 1px 装饰边框（`--color-border`）。[截图测量]
2. 可交互控件边界用 `--color-border-strong`（≥3:1）或背景差。[决策]
3. 浮层必须 `--shadow-overlay` + 边框。[决策]

## 6. 布局 Tokens

| Token | 值 | 证据 |
|---|---|---|
| `--sidebar-width` | 256px | [截图测量] |
| `--header-height` | 48px | [截图测量] |
| `--content-padding-x` | 32px（1024 视口降 24px）| [截图测量] + [决策] |
| `--bp-md` | 1024px | 最小支持视口 |
| `--bp-lg` | 1280px | 基准视口 |
| `--bp-xl` | 1440px | KPI 保持 4 列；更宽流体 |

**注**：布局 Tokens 属结构参考（页面模式层），本次未纳入组件实现范围；随 4 个组件一起实现时可安全使用（如 Card 不依赖布局 Tokens）。

## 7. 交互状态 Tokens（全局）

| Token | 值 | 证据 |
|---|---|---|
| `--state-hover-bg-shift` | 背景明度 -4%（明）/ +4%（暗）| [推断]（实现后须实测回填）|
| `--state-active-bg-shift` | 背景明度 -8%（明）/ +8%（暗）| [推断]（实现后须实测回填）|
| `--transition-fast` | `150ms ease`（颜色、背景）| [决策] |
| `--transition-normal` | `200ms ease`（尺寸、位置）| [决策] |
| `--focus-visible-style` | `outline: 2px solid var(--color-focus-ring); outline-offset: 2px` | [决策] |

### 交互规则

1. 所有可交互元素必须有可见 focus-visible（2px ring，offset 2px）。[决策]
2. 状态变化不得只靠颜色——hover 至少改变背景或边框之一。[决策]
3. 动效只用于颜色/背景/透明度（150ms）与进出场（200ms）；禁止 `transition: all`；遵循 `prefers-reduced-motion`。[决策]

## 8. 待确认项（实现前需人工/实测拍板）

1. **暗色 border-strong 提亮至 #71717A**：本轮发现原 #61616B vs card (#171717) 仅 2.93:1 不达标，已修正。提亮后与 fg-muted（#A1A1AA，分离度 1.89）仍可区分（一个是边线一个是文字，语义角色不同），观感需实现后确认。
2. **hover/active 色值为推断档**（`--color-primary-hover/active`、`--state-hover/active-bg-shift`）：实现后须截图实测回填，把 [推断] 改为 [实测]。
3. **中文行高补偿**（+0.1）：需真实中文渲染验证。
4. **`--text-lg`（18px 卡片标题）是否进组件规格**：批准的 Card 规格只覆盖容器；若实现时卡片需要内建标题排版，需另行走一次规格补充。

## 9. CSS Custom Properties 交付形式（实现层参考）

实现层（ui-library）落地时，Token 以 CSS custom properties 交付，前缀 `--ui-`。以下为与上表一一对应的完整定义块（同时给出明/暗两套；暗色通过 `:root[data-theme="dark"]` 或 `prefers-color-scheme` 切换，实现选其一并保持一致）：

```css
:root {
  /* color · light */
  --ui-color-bg-base: #ffffff;
  --ui-color-bg-sunken: #f5f5f5;
  --ui-color-bg-card: #ffffff;
  --ui-color-fg-primary: #0a0a0a;
  --ui-color-fg-muted: #6b6b6b;
  --ui-color-fg-on-primary: #fafafa;
  --ui-color-primary: #171717;
  --ui-color-primary-hover: #262626;   /* 推断档，实现后实测回填 */
  --ui-color-primary-active: #363636;  /* 推断档，实现后实测回填 */
  --ui-color-border: #e4e4e7;
  --ui-color-border-strong: #7a7a7a;
  --ui-color-separator: #f0f0f0;
  --ui-color-status-success: #00a63e;
  --ui-color-status-danger: #dc2626;
  --ui-color-focus-ring: #0a0a0a;
  --ui-color-selection: #e4e4e7;

  /* font */
  --ui-font-family-body: "Inter", "SF Pro Text", "PingFang SC", "Microsoft YaHei", system-ui, sans-serif;
  --ui-font-family-numeric: var(--ui-font-family-body);
  --ui-text-xs: 12px;
  --ui-text-xs--line-height: 1.33;
  --ui-text-sm: 14px;
  --ui-text-sm--line-height: 1.43;
  --ui-text-base: 16px;
  --ui-text-base--line-height: 1.5;
  --ui-text-2xl: 24px;
  --ui-text-2xl--line-height: 1.2;
  --ui-font-weight-regular: 400;
  --ui-font-weight-medium: 500;
  --ui-font-weight-semibold: 600;
  --ui-font-weight-bold: 700;

  /* spacing */
  --ui-space-1: 4px;
  --ui-space-2: 8px;
  --ui-space-3: 12px;
  --ui-space-4: 16px;
  --ui-space-6: 24px;
  --ui-space-8: 32px;
  --ui-space-12: 48px;

  /* radius */
  --ui-radius-sm: 4px;
  --ui-radius-md: 6px;
  --ui-radius-lg: 8px;
  --ui-radius-full: 9999px;

  /* border & shadow */
  --ui-border-width: 1px;
  --ui-shadow-none: none;
  --ui-shadow-overlay: 0 4px 12px rgba(0, 0, 0, 0.08);
  --ui-ring-width: 2px;

  /* interaction */
  --ui-transition-fast: 150ms ease;
  --ui-transition-normal: 200ms ease;
}

:root[data-theme="dark"] {
  /* color · dark */
  --ui-color-bg-base: #0a0a0a;
  --ui-color-bg-sunken: #171717;
  --ui-color-bg-card: #171717;
  --ui-color-fg-primary: #fafafa;
  --ui-color-fg-muted: #a1a1aa;
  --ui-color-fg-on-primary: #171717;
  --ui-color-primary: #fafafa;
  --ui-color-primary-hover: #e4e4e7;  /* 推断档 */
  --ui-color-primary-active: #d4d4d8; /* 推断档 */
  --ui-color-border: #262626;
  --ui-color-border-strong: #71717a;
  --ui-color-separator: #212121;
  --ui-color-status-success: #4ade80;
  --ui-color-status-danger: #ef4444;
  --ui-color-focus-ring: #d4d4d8;
  --ui-color-selection: #262626;
}
```

**CSS 变量命名注意**：上块为语义命名草案。前缀 `--ui-` 避免与宿主页面变量冲突。实现层若为 React/Vue 组件库，同一套变量也可映射为 JS 常量（`ui.color.bgBase`）导出，但 CSS 变量是唯一真源、JS 导出仅为派生，不得反向。
