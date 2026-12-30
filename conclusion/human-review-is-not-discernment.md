---
type: conclusion
claim: "DET 盲测实验中，校准超 90% 的监考员在含异常打字旧指南下模型隐含接受了 50% 伪造警报"
status: conditional
confidence: fact
scope_boundary: "严格限定于 DET 2025 Study 1（N=170 个历史无作弊已认证场次、盲态植入单一伪造 copy-typing 信号）：（1）50% 为模型隐含估计值而非生产环境误判率，且存在强烈考生国籍异质性（中国籍考生假警报拒绝率显著低于西方考生，β=-2.230, p<.001，#L22）；（2）旧版指南将“异常打字模式”列为判据（#L16），监考员仅看视频难以证伪 AI 击键警报，混杂了规则遵从与自动化偏见，且改指南后 Study 2 仍有 29% 假警报被接受（#L20）；（3）论文声明样本量与信号类型受限（#L23）。"
supersedes:
  - "[[conclusion/human-review-is-not-discernment--refuted]]"
evidence_sources:
  - "[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L78-L82]]"
  - "[[raw/papers/2025-when-machines-mislead.md#L10-L10]]"
  - "[[raw/papers/2025-when-machines-mislead.md#L15-L23]]"
  - "[[raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L54-L56]]"
evidence_hashes:
  - "raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L78-L82:ddada848382d3d764b5ae460abeaaf195102df68d4853cc7cca32921aeca4fbe"
  - "raw/papers/2025-when-machines-mislead.md#L10-L10:61cc82af6fefadc3748e78c8f5f6711e2879a11327004e34b27ac1cee06bae56"
  - "raw/papers/2025-when-machines-mislead.md#L15-L23:795e591e63245a7ba03da6a9b4afd1a946555e5b87a1ab1c5e7dd3b5b6f5f044"
  - "raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L54-L56:39c1a6e2f0a0d0366d490584f95377188d7e6a2a8c0f47853cf878be0f568d43"
related_entities:
  - "[[entity/human-in-the-loop]]"
  - "[[entity/automation-bias]]"
  - "[[entity/rubber-stamp-review]]"
  - "[[entity/duolingo-english-test-proctoring]]"
falsification_condition: "若在同等盲态植入伪造 copy-typing 警报且保留无独立视频佐证要求旧指南的复现实验中，高校准监考员在各考生群体上均能稳定拒绝绝大多数（如 ≥90%）伪造警报，则本实验结论失效。"
strongest_dissent: "旧指南本身允许凭“异常打字模式”判定，而监考员在视频中无法直接否定底层击键模型看到的时序特征，故 50% 接受率并非纯粹“不思考盖章”，而是部分源于规则设计本身要求采信非视觉特征。"
debate_ref: "debates/human-review-is-not-discernment.md"
updated: 2026-12-30
---


# 人类审批不等于独立判断

### 核心主张声明 (Claim Statement)
把人类放进审批回路，并不自动产生独立判断。没有明确证据标准时，即使经过训练、校准分数很高的专家，也可能在 AI 警报面前退化为橡皮图章。

### 论证链条 (Chain of Reasoning)
1. **经验现象 (Observation)**：DET 实验中，校准指标持续高于 90% 的审核员接受了 50% 的伪造 copy-typing 警报（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L78-L82]]）；论文同样报告伪造警报拒绝率在 50–71% 之间（[[raw/papers/2025-when-machines-mislead.md#L10-L12]]）。
2. **机制演绎 (Deduction)**：当 AI 信号以权威警报形式进入工作流，而指南不要求独立证据时，[[entity/automation-bias]] 与 [[entity/rubber-stamp-review]] 会让“审核”变成确认。
3. **备选解释排除 (Alternative Rejection)**：这不是审核员能力不足（其校准指标 >90%），也不是模型误报率高的直接结果（实验警报由研究者植入，原本模型预测为阴性）。

### 证伪条件与失效边界 (Falsification Boundary)
若前瞻性随机实验证明，校准良好的审核员在没有证据要求时仍能拒绝绝大多数伪造警报，或该现象只在实验设置下成立、无法在生产中复现，本结论失效。

### 铁人反方论据 (Steel-man Counter-Argument)
实验里的警报是研究者伪造并植入正常流程的，审核员没有被告知；真实工作流中的上下文、复核习惯与责任机制可能不同。仅凭一个信号类型（copy-typing）的实验，不足以断言所有人类监督都会退化为盖章。

### 采纳代价与代偿 (Cost & Trade-offs)
承认“有人类审批≠有判断”，意味着不能把“human-in-the-loop”当作合规或安全卖点；必须投入交互改造、证据标准与持续监测。

### 三席辩论裁决摘要 (Pro-Forum Tribunal Verdict)
- **裁决状态**: `conditional` (`epistemic_zone: truth_core`, `confidence: fact`)
- **适用边界 (scope_boundary`)**: 严格限定于 DET 2025 Study 1（N=170 个历史无作弊已认证场次、盲态植入单一伪造 copy-typing 信号）：（1）50% 为模型隐含估计值而非生产环境误判率，且存在强烈考生国籍异质性（中国籍考生假警报拒绝率显著低于西方考生，β=-2.230, p<.001，#L22）；（2）旧版指南将“异常打字模式”列为判据（#L16），监考员仅看视频难以证伪 AI 击键警报，混杂了规则遵从与自动化偏见，且改指南后 Study 2 仍有 29% 假警报被接受（#L20）；（3）论文声明样本量与信号类型受限（#L23）。
- **辩论回执**: [[debates/human-review-is-not-discernment.md]]
- **辅助分拆卡片**: [[conclusion/human-review-is-not-discernment--refuted]] (`refuted`)
- **裁决理由**: 采纳检方 IND-01（fatal）及 IND-02、IND-03（scope_leak）：原卡将单一样本（N=170）、单一非视觉击键警报的盲测结果无条件外推为一切审批环的普适定律，超出论文 #L23 的显式范围限制，依律 2 禁止 verified。同时，Study 1 实测数据确凿（confidence: fact），故收敛为受控边界下的 conditional 经验结论，并在边界中完整披露旧指南包含“异常打字模式”条目（#L16）、考生国籍显著差异（中国籍 vs 西方 β=-2.230, p<.001，#L22）及 Study 2 残余 29% 误接受率（#L20）。依律 1 将含空行与标题行的 #L10-L12 修正为精确摘要行 #L10-L10 与实证要点 #L15-L23；并依律 4 将被该实验直接证伪的“高校准人工复核无需独立佐证规则即可可靠拦截假警报”朴素假设归档至辅助账本（refuted）。
