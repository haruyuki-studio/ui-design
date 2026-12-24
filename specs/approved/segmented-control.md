# Segmented Control（分段控制器）— 组件规格（approved）

- **状态**：approved
- **批准依据**：MKACG-1063 人工批准（lxz，2026-12-24，issue `01a2a781-0a74-73a5-9a18-dc2d7a473c22`）。批准范围 = `default` 变体。
- **来源**：shadcn Dashboard 图表时间范围切换提取（截图抓取 2026-12-24；交互态未捕获，hover/active 为推断档）
- **Tokens 引用**：见 `tokens/approved/shadcn-dashboard.md`

## 1. 变体

| 变体 | 状态 | 说明 |
|---|---|---|
| `default` | ✅ approved | 灰底容器 + 白色选中段（图表时间范围切换）|

## 2. 尺寸与结构

| 属性 | 值 | Token | 依据 |
|---|---|---|---|
| 容器高度 | 36px（h-9）| — | [截图测量 35 → 规范 36] |
| 容器圆角 | 8px | `--radius-lg` | [截图测量] |
| 容器背景（明）| `--color-bg-sunken` #F5F5F5 | | [截图测量 + 决策] |
| 容器背景（暗）| `--color-bg-card` #171717（在 base 页面上）| | [截图测量 + 决策]（暗色 sunken=card 同值，语义上用「比所在页面底高一档」的表面）|
| 容器边框 | 1px `--color-border` | | [截图测量] |
| 容器内 padding | 3px（四边，容纳选中段边框）| —（3px 为派生值：36 − 30 段高 ÷ 2）| [推断] |
| 段高度 | 30px（= 容器 36 − padding 3×2）| — | [推断] |
| 段内文字 | 14px / 1.43，weight 500 | `--text-sm` / `--font-weight-medium` | [截图测量] |
| 段内 padding 左右 | 12px | `--space-3` | [截图测量] |
| 选中段背景 | `--color-bg-base`（明 #FFFFFF / 暗 #0A0A0A）| | [截图测量] |
| 选中段边框 | 1px `--color-border` | | [截图测量] |
| 选中段圆角 | 6px（比容器小一档，留 2px 视觉间隙）| `--radius-md` | [推断]（参考站选中段嵌在容器内）|
| 段间距 | 0（相邻贴合，靠选中段背景+边框区分）| — | [截图测量] |

**结构**：

```
┌─────────────────────────────────────────┐ ← 容器 h=36，bg-sunken，radius-lg 8
│ ┌──────────┐                              │    padding 3
│ │ Last 3mo │  30 days   │  7 days         │ ← 段 h=30，等宽或不等（内容+24 padding）
│ └──────────┘                              │    选中段：bg-base + 1px border + radius 6
└─────────────────────────────────────────┘
```

## 3. Tokens 引用（完整映射）

| 用途 | Token | 明色 | 暗色 |
|---|---|---|---|
| 容器背景 | `--color-bg-sunken`（明）/ `--color-bg-card`（暗，见 §2 注）| #F5F5F5 | #171717 |
| 容器/选中段边框 | `--color-border` | #E4E4E7 | #262626 |
| 选中段背景 | `--color-bg-base` | #FFFFFF | #0A0A0A |
| 段文字（default/hover/active）| `--color-fg-primary` | #0A0A0A | #FAFAFA |
| 选中段文字 | `--color-fg-primary` | #0A0A0A | #FAFAFA |
| 容器圆角 | `--radius-lg` | 8px | 8px |
| 选中段圆角 | `--radius-md` | 6px | 6px |
| focus ring | `--color-focus-ring` + `--ring-width` | #0A0A0A 2px | #D4D4D8 2px |

**选中态的可识别性依据**：选中段 vs 容器背景对比仅 1.09（明）/1.10（暗）——**低于 3:1**，但选中段的 1px 边框（`--color-border` vs 容器 sunken = 1.38 明 / vs card 1.31 暗）同样低。**规则**：选中态识别**不依赖**对比度达标的背景差，而依赖「唯一带边框+满高亮段」的结构差异 + `aria-pressed`/`aria-selected` 语义；这与参考站一致（灰底上的白段是装饰级区分，屏幕阅读器靠语义）。若实测发现视觉混淆，降级方案见待确认项 1。

## 4. 状态矩阵

| 状态 | 表现 | 依据 |
|---|---|---|
| default | 见 §2 | [截图测量] |
| hover（未选中段）| 段文字保持 fg-primary，背景**不变**（容器已灰）；光标 pointer。若要更强反馈，段背景明度 -2%（推断档）| [推断] |
| hover（选中段）| 无变化（已是选中态，不重复强调）| [推断] |
| focus-visible | 2px ring（`--color-focus-ring`）包在**段**上，offset 2px；Tab 到达第一段，左右方向键移动，Enter/Space 不触发（切换即时发生在方向键移动时——radio 模式，见 §6）| [推断]（系统级规则）|
| active（按下）| 段背景明度 -4%（明）/ +4%（暗）| [推断] |
| selected | 选中段：bg-base + 1px border + radius 6（§2）| [截图测量] |
| disabled | 整组降不透明度 50% + cursor not-allowed；选中段保持但不可切换 | [决策] |
| error | 不适用（选项切换无错误语义）| — |
| loading | 不适用（选项静态；数据加载由控件管理的图表自身显示 loading）| — |

## 5. 无障碍要求

| 项 | 规格 |
|---|---|
| 焦点顺序 | 容器为 `role="radiogroup"`；Tab 只到达**组一次**（roving focus：Tab 进组聚焦选中段，Tab 离组离开），组内用左右方向键移动 |
| 键盘操作 | 左右（或上下）方向键切换选中（即时切换，radio 语义）；Home/End 跳首末段；Enter/Space 无操作（已选中无需确认）|
| 对比度 | 段文字 fg-primary vs 容器背景：19.80 ✅（明）/ 17.18 ✅（暗，FAFAFA vs 171717）；选中识别不靠背景差（§3 注）|
| ARIA | 容器 `role="radiogroup"` + `aria-label`（如「时间范围」）；每段 `role="radio"` + `aria-checked`；或实现为 `tablist/tab` 若语义是视图切换——**用 radio 语义**（切换是互斥选择而非内容标签页，见约束 2）|
| disabled | 每段 `aria-disabled="true"` 且容器 `aria-disabled="true"`（组禁用时 roving focus 保留组可达但段不可操作）|

**ARIA 实现要点**：

```html
<div role="radiogroup" aria-label="时间范围" class="segmented">
  <button role="radio" aria-checked="true"  class="segmented__item is-selected">Last 3 months</button>
  <button role="radio" aria-checked="false" class="segmented__item">30 days</button>
  <button role="radio" aria-checked="false" class="segmented__item">7 days</button>
</div>
```

（实现层用 `<button>` 而非原生 `<input type="radio">`：需要键盘 roving focus 与样式控制；语义由 role 补足。）

## 6. API 建议

```ts
interface SegmentedControlItem {
  /** 选项值（稳定 id，不随文案变化）*/
  value: string;
  /** 显示文字 */
  label: string;
  /** 禁用单个选项（可选，默认 false）*/
  disabled?: boolean;
}

interface SegmentedControlProps {
  /** 选项列表，2–5 个（约束 1）*/
  items: SegmentedControlItem[];
  /** 选中值（受控）*/
  value: string;
  /** 选中变化回调；受控模式必给 */
  onChange: (value: string) => void;
  /** 组的可访问名称（aria-label），必填 */
  'aria-label': string;
  /** 整组禁用，默认 false */
  disabled?: boolean;
  className?: string;
}
```

- **默认值**：`disabled: false`；`value`/`onChange` 必填——**只做受控**，不做非受控（内部记忆选中态会在表单重置/数据刷新时漂移；分段控制几乎总由父级状态驱动，非受控模式收益低、坑多）。
- **受控/非受控**：**仅受控**（无 defaultValue）。理由：参考站用法是图表联动（父级状态），且 0.x 阶段接口最小化；若未来需要非受控，加 `defaultValue` 并让组件内部 useState 初始化一次——破坏性变更允许的窗口期内再补。
- **键盘行为内建**：roving focus + 方向键切换**由组件实现**（使用方不写键盘逻辑）；`aria-checked` 同步。
- **禁止的 props**：`children`（选项只能走 items，防止混入非受控 DOM）、`variant`（只有一个变体）。

**实现层注意事项**：
- roving focus 实现：组内维护 `tabIndex`（选中段 0，其余 -1）；方向键按下→更新 value→焦点移到新选中段。
- 方向键切换即时提交（radio 模式），**不要**做成「方向键移动焦点 + Enter 确认」（那是 menu 模式，误用会导致两次按键）。
- 段等宽不是硬性要求——文字长短不一时按内容+padding 自然宽（参考站三段近似等宽因文字相近）；等宽留给使用方 CSS（`grid-auto-columns: 1fr`）。

## 7. 约束与用法

1. 段数 2–5；超过 5 个改用下拉选择。[决策]
2. 用于「同维度互斥切换」（时间范围、视图模式）；**不用于导航**（导航用 Tabs，页面模式层）。[决策]
3. 键盘：左右方向键在段间移动（即时切换），Tab 到组即可；不逐段 Tab。[决策]
4. 选中段必须有明确背景差 + 边框（白段 vs 灰容器），不得只加粗文字。[截图测量 + 决策]
5. 若一屏出现多个 Segmented（如多个图表各自有时间范围），各自独立状态，不共享 value。[决策]

## 8. 待确认项

1. **选中态对比度**：选中段 bg-base vs 容器 sunken 仅 1.09:1，识别依赖结构差异（边框+满高段）而非对比度，与参考站一致。若实现后实测发现视觉混淆（尤其暗色），备选方案：选中段背景改 `--color-bg-card` 基础上加 `--color-border-strong` 边框（≥3:1），或选中段加 `inset shadow`。需实测后拍板。
2. **hover 段背景 -2% 是否保留**：容器本身是灰底，未选中段 hover 再加深可能引起「灰上加灰」浑浊。备选：hover 只变光标 + 文字不变（弱反馈），或加深 2%（当前推断档）。实现后对比两方案定稿。
3. **容器暗色背景的语义**：暗色下 sunken 与 card 同为 #171717。组件在 base 页面（#0A0A0A）上时用 #171717 是「升一档」，但若组件被放进 card（#171717）内，容器与 card 同色——需要在 card 内使用时改用 `--color-bg-sunken` 概念上的「再升一档」（如 #262626）还是允许同色（靠容器边框区分）。建议：允许同色 + 边框区分（与明色 card 上 sunken 容器一致），实现后确认。
