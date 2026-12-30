---
type: conclusion
claim: "所有会话的原始记录均可无条件作为记忆真值自动合并，且记忆纠错必须排除模型自主整理"
status: refuted
confidence: high-inference
scope_boundary: "涵盖接入外部网页/邮件等不可信输入的 Agent 会话记忆系统，以及由后台模型执行的离线记忆整理（Dreams/consolidation）机制。"
lineage_parent: "conclusion/raw-records-are-the-ground-truth-for-memory-correction"
superseded_by: "[[conclusion/raw-records-are-the-ground-truth-for-memory-correction]]"
evidence_sources:
  - "[[raw/videos/2026-12-11-personal-agent-memory.md#L178-L181]]"
  - "[[raw/videos/2026-12-11-personal-agent-memory.md#L191-L201]]"
  - "[[raw/videos/2026-12-11-personal-agent-memory.md#L242-L253]]"
evidence_hashes:
  - "raw/videos/2026-12-11-personal-agent-memory.md#L178-L181:744c8ac4685ee7d35373e5890c74187e1dfeaf0f417e0e97cb94e025e1ae0758"
  - "raw/videos/2026-12-11-personal-agent-memory.md#L191-L201:3f76f230c4ada199d270efd5c510015b30f288dd3a4bf1366a269ecae3933416"
  - "raw/videos/2026-12-11-personal-agent-memory.md#L242-L253:ce22da818f92d158c3af7f22c93ff5a2048dad387892f290d6583aeba8202ce4"
related_entities:
  - "[[entity/personal-agent-memory-architecture]]"
  - "[[entity/duolingo-video-call-lily]]"
falsification_condition: "已被同源文档中的网页/邮件提示词注入记忆投毒机制（#L242-L247）、代码库状态优先准则（#L191-L192）及 Agent 驱动后台整理流程（#L178, #L198）直接推翻。"
strongest_dissent: "在纯本地封闭对话且无外部网页/邮件读取及外部可变状态的极简场景中，原始对话记录近似于完整交互事实。"
counterexample: "raw/videos/2026-12-11-personal-agent-memory.md#L242-L247 指出外部网页/邮件中的隐藏恶意指令会污染会话与笔记并在整理时被提升至顶层上下文（需只读记忆与陌生来源拦截 #L248-L253），且 #L178 与 #L198 明确记忆纠错整理正是由 Agent 对照原始记录生成新版本。"
debate_ref: "debates/raw-records-are-the-ground-truth-for-memory-correction--refuted.md"
updated: 2026-12-30
---

# [AUXILIARY · DO NOT ASSERT AS FACT] 所有会话的原始记录均可无条件作为记忆真值自动合并，且记忆纠错必须排除模型自主整理

> **Epistemic Zone**: `auxiliary` (`status: refuted`, `do_not_assert: true`)
> **Lineage Parent**: [[conclusion/raw-records-are-the-ground-truth-for-memory-correction]]
> **Debate Receipt**: [[debates/raw-records-are-the-ground-truth-for-memory-correction--refuted.md]]

### 适用边界 (Scope Boundary)
涵盖接入外部网页/邮件等不可信输入的 Agent 会话记忆系统，以及由后台模型执行的离线记忆整理（Dreams/consolidation）机制。

### 可复现反例 (Reproducible Counterexample)
raw/videos/2026-12-11-personal-agent-memory.md#L242-L247 指出外部网页/邮件中的隐藏恶意指令会污染会话与笔记并在整理时被提升至顶层上下文（需只读记忆与陌生来源拦截 #L248-L253），且 #L178 与 #L198 明确记忆纠错整理正是由 Agent 对照原始记录生成新版本。

### 裁决溯源 (Tribunal Split Rationale)
采纳检方 IND-01（fatal）与 IND-02（scope_leak）：原卡命题“而不是让模型自己整理笔记”与原文 #L178（“另一局先跑一遍整理”）、#L198（“整理交给agent”）直接矛盾，原引 #L179-L194 漏掉了 #L171-L178 的宝可梦山洞三次掉回原路与启动整理段落，且原证伪条件属循环同义反复。更关键的是，同篇 #L241-L253 明确给出了原始记录不可盲信的安全边界：Agent 读取外部网页或邮件时隐藏的提示注入会进入原始记录、写入笔记并在整理时被提至顶层常驻上下文，必须配以只读记忆与出处拦截。依据法则 1、2、4，剔除残缺引文 #L179-L194 并补齐 #L171-L181、#L191-L201、#L241-L253，主卡裁定为受信任会话下的记忆核验与非原地覆盖守则（guard），同时将“无条件视一切原始会话为安全真值且排斥模型整理”的谬误分拆至辅助账本标为 refuted。
