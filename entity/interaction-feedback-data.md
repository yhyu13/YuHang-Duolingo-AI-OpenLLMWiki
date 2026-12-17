---
type: entity
category: pattern
aliases:
  - 交互反馈数据
  - 决策数据
  - Interaction Feedback Data
  - Decision Data as a Parameter
status: solid
created: 2026-12-17
updated: 2026-12-17
---

# 交互反馈数据 (Interaction Feedback Data)

### 定义 (Definition)
把人在与 AI 交互时产生的批准、修改、删除、提问、追问与拒绝等行为，当作评估与训练模型的带标签信号；交互设计因此也是数据采集设计。

### 核心机制与特征 (Mechanisms & Properties)
- 讲者把“交互 → 人类行为 → 数据 → 评估/下一轮模型”看作闭环；人机交互产生的数据是下一轮迭代的燃料（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L100-L106]]）。
- 如果用户先批准、随后手工修改或删除，而日志只记到“批准”，系统会把失败记成成功并污染数据；应测量 AI 提案与用户最终保留内容之间的 diff（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L212-L220]]）。
- 检测正确性与违规判定必须分开：耳机检测对助听器是正确检测，但不应判违规；合并成一个“是/否”会把政策例外错误地记成检测器错误（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L128-L138]]）。
- 提问、解释请求与追问也是反馈信号，可能反映低信任、错误或答案缺口；应结合内容与情绪解读，而非简单当成错误证据（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L222-L224]]）。
- 明确反馈要在正确的接触点收集，并保留足够细微差别，不能只靠点赞/点踩（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L244-L246]]）。

### 边界与典型误区 (Boundaries & Common Fallacies)
- **典型混淆**：交互数据不等于干净的真值。用户批准可能是橡皮图章，提问也可能是误解；需要结构化设计并谨慎解释。
- **适用边界**：采集交互数据还涉及隐私、同意与存储成本；并非所有交互都应进入训练集。

### 关联实体 (Related Entities)
- 数据设计: [[entity/evaluation-first-design]]
- 交互模式: [[entity/discernment-oriented-interaction]]
- 被污染的来源: [[entity/rubber-stamp-review]]
