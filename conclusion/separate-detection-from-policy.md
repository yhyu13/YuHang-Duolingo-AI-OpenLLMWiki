---
type: conclusion
claim: "当存在政策豁免且审核结果回流训练或评估感知模型时，应将感知检测真伪与违规判定分开记录"
status: guard
confidence: high-inference
scope_boundary: "源自 DET 视觉耳机检测与助听器医疗豁免案例（非 copy-typing 击键检测）的数据模式守则，仅适用于感知对象存在合法政策例外且人工复核标签会回流用于检测器训练或评估的系统；纯执法不回流训练的流程合并按钮不会污染模型，且 raw/ 未报告拆分前后模型精度的定量对比（official-notes 中 TypeScript 代码仅为编辑部二次示意）。"
evidence_sources:
  - "[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L128-L138]]"
  - "[[raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L94-L96]]"
evidence_hashes:
  - "raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L128-L138:0616c529cae04f1eab1dee98c257cdc3970e611ded1e2140cc29e6349451f67f"
  - "raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L94-L96:d3c466d286c63820862cc4e99148fa26f1b05bc9e5502f8a5b9eed2bb388ac80"
related_entities:
  - "[[entity/interaction-feedback-data]]"
  - "[[entity/duolingo-english-test-proctoring]]"
  - "[[entity/copy-typing-detection]]"
falsification_condition: "若在存在高频政策豁免（如助听器）且复核标签直接回灌训练感知检测器的系统中，长期合并记录单一违规布尔值与拆分记录相比未造成检测器假阴性漂移或评估失真，则本守则失效。"
strongest_dissent: "对人工审核员每条警报拆分多个结构化问题会增加单次审核认知负担与操作耗时；若训练数据另由独立感知标注团队生产，业务端单一执法按钮更为高效。"
debate_ref: "debates/separate-detection-from-policy.md"
updated: 2026-12-30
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

### 三席辩论裁决摘要 (Pro-Forum Tribunal Verdict)
- **裁决状态**: `guard` (`epistemic_zone: truth_core`, `confidence: high-inference`)
- **适用边界 (scope_boundary`)**: 源自 DET 视觉耳机检测与助听器医疗豁免案例（非 copy-typing 击键检测）的数据模式守则，仅适用于感知对象存在合法政策例外且人工复核标签会回流用于检测器训练或评估的系统；纯执法不回流训练的流程合并按钮不会污染模型，且 raw/ 未报告拆分前后模型精度的定量对比（official-notes 中 TypeScript 代码仅为编辑部二次示意）。
- **辩论回执**: [[debates/separate-detection-from-policy.md]]
- **裁决理由**: 采纳检方 IND-01（fatal）与 IND-02（scope_leak）：原卡从单一助听器/耳机定性界面重设计案例推出无条件普适强制命题（“必须分开记录”），缺乏拆分前后检测器重训精度的定量数据，且忽略了审核结果不回灌训练感知模型时不发生训练标签污染的前提（official-notes.md#L96 显式以“If that answer is also used as detector feedback”为条件）。依据法则 2 禁止 verified，采纳辩方收敛后的架构守则（guard）；同时依据法则 1 与 IND-02 将越界引入二次编辑部 TypeScript 示意引语的 #L94-L98 收缩为精确对应助听器机制的 #L94-L96，并在边界中澄清该案例属视觉耳机检测而非 copy-typing 击键检测。
