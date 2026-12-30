---
type: conclusion
claim: "交互设计应按决策风险配置低频结构化复核闸门，避免高频弹窗疲劳并在低监督闲聊保持顺畅"
status: guard
confidence: high-inference
scope_boundary: "源自 Angel Ortmann Lee 2026 演讲的交互设计守则；raw/ 未包含跨风险等级 UI 摩擦强度的受控 A/B 实验（DET 实验未改动 UI 仅改文字指南），高风险复核严禁采用逐文件/逐函数高频确认弹窗（同样诱发橡皮图章，#L166-L168），且须计入复核门槛收紧导致的真阳性漏判代价（DET 真警报拒绝率 9%→13%，p=.003）。"
evidence_sources:
  - "[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L200-L210]]"
  - "[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L240-L242]]"
  - "[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L166-L168]]"
  - "[[raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L163-L170]]"
  - "[[raw/papers/2025-when-machines-mislead.md#L21-L21]]"
evidence_hashes:
  - "raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L200-L210:08aa019a032e8b6c211996ec05232e2b46644b1932515a9dc31d74af4967e5a5"
  - "raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L240-L242:a7038817f3a72dfbf50e3dcf1a17a45bbc55e4fdb25a7edec0665ebf3448a906"
  - "raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L166-L168:d5a6edc0aa38661f7b3291ea0ad19638eb022540c0d7b1225ef9b74ad6a56c18"
  - "raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L163-L170:5de67114be36647d0636d9241d8c28b7927822c87a8c855f3aeb24fa625bb364"
  - "raw/papers/2025-when-machines-mislead.md#L21-L21:ba2b543f4d1a2b8d28139e0e100079f8c63e9d02c37536e77973543e02e6b4ed"
related_entities:
  - "[[entity/friction-and-review-gates]]"
  - "[[entity/discernment-oriented-interaction]]"
  - "[[entity/rubber-stamp-review]]"
falsification_condition: "若在高风险生产审核任务中，引入低频结构化调查闸门诱发审核疲劳或导致真警报漏判损失超过假阳性下降收益（净决策效用为负），则该闸门配置守则失效。"
strongest_dissent: "风险等级与最优摩擦强度缺乏通用先验量化公式；不当增加复核门槛会显著推高真作弊漏判率并拖慢吞吐。"
debate_ref: "debates/friction-matched-to-stakes.md"
updated: 2026-12-30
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

### 三席辩论裁决摘要 (Pro-Forum Tribunal Verdict)
- **裁决状态**: `guard` (`epistemic_zone: truth_core`, `confidence: high-inference`)
- **适用边界 (scope_boundary`)**: 源自 Angel Ortmann Lee 2026 演讲的交互设计守则；raw/ 未包含跨风险等级 UI 摩擦强度的受控 A/B 实验（DET 实验未改动 UI 仅改文字指南），高风险复核严禁采用逐文件/逐函数高频确认弹窗（同样诱发橡皮图章，#L166-L168），且须计入复核门槛收紧导致的真阳性漏判代价（DET 真警报拒绝率 9%→13%，p=.003）。
- **辩论回执**: [[debates/friction-matched-to-stakes.md]]
- **裁决理由**: 采纳检方 IND-01（fatal）与 IND-02（scope_leak）：语料库中并未执行任何改动 UI 摩擦闸门的多风险层级对照实验（DET 唯一实证研究未改 UI 仅改文字指南，official-notes.md#L71），故依据法则 2 禁止 verified 并裁定为工程设计守则（guard）。同时吸纳 IND-02 补齐两项关键边界与非稻草人证伪条件：一是编码 Agent 逐文件/逐函数高频确认弹窗会因习惯化退化为橡皮图章（#L166-L168），摩擦须为低频结构化调查节点；二是 DET 收紧复核标准使真警报拒绝率从 9% 升至 13%（p=.003，2025-when-machines-mislead.md#L21）。另依法则 1 将跨节越界至下一标题行的 #L163-L171 修正为 #L163-L170。
