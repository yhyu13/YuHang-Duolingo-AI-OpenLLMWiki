---
type: entity
category: pattern
aliases:
  - 评估先行设计
  - 先把评估设计进系统
  - Evaluation-First Design
status: provisional
created: 2026-12-17
updated: 2026-12-17
---

# 评估先行设计 (Evaluation-First Design)

### 定义 (Definition)
在界面完成之前先定义 AI 系统“什么算成功”、具体指标与改进所需数据，再让这些要求反向决定交互如何收集证据。

### 核心机制与特征 (Mechanisms & Properties)
- 讲者建议停止“先造系统再问怎么评估模型”，而是主动定义成功标准、具体指标和所需数据，并让这些决定塑造交互设计（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L226-L230]]）。
- 结构化的输入输出（表单、表格、标记 UI）和复核闸门，把交互变成可用的证据采集点（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L232-L242]]）。
- 交互产生的数据应能直接用于评估与下一轮迭代，减少事后清洗和重建标注的成本（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L108-L116]]）。

### 边界与典型误区 (Boundaries & Common Fallacies)
- **典型混淆**：评估先行不是无止境的前期规划；它要求在动手做界面前先想清楚“要什么证据”，而不是等上线后再补指标。
- **适用边界**：这是讲者的设计原则，未给出对照实验证明其普遍优于迭代式开发；指标也会随产品变化而调整。

### 关联实体 (Related Entities)
- 数据层: [[entity/interaction-feedback-data]]
- 交互层: [[entity/discernment-oriented-interaction]]、[[entity/friction-and-review-gates]]
