---
type: entity
category: problem
aliases:
  - 橡皮图章式审核
  - 盖章式审批
  - Rubber-Stamp Review
  - Rubber Stamping
status: solid
created: 2026-12-17
updated: 2026-12-17
---

# 橡皮图章式审核 (Rubber-Stamp Review)

### 定义 (Definition)
审核动作退化为对 AI 输出的批准或确认，而缺少独立证据收集与思辨；它既降低决策质量，也把虚假的“批准”变成训练与评测数据。

### 核心机制与特征 (Mechanisms & Properties)
- 高风险考试中，审核员接受伪造警报，把 AI 信号当成结论（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L70-L82]]）。
- 编码 Agent 的两个极端都会制造橡皮图章：一次性给出跨文件巨型 diff，开发者先批准再事后检查；或每改一个文件/函数就请求批准，开发者被不断打断后只会反复点“是”（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L162-L170]]）。
- 交互方式决定数据质量：只记录批准会让系统把“批准后又被人工修复”的结果误记为成功（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L212-L220]]）。

### 边界与典型误区 (Boundaries & Common Fallacies)
- **典型混淆**：并非所有批准都是橡皮图章。高批准率只有在“批准确实代表系统需要的独立判断”时才有意义（[[raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L85-L88]]）。
- **适用边界**：低风险、低监督的场景可以保持无缝体验；是否需要重闸门取决于决策风险与所需推理（见 [[entity/friction-and-review-gates]]）。

### 关联实体 (Related Entities)
- 成因: [[entity/cognitive-surrender]]、[[entity/automation-bias]]
- 数据后果: [[entity/interaction-feedback-data]]
- 设计对策: [[entity/discernment-oriented-interaction]]、[[entity/friction-and-review-gates]]
