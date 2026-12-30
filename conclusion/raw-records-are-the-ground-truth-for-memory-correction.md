---
type: conclusion
claim: "受信任会话的 Agent 记忆系统应保留原始记录，由后台整理对照原话出新草案而非原地改写旧笔记"
status: guard
confidence: high-inference
scope_boundary: "源自第三方视频对 Claude Code / Managed Agents 记忆架构的拆解，仅适用于无外部不可信内容注入的会话笔记与 wiki 纠错（Agent 后台整理须输出新草案不直接覆盖旧文件，#L198-L201）；当事实取决于可变代码库状态时应以实时代码为准（#L191-L192），而读取外部网页或陌生邮件的 Agent 须将记忆设为只读并做来源过滤以防提示词注入污染（#L241-L253）。"
supersedes:
  - "[[conclusion/raw-records-are-the-ground-truth-for-memory-correction--refuted]]"
evidence_sources:
  - "[[raw/videos/2026-12-11-personal-agent-memory.md#L63-L69]]"
  - "[[raw/videos/2026-12-11-personal-agent-memory.md#L171-L181]]"
  - "[[raw/videos/2026-12-11-personal-agent-memory.md#L191-L201]]"
  - "[[raw/videos/2026-12-11-personal-agent-memory.md#L224-L233]]"
  - "[[raw/videos/2026-12-11-personal-agent-memory.md#L241-L253]]"
  - "[[raw/videos/2026-12-11-personal-agent-memory.md#L63-L68]]"
evidence_hashes:
  - "raw/videos/2026-12-11-personal-agent-memory.md#L63-L69:1fbd4c921320274b2629f7f4a8b6a3917e14af098f9acf70a54064ae839fe653"
  - "raw/videos/2026-12-11-personal-agent-memory.md#L171-L181:c2af1fe22df9fc9babf7296df09eb3cd7246b1ce2220e04fa1492d4b70a2810f"
  - "raw/videos/2026-12-11-personal-agent-memory.md#L191-L201:3f76f230c4ada199d270efd5c510015b30f288dd3a4bf1366a269ecae3933416"
  - "raw/videos/2026-12-11-personal-agent-memory.md#L224-L233:ecf6d0c8c9a481b57d2b15b4e947fcae4a8c5260b65c0ffc8c4c3be24ceec1d7"
  - "raw/videos/2026-12-11-personal-agent-memory.md#L241-L253:4d48b5f59ec30ab5da6794e12623581b227b8de786302652eb70e446771a1602"
  - "raw/videos/2026-12-11-personal-agent-memory.md#L63-L68:3f9bec929c07c1e3ce3d52ad561310e397450277de39bca1de9eb8fbfcc23113"
related_entities:
  - "[[entity/personal-agent-memory-architecture]]"
  - "[[entity/duolingo-video-call-lily]]"
falsification_condition: "若在长周期多轮受信任任务中，清除了原始会话记录、仅在派生笔记上原地迭代的记忆架构在幻觉累积率与地标/事实纠错成功率上不劣于保留原始记录对照生成新草案的架构，则本工程守则失效。"
strongest_dissent: "长期全量保留原始会话并反复用模型回溯整理会显著增加存储成本、隐私暴露面与按 token 计费的后台整理开销（#L167-L169）。"
debate_ref: "debates/raw-records-are-the-ground-truth-for-memory-correction.md"
updated: 2026-12-30
---


# 记忆纠错要靠原始记录

### 核心主张声明 (Claim Statement)
个人 agent 的记忆笔记是模型理解后的产物，会记错；纠错要靠保留下来的原始记录来对照，而不是让模型在笔记之间互相整理。

### 论证链条 (Chain of Reasoning)
1. **经验现象 (Observation)**：视频称笔记和 wiki 都是 agent 理解过的东西，只有原始记录记得实际发生的事，笔记记错了要靠它来对（[[raw/videos/2026-12-11-personal-agent-memory.md#L63-L68]]）。
2. **机制演绎 (Deduction)**：宝可梦例子中，笔记记错地标让 agent 三次掉回原路；另一局先拿笔记对原始记录改正，再出发直接走到下一座城（[[raw/videos/2026-12-11-personal-agent-memory.md#L179-L194]]）。
3. **备选解释排除 (Alternative Rejection)**：验证也从“读时提醒”挪到了“写时对照原始记录”（[[raw/videos/2026-12-11-personal-agent-memory.md#L224-L233]]），说明原始记录是纠错的依据。

### 证伪条件与失效边界 (Falsification Boundary)
若没有保留原始记录、或原始记录被保留期清掉，就无法对照纠错；此时只能依赖笔记自身。

### 铁人反方论据 (Steel-man Counter-Argument)
这是第三方视频对 Claude Code / Anthropic 记忆设计的转述，未直接核对原文；结论可能被过度概括。

### 采纳代价与代偿 (Cost & Trade-offs)
保留原始记录有存储与隐私成本；视频建议把会话保留期调长、每条笔记标出处以便顺着删除（[[raw/videos/2026-12-11-personal-agent-memory.md#L68-L74]]、[[raw/videos/2026-12-11-personal-agent-memory.md#L265-L276]]）。

### 三席辩论裁决摘要 (Pro-Forum Tribunal Verdict)
- **裁决状态**: `guard` (`epistemic_zone: truth_core`, `confidence: high-inference`)
- **适用边界 (scope_boundary`)**: 源自第三方视频对 Claude Code / Managed Agents 记忆架构的拆解，仅适用于无外部不可信内容注入的会话笔记与 wiki 纠错（Agent 后台整理须输出新草案不直接覆盖旧文件，#L198-L201）；当事实取决于可变代码库状态时应以实时代码为准（#L191-L192），而读取外部网页或陌生邮件的 Agent 须将记忆设为只读并做来源过滤以防提示词注入污染（#L241-L253）。
- **辩论回执**: [[debates/raw-records-are-the-ground-truth-for-memory-correction.md]]
- **辅助分拆卡片**: [[conclusion/raw-records-are-the-ground-truth-for-memory-correction--refuted]] (`refuted`)
- **裁决理由**: 采纳检方 IND-01（fatal）与 IND-02（scope_leak）：原卡命题“而不是让模型自己整理笔记”与原文 #L178（“另一局先跑一遍整理”）、#L198（“整理交给agent”）直接矛盾，原引 #L179-L194 漏掉了 #L171-L178 的宝可梦山洞三次掉回原路与启动整理段落，且原证伪条件属循环同义反复。更关键的是，同篇 #L241-L253 明确给出了原始记录不可盲信的安全边界：Agent 读取外部网页或邮件时隐藏的提示注入会进入原始记录、写入笔记并在整理时被提至顶层常驻上下文，必须配以只读记忆与出处拦截。依据法则 1、2、4，剔除残缺引文 #L179-L194 并补齐 #L171-L181、#L191-L201、#L241-L253，主卡裁定为受信任会话下的记忆核验与非原地覆盖守则（guard），同时将“无条件视一切原始会话为安全真值且排斥模型整理”的谬误分拆至辅助账本标为 refuted。
