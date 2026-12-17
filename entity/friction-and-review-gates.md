---
type: entity
category: pattern
aliases:
  - 摩擦与复核闸门
  - 有意的减速
  - Friction and Review Gates
status: solid
created: 2026-12-17
updated: 2026-12-17
---

# 摩擦与复核闸门 (Friction and Review Gates)

### 定义 (Definition)
在决策风险高、需要仔细推理的节点刻意加入结构化停顿和复核闸门，而在低风险、低监督的场景保持无缝体验的设计原则。

### 核心机制与特征 (Mechanisms & Properties)
- 讲者提出：为了让注意力持续，要把摩擦建在风险所在之处；高风险如 DET 需要放慢并认真思考（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L200-L206]]）。
- 低监督、以愉悦为目标的对话系统则应尽量无摩擦、无缝（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L208-L210]]）。
- 结构化闸门要能引出“做决定所需的思考”，而不是制造噪音；提前暴露假设、在需要时让用户权衡取舍（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L194-L198]]）。
- 编码 Agent 场景：避免一次性巨型 diff 和频繁琐碎打断，改用有意义、可管理的审阅单元（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L172-L180]]）。

### 边界与典型误区 (Boundaries & Common Fallacies)
- **典型混淆**：摩擦不是越多越好。无关的停顿只会损害体验；原则是让摩擦与决策风险、任务所需推理相匹配。
- **适用边界**：这是设计原则与案例，不是关于最佳摩擦强度的定量实验；具体阈值需按产品风险另行验证。

### 关联实体 (Related Entities)
- 上位目标: [[entity/discernment-oriented-interaction]]
- 相关模式: [[entity/evaluation-first-design]]、[[entity/interaction-feedback-data]]
- 要避免的失效: [[entity/rubber-stamp-review]]
