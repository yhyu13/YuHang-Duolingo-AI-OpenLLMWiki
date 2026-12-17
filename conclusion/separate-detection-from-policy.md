---
type: conclusion
claim: "检测正确与违规成立必须分开记录，否则政策例外会污染训练标签"
status: provisional
confidence: high-inference
evidence_sources:
  - "[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L128-L138]]"
  - "[[raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L94-L98]]"
related_entities:
  - "[[entity/interaction-feedback-data]]"
  - "[[entity/duolingo-english-test-proctoring]]"
  - "[[entity/copy-typing-detection]]"
falsification_condition: "若把检测正确性与违规判定合并为单一标签长期运行，既不产生系统性标签偏差，也不损害政策公平性与模型训练，则该结论失效。"
strongest_dissent: "合并成一个按钮能减少审核员负担与培训成本；只要不把审核结果直接用于训练检测器，单一问题可能已经足够。"
updated: 2026-12-17
---

# 检测正确与违规成立必须分开记录

### 核心主张声明 (Claim Statement)
一个“是/否”问题可能同时捆绑了两个不同判断：模型是否看对了，以及这件事是否构成违规。把二者合并记录，会把政策例外错误地写成检测器错误，污染训练标签。

### 论证链条 (Chain of Reasoning)
1. **经验现象 (Observation)**：耳机检测中，助听器会被模型正确识别为“类耳机物体”，但佩戴助听器不应判违规；审核员为避免误罚而点“否”，若该答案被当作检测器反馈，就会被记成检测错误（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L128-L138]]）。
2. **机制演绎 (Deduction)**：模型反馈与政策决定是两类不同的数据；只有分开记录 detectionCorrect 与 violationWarranted，才能既保留公平执法，又给 [[entity/copy-typing-detection]] 类检测器提供正确标签（[[raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L94-L98]]）。
3. **备选解释排除 (Alternative Rejection)**：这不是审核员误操作，而是界面把两个问题压缩成一个布尔值造成的结构性混淆。

### 证伪条件与失效边界 (Falsification Boundary)
若长期部署证明合并标签不会造成系统性偏差，且不影响政策公平与模型训练，则本结论失效。

### 铁人反方论据 (Steel-man Counter-Argument)
单一按钮降低认知负担和培训成本；如果团队不把审核结果直接回灌给检测器，而只用它做处罚决定，合并问题可能是可接受的简化。

### 采纳代价与代偿 (Cost & Trade-offs)
需要更复杂的审核界面与数据结构（多个字段、分类选项），并要求下游系统正确区分“检测反馈”与“政策决定”的用途。
