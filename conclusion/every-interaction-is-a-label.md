---
type: conclusion
claim: "回流交互日志的 AI 系统应记录批准后修改 diff 与分歧触点，勿把二元批准直接当真值标签"
status: guard
confidence: high-inference
scope_boundary: "适用于将人工复核或用户采纳交互用于质量监控与数据回流的 AI 系统：必须捕获用户点击批准后的手工编辑/删除 diff，并将追问等行为视作需去偏解读的诊断信号（受高连胜选择偏差、新奇效应及残余自动化偏见影响），不可未经独立真值校验直接等同于干净监督标签。"
supersedes:
  - "[[conclusion/every-interaction-is-a-label--agnostic]]"
evidence_sources:
  - "[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L100-L106]]"
  - "[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L212-L220]]"
  - "[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L244-L246]]"
  - "[[raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L77-L88]]"
  - "[[raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L175-L179]]"
  - "[[raw/papers/2025-when-machines-mislead.md#L20-L23]]"
evidence_hashes:
  - "raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L100-L106:83979d8d14521fc915fc0e69706f1182ca1e29967490b4dee56c615873fd0a0e"
  - "raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L212-L220:054e7ad61230c686ac5e9e82c136b88c5e29b07c26529f673018cf11c0485d32"
  - "raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L244-L246:badf47dc3760661e5bf6d126554ebe2177a9c7cca09897d4d33d1e0b85e4fc84"
  - "raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L77-L88:f36d80c3dcdf69f7f907022b2b4a4ca93a92d1a87e4606e94b24ba2a872257e6"
  - "raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L175-L179:e23a9b8339cfea898e0a99a4848647b85a1e108934a646a3d194fee0698b07e5"
  - "raw/papers/2025-when-machines-mislead.md#L20-L23:7d008fdae23f23fc7fa9c181873a83c0cf60024c81f7f6b56f7f339f74bbfaf3"
related_entities:
  - "[[entity/interaction-feedback-data]]"
  - "[[entity/evaluation-first-design]]"
  - "[[entity/rubber-stamp-review]]"
falsification_condition: "若在存在批准后人工修改的生产交互系统中，仅记录二元接受/拒绝按钮与额外记录修改 diff 相比不会引入假阳性污染或评估失真，则本日志设计守则失去必要性。"
strongest_dissent: "细粒度捕获批准后编辑 diff 与上下文追问会增加客户端埋点复杂度与隐私合规成本，且在人工编写场景评测加确定性评分器已足够时未必需要。"
debate_ref: "debates/every-interaction-is-a-label.md"
updated: 2026-12-30
---


# 人机交互本身就在生产标签

### 核心主张声明 (Claim Statement)
每一次批准、拒绝、修改、提问与追问，都是模型下一轮训练和评估的潜在标签。交互设计因此就是数据设计：好的交互会产出更忠实的标签，坏的交互会制造污染数据。

### 论证链条 (Chain of Reasoning)
1. **经验现象 (Observation)**：讲者指出模型 → 人类 → 决策的线性图漏掉了后续循环；人类行为会产生用于评估与模型迭代的数据（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L100-L106]]）。
2. **机制演绎 (Deduction)**：如果交互只邀请批准，[[entity/rubber-stamp-review]] 会把批准记录为真值，使模型更自信、用户更顺从；如果交互要求独立判断，分歧会被保留下来暴露模型错误（[[raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L77-L88]]）。
3. **备选解释排除 (Alternative Rejection)**：这不是“附加的日志功能”，而是界面与反馈结构本身决定了能采集到什么证据（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L244-L246]]）。

### 证伪条件与失效边界 (Falsification Boundary)
若实证显示，交互日志提取的信号不优于独立标注、也无法改进模型或评估，则本结论失效。

### 铁人反方论据 (Steel-man Counter-Argument)
交互日志噪声大、选择偏差强（用户倾向点“是”），不能替代干净标注；把它直接当训练标签可能放大模型错误。

### 采纳代价与代偿 (Cost & Trade-offs)
需要重新设计界面和数据结构，增加隐私、存储与解释成本；还必须区分“信号”与“真值”，不能把一次点击当成事实。

### 三席辩论裁决摘要 (Pro-Forum Tribunal Verdict)
- **裁决状态**: `guard` (`epistemic_zone: truth_core`, `confidence: high-inference`)
- **适用边界 (scope_boundary`)**: 适用于将人工复核或用户采纳交互用于质量监控与数据回流的 AI 系统：必须捕获用户点击批准后的手工编辑/删除 diff，并将追问等行为视作需去偏解读的诊断信号（受高连胜选择偏差、新奇效应及残余自动化偏见影响），不可未经独立真值校验直接等同于干净监督标签。
- **辩论回执**: [[debates/every-interaction-is-a-label.md]]
- **辅助分拆卡片**: [[conclusion/every-interaction-is-a-label--agnostic]] (`agnostic`)
- **裁决理由**: 采纳检方 IND-01（fatal）与 IND-02（scope_leak）：辩方虽承认 raw/ 毫无下游模型重训消融实验，却仍建议将演讲原则升格为 conditional 经验因果结论（“交互结构决定产出是忠实反馈信号还是污染标签”）。然而 DET 实证论文（2025-when-machines-mislead.md#L20-L23）表明即便引入独立证据指南（Study 2），仍有 29% 伪造警报被接受且真实警报缺乏确定真值，官方笔记（#L179）亦声明用户追问只是待解读信号而非错误铁证，且多邻国 Agent 平台从工程师反馈自动生成评测尚属未建成的未来工作（2026-08-04-production-ready-ai-agent-platform.md#L136-L137）。同时依据法则 1 剔除错绑至原则四的原引文 #L226-L230、补齐原则三 #L212-L220；依据法则 3 与法则 4，将主卡定为捕获批准后修改 diff 的数据采集守则（guard），并将未经重训消融检验的下游模型增益假说分拆至辅助账本标为 agnostic（untested）。
