# DESIGN.md — ui-design 仓库设计总纲

> 本文件是 ui-design 仓库的设计总入口。每次设计任务的视觉方向、Tokens 变更与规格产出在此登记；具体候选规格见 `tokens/candidate/` 与 `specs/candidate/`，参考分析见 `references/`。

---

## MKACG-1063 · shadcn/ui Dashboard 示例设计规律提取（candidate）

- **状态**：candidate
- **来源**：https://ui.shadcn.com/examples/dashboard（截图抓取日期 2026-12-24，桌面端 1334×1412 逻辑分辨率 @2x，明/暗两套）
- **任务**：提取该示例的布局结构、密度节奏与 Tokens 规律，形成我们自己的视觉方向与候选规格。**不复制其成品观感**（shadcn 是被复制最多的模板，参考它取结构与节奏，不取它的最终气质）。
- **详细产出**：
  - 参考分析：`references/shadcn-dashboard-2026-12-24.md`
  - Tokens 候选：`tokens/candidate/shadcn-dashboard-extraction.md`
  - 组件规格候选：`specs/candidate/`（card、header、kpi-card、segmented-control、tabs-pill、status-dot、data-table）
- **是否建议晋升**：**是**（限 Tokens 的「中性面 + 单色强调 + 4/8 间距节奏」结构规律与若干组件规格；不晋升任何具体色值）。晋升决策需人工批准，见 issue。

### 视觉方向（本任务结论）

单色中性系 + 无彩色强调色。整个界面只用一层「纸面白 / 略灰的侧栏 / 更灰的分隔」构成深度，卡片不投影，靠 1px 边框与极低对比的背景分层表达层级。强调动作是唯一的深色实体（近黑按钮），语义色（绿点/红字）只出现在状态指示里，面积小于 1% 的页面。信息密度偏高：KPI 值用 24px 粗体与 14px 标签的强对比、表格行高 53px、留白集中在区块之间（25–32px）而非区块内部。明暗两套完全对称：暗色不是「白纸变黑」，而是把明度轴整体压低 8–10 个明度百分点，保持同一套 3 级文字层次。

（详细规律与证据见 `references/shadcn-dashboard-2026-12-24.md`；本方向取 shadcn 的结构与节奏，不取其成品观感。）

### Tokens 变更摘要

本任务未改动仓库既有 Tokens（仓库此前为空）。新增 `tokens/candidate/shadcn-dashboard-extraction.md`，定义 3 级表面、2 级文字、1 个强调色、语义状态色、4/8 间距刻度、5 档圆角、1px 边框体系（装饰/控件边界双轨），全部标注证据来源（截图测量 / 公开主题变量 / 推断 / 决策）并通过对比度复算（正文 ≥4.5:1、控件边界 ≥3:1）。

### 变更记录

- 2026-12-24 · MKACG-1063 · 初始提取 shadcn Dashboard 示例规律，建立 DESIGN.md 与首批 candidate Tokens/规格 · 非破坏性
