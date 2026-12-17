---
type: conclusion
claim: "摩擦不是越多越好，应与决策风险和任务所需推理相匹配"
status: provisional
confidence: high-inference
evidence_sources:
  - "[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L200-L210]]"
  - "[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L240-L242]]"
  - "[[raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L163-L171]]"
related_entities:
  - "[[entity/friction-and-review-gates]]"
  - "[[entity/discernment-oriented-interaction]]"
  - "[[entity/rubber-stamp-review]]"
falsification_condition: "若对所有任务统一增加或减少摩擦都能同时提升高风险决策质量与低风险用户体验，则该结论失效。"
strongest_dissent: "高风险场景的错误代价极高，统一强摩擦即使牺牲部分低风险体验也可能更安全；按风险匹配难以量化。"
updated: 2026-12-17
---

# 摩擦要与决策风险匹配

### 核心主张声明 (Claim Statement)
摩擦不是越多越好。只有在高风险、需要仔细推理的节点加入结构化复核闸门和有意的减速，低风险、低监督的交互则保持无缝，才能既保护决策质量又不破坏体验。

### 论证链条 (Chain of Reasoning)
1. **经验现象 (Observation)**：讲者建议把摩擦建在风险所在之处；高风险如 DET 需要放慢并认真思考，而低监督的闲聊式 AI 应尽量无缝（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L200-L210]]）。
2. **机制演绎 (Deduction)**：摩擦与复核闸门若设计得当，能迫使 [[entity/rubber-stamp-review]] 让位于有质量的决定；若用错地方，只会制造噪音并损害体验（[[raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L163-L171]]）。
3. **备选解释排除 (Alternative Rejection)**：不是所有场景都该“无摩擦”，也不是所有场景都该“重审批”；讲者明确按风险区分。

### 证伪条件与失效边界 (Falsification Boundary)
若统一增加或减少摩擦在所有场景都能同时提升高风险决策质量与低风险用户体验，则本结论失效。

### 铁人反方论据 (Steel-man Counter-Argument)
高风险错误代价极高，统一强摩擦即使牺牲部分低风险体验也可能更安全；“按风险匹配”在实践中难以量化，可能成为随意增减闸门的借口。

### 采纳代价与代偿 (Cost & Trade-offs)
需要按场景评估风险、设计不同强度的闸门并持续测量；过度摩擦会损害低风险产品的留存与效率，不足则退化为橡皮图章。
