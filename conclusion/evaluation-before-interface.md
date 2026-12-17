---
type: conclusion
claim: "评估口径必须在界面完成前定义，并反向决定交互收集哪些证据"
status: provisional
confidence: high-inference
evidence_sources:
  - "[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L226-L230]]"
  - "[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L108-L116]]"
  - "[[raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L185-L189]]"
related_entities:
  - "[[entity/evaluation-first-design]]"
  - "[[entity/interaction-feedback-data]]"
  - "[[entity/discernment-oriented-interaction]]"
falsification_condition: "若产品先完成界面、事后补充的评估指标同样有效，且与交互设计无关，则该结论失效。"
strongest_dissent: "过早锁定指标会让团队错过真实用户行为中涌现的信号；先上线再迭代评估往往更快。"
updated: 2026-12-17
---

# 评估口径要在界面完成前定义

### 核心主张声明 (Claim Statement)
不要等系统做完再问“能拿什么数据来评估”。先定义整个 AI 系统的成功标准、具体指标和所需数据，再让这些要求反向塑造界面与交互。

### 论证链条 (Chain of Reasoning)
1. **经验现象 (Observation)**：讲者建议停止把评估当作事后问题，而是主动定义成功指标与所需数据（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L226-L230]]）。
2. **机制演绎 (Deduction)**：界面决定能采集什么信号；只有先明确需要哪些证据，才能设计出 [[entity/interaction-feedback-data]] 所需的接触点与结构（[[raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L185-L189]]）。
3. **备选解释排除 (Alternative Rejection)**：这不是“先写指标再看情况”，而是让指标与交互共同设计，避免上线后才发现关键信号没被记录。

### 证伪条件与失效边界 (Falsification Boundary)
若先做界面、事后补指标同样有效，且评估质量与交互设计无关，则本结论失效。

### 铁人反方论据 (Steel-man Counter-Argument)
过早锁定指标会限制探索；真实用户行为常常在系统上线后才显现，迭代式评估可能比前置规划更贴近实际。

### 采纳代价与代偿 (Cost & Trade-offs)
需要前期投入指标设计与跨团队对齐，可能拖慢界面开发；指标也可能随产品演进而调整，需要定期复核。
