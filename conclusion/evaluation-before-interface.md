---
type: conclusion
claim: "依赖交互回流评测或训练数据的 AI 系统应在定稿界面前先定义成功指标与证据触点"
status: guard
confidence: high-inference
scope_boundary: "源自 Angel Ortmann Lee 2026 演讲的设计守则，适用于需靠人机交互日志沉淀评测/训练硬证据的闭环 AI 产品；不适用于人工 PR 审核兜底的内部快速原型（如多邻国无验证先上线的 feature-flag Agent 及复用后才补建评测基础设施的 Agent 平台），且 raw/ 无前置与后置定义指标的受控对照实验。"
evidence_sources:
  - "[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L226-L230]]"
  - "[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L108-L116]]"
  - "[[raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L185-L189]]"
  - "[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L86-L88]]"
evidence_hashes:
  - "raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L226-L230:dfec6856d525c42ff00e20a42b3dcb84e7b45b24f597769f32238b9256d25aaa"
  - "raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L108-L116:db02f02e6b35f2f018c3f5c28dcc0b5d095b182f9a4effcaf3c66254ef700048"
  - "raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L185-L189:bc5090388729e52ec049bd6d6f1ba38551d204d827a9776cb6b380eeb5af2265"
  - "raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L86-L88:6fcf032a0cc24248ae80596eee1afac86f5531a54d5348ed8e71bfafb36de0a5"
related_entities:
  - "[[entity/evaluation-first-design]]"
  - "[[entity/interaction-feedback-data]]"
  - "[[entity/discernment-oriented-interaction]]"
falsification_condition: "若在依赖人机交互数据迭代的生产系统中，先冻结通用界面再事后补采评估指标的方案在证据完备度、日志清洗成本与迭代增益上持续不劣于前置设计方案，则本守则失效。"
strongest_dissent: "多邻国自身工程实践多次采用先快速上线工作流或界面、观察真实故障后再补建评测基础设施（如 Agent 平台与 Lily 通话中途评估）并取得高迭代效率。"
debate_ref: "debates/evaluation-before-interface.md"
updated: 2026-12-30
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

### 三席辩论裁决摘要 (Pro-Forum Tribunal Verdict)
- **裁决状态**: `guard` (`epistemic_zone: truth_core`, `confidence: high-inference`)
- **适用边界 (scope_boundary`)**: 源自 Angel Ortmann Lee 2026 演讲的设计守则，适用于需靠人机交互日志沉淀评测/训练硬证据的闭环 AI 产品；不适用于人工 PR 审核兜底的内部快速原型（如多邻国无验证先上线的 feature-flag Agent 及复用后才补建评测基础设施的 Agent 平台），且 raw/ 无前置与后置定义指标的受控对照实验。
- **辩论回执**: [[debates/evaluation-before-interface.md]]
- **裁决理由**: 采纳检方 IND-01（fatal）与 IND-02（scope_leak）：原卡将演讲与二次会议笔记中的规范性建议（should begin）夸大为无条件普适铁律（“必须在界面完成前定义”），缺乏前置 vs 后置评测对照实验，且多邻国自身生产级 Agent 平台（2026-08-04-production-ready-ai-agent-platform.md#L86-L88）与 feature-flag 清理 Agent（2025-12-04-building-ai-agent-feature-flags.md#L36-L38）均在工作流投产复用后才补建评测体系，DET 监考研究亦是在既有 UI 不变前提下仅改指南文案（official-notes.md#L71）。依据法则 2，禁止裁定 verified，与辩方一致裁定为限定在交互回流评测/训练闭环系统内的工程守则（guard）。
