---
type: conclusion
claim: "常规校准准确率超 90% 的人工审核环无需独立佐证规则即可可靠拦截虚假 AI 作弊警报"
status: refuted
confidence: fact
scope_boundary: "高风险在线考试（DET）远程监考场景中，未强制要求独立视频违规佐证时的人机协同复核流程。"
lineage_parent: "conclusion/human-review-is-not-discernment"
superseded_by: "[[conclusion/human-review-is-not-discernment]]"
evidence_sources:
  - "[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L78-L80]]"
  - "[[raw/papers/2025-when-machines-mislead.md#L18-L20]]"
evidence_hashes:
  - "raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L78-L80:f6ece836eb5ec868f6447936c1050bd2ac9e60f98dc969d4002500d000ca8b21"
  - "raw/papers/2025-when-machines-mislead.md#L18-L20:8d2722566e93f5866c4d95488cde1bd71dcc166c61595c537b84f6d3ab545777"
related_entities:
  - "[[entity/human-in-the-loop]]"
  - "[[entity/automation-bias]]"
  - "[[entity/rubber-stamp-review]]"
  - "[[entity/duolingo-english-test-proctoring]]"
falsification_condition: "已被 DET Study 1 盲态植入伪造 copy-typing 警报的受控实验（50% 伪造警报被采信）直接证伪。"
strongest_dissent: "常规校准集聚焦于明显作弊样本，未能覆盖罕见 AI 假阳性警报与模糊规则交互下的边界情形。"
counterexample: "在 Belzak 等（2025）Study 1 中，日常校准准确率持续高于 90% 的 DET 专业监考员在 N=170 个无作弊真实认证场次上模型隐含接受了 50% 的伪造 copy-typing 警报（#L78, #L18-L20）。"
debate_ref: "debates/human-review-is-not-discernment--refuted.md"
updated: 2026-12-30
---

# [AUXILIARY · DO NOT ASSERT AS FACT] 常规校准准确率超 90% 的人工审核环无需独立佐证规则即可可靠拦截虚假 AI 作弊警报

> **Epistemic Zone**: `auxiliary` (`status: refuted`, `do_not_assert: true`)
> **Lineage Parent**: [[conclusion/human-review-is-not-discernment]]
> **Debate Receipt**: [[debates/human-review-is-not-discernment--refuted.md]]

### 适用边界 (Scope Boundary)
高风险在线考试（DET）远程监考场景中，未强制要求独立视频违规佐证时的人机协同复核流程。

### 可复现反例 (Reproducible Counterexample)
在 Belzak 等（2025）Study 1 中，日常校准准确率持续高于 90% 的 DET 专业监考员在 N=170 个无作弊真实认证场次上模型隐含接受了 50% 的伪造 copy-typing 警报（#L78, #L18-L20）。

### 裁决溯源 (Tribunal Split Rationale)
采纳检方 IND-01（fatal）及 IND-02、IND-03（scope_leak）：原卡将单一样本（N=170）、单一非视觉击键警报的盲测结果无条件外推为一切审批环的普适定律，超出论文 #L23 的显式范围限制，依律 2 禁止 verified。同时，Study 1 实测数据确凿（confidence: fact），故收敛为受控边界下的 conditional 经验结论，并在边界中完整披露旧指南包含“异常打字模式”条目（#L16）、考生国籍显著差异（中国籍 vs 西方 β=-2.230, p<.001，#L22）及 Study 2 残余 29% 误接受率（#L20）。依律 1 将含空行与标题行的 #L10-L12 修正为精确摘要行 #L10-L10 与实证要点 #L15-L23；并依律 4 将被该实验直接证伪的“高校准人工复核无需独立佐证规则即可可靠拦截假警报”朴素假设归档至辅助账本（refuted）。
