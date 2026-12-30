---
type: debate_receipt
target_card: "conclusion/raw-records-are-the-ground-truth-for-memory-correction--refuted"
verdict_status: refuted
epistemic_zone: auxiliary
counsel_run_id: "d29f6477-a488-4064-a138-9a81122bb7ae"
counsel_model: "gemini-4-hydrogen-tiered-high (flash)"
counsel_trace: "debates/traces/session-traces.zip#counsel--d29f6477-a488-4064-a138-9a81122bb7ae.transcript.jsonl"
prosecutor_run_id: "287061bc-69fd-4562-84aa-bbe9bdcdca1c"
prosecutor_model: "gemini-4-carbon-high (pro)"
prosecutor_trace: "debates/traces/session-traces.zip#prosecutor--287061bc-69fd-4562-84aa-bbe9bdcdca1c.transcript.jsonl"
judge_run_id: "27d2955b-352e-4f1d-8825-cd4b14b77aa0"
judge_model: "gemini-4-carbon-high (pro)"
judge_trace: "debates/traces/session-traces.zip#judge--27d2955b-352e-4f1d-8825-cd4b14b77aa0.transcript.jsonl"
lineage_parent: "conclusion/raw-records-are-the-ground-truth-for-memory-correction"
updated: 2026-12-30
---

# Pro-Forum Debate Receipt — `conclusion/raw-records-are-the-ground-truth-for-memory-correction--refuted`

- **Verdict Status**: `refuted` (`epistemic_zone: auxiliary`, `assertable: false`)
- **Seat 1 (Counsel)**: `d29f6477-a488-4064-a138-9a81122bb7ae` (`gemini-4-hydrogen-tiered-high (flash)`) — Trace: `debates/traces/session-traces.zip#counsel--d29f6477-a488-4064-a138-9a81122bb7ae.transcript.jsonl`
- **Seat 2 (Prosecutor)**: `287061bc-69fd-4562-84aa-bbe9bdcdca1c` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#prosecutor--287061bc-69fd-4562-84aa-bbe9bdcdca1c.transcript.jsonl`
- **Seat 3 (Epistemic Judge)**: `27d2955b-352e-4f1d-8825-cd4b14b77aa0` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#judge--27d2955b-352e-4f1d-8825-cd4b14b77aa0.transcript.jsonl`
- **Split Lineage Note**: Split auxiliary (refuted) extracted during Pro-Forum adjudication of conclusion/raw-records-are-the-ground-truth-for-memory-correction.

## 1. Seat 1 — Counsel Brief & Entailment Map

- **Proposed Claim**: Agent 记忆系统应保留原始会话记录并在写入与整理时对照核验，避免笔记误记自我循环
- **Epistemic Kind**: `guard` (recommended: `guard`)
- **Proposed Scope Boundary**: 源自第三方 B 站视频对 Claude Code / Managed Agents 记忆设计的转述（含 ASR 转写），适用于存在派生笔记与 wiki 的个人 agent 记忆系统；原文亦提及代码库可作部分场景核验依据。
- **Falsification Condition**: 若长期运行的个人 agent 记忆系统在不保留原始会话记录、仅靠模型自整理派生笔记时，事实幻觉与误记率不高于对照原始记录的系统，则本工程守则失效。

### Entailment Map
1. **Clause**: 笔记与 wiki 是理解产物可能偏斜，只有原始记录记载实际发生的事，笔记记错靠它核对
   - **Span**: `raw/videos/2026-12-11-personal-agent-memory.md#L63-L67`
   - **Verbatim Quote**: "[01:21-01:23] 笔记wiki每次必带 [01:23-01:24] 都是agent理解过的东西 [01:24-01:25] 理解就可能偏 [01:25-01:28] 只有原始记录记得是实际发生的事 [01:28-01:30] 笔记记错了就靠它来对"
2. **Clause**: 宝可梦案例：先拿笔记对照原始记录修正错误地标，才走出山洞到达下一座城
   - **Span**: `raw/videos/2026-12-11-personal-agent-memory.md#L179-L181`
   - **Verbatim Quote**: "[04:09-04:11] 他拿笔记去对当时的原始记录 [04:11-04:12] 发现记错了改过来 [04:12-04:14] 再出发直接走到了下一座城"
3. **Clause**: 验证机制设计：写入笔记时附上依据并用原始记录核对一遍
   - **Span**: `raw/videos/2026-12-11-personal-agent-memory.md#L232-L233`
   - **Verbatim Quote**: "[05:34-05:36] 笔记里带上依据 [05:36-05:38] 写下来再拿原始记录对一遍"

## 2. Seat 2 — Prosecutor 5-Vector Audit & Indictments

### 5-Vector Audit
- **`V1_CITATION_ENTAILMENT`**: DEFECT ON ORIGINAL CARD: Original card claims '而不是让模型自己整理笔记' and cites #L179-L194 for '笔记记错地标让 agent 三次掉回原路'. On disk, the three-time cave fallback is on #L171-L177 (outside #L179-L194!), and #L178 ('另一局先跑一遍整理') plus #L198 ('整理交给agent') explicitly state that consolidation IS performed by the model/agent comparing notes against raw transcripts—not opposed to model consolidation. Counsel fixed both in its guard rewrite.
- **`V2_OMITTED_COUNTEREVIDENCE`**: DEFECT FOUND: Both original card and Counsel omit the memory-poisoning / prompt-injection counterexample in the very same transcript (#L241-L253): when an agent reads webpages or emails containing hidden malicious instructions, those instructions enter the raw session record, get written into notes, and get promoted to the top context layer during consolidation ('整理时再被提到最上面') unless untrusted-reader agents use read-only memory and provenance filtering. Additionally, for coding facts, live codebase—not stale raw chat transcripts—was the ground truth (#L191-L192), and Duolingo's own Video Call memory (2025-04-22-video-call-lily-ai.md#L74-L78) uses one-pass List of Facts extraction without raw-record re-verification.
- **`V3_SCOPE_SUBJECT_INFLATION`**: BOUNDED AS GUARD BY COUNSEL: Source is a single third-party Chinese Bilibili ASR video summarizing external Claude Code / Managed Agents memory designs with no primary paper or Duolingo experiment; cannot enter verified or empirical conditional, only bounded engineering guard.
- **`V4_FORECAST_AS_FACT`**: CLEAN: Architectural memory-hygiene rule, no dated future projection.
- **`V5_CIRCULAR_FALSIFIER`**: FATAL ON ORIGINAL CARD (FIXED BY COUNSEL): Original card's falsification_condition ('若没有保留原始记录、或原始记录被保留期清掉，就无法对照纠错；此时只能依赖笔记自身') is a pure tautology restating a precondition rather than an empirical falsifier.

### Indictments
- **`IND-01` [`fatal` · `V1_CITATION_ENTAILMENT`]**: Original claim '记忆纠错要靠原始记录，而不是让模型自己整理笔记' and citation #L179-L194 for '三次掉回原路'
  - **Span**: `raw/videos/2026-12-11-personal-agent-memory.md#L175-L181`
  - **Verbatim Quote**: "[04:02-04:04] 带着这条笔记跑的那局呢 [04:04-04:06] 他三次从台阶掉回原路 [04:06-04:07] 最后掉头往回走 [04:07-04:09] 另一局先跑一遍整理 [04:09-04:11] 他拿笔记去对当时的原始记录"
  - **Defect Proof**: Original citation #L179-L194 misses lines 175-178 where the three-time fallback and consolidation step occur, and the transcript explicitly states the fix ran agent-driven consolidation ('另一局先跑一遍整理', and #L198 '整理交给agent') against raw records—contradicting the original claim's '而不是让模型自己整理笔记', alongside a tautological falsifier.
  - **Counterexample / Missing Test**: Blocks original claim and verified status; requires Counsel's guard framing ('对照原始记录核验') with span extended to #L171-L181 and non-tautological falsifier.
- **`IND-02` [`scope_leak` · `V2_OMITTED_COUNTEREVIDENCE`]**: Counsel proposed_claim (guard): Agent 记忆系统应保留原始会话记录并在写入与整理时对照核验，避免笔记误记自我循环
  - **Span**: `raw/videos/2026-12-11-personal-agent-memory.md#L242-L246`
  - **Verbatim Quote**: "[05:53-05:54] agent读网页邮件时 [05:54-05:56] 里面可能藏着一句指令 [05:56-05:57] 他要是被骗了 [05:57-05:59] 这句话会被记成一条笔记 [05:59-06:01] 整理时再被提到最上面"
  - **Defect Proof**: Raw session records are NOT trustworthy ground truth when sessions ingest untrusted external webpages/emails containing prompt injections (#L241-L253), nor when mutable codebase state supersedes old conversation transcripts (#L191-L192). Both original card and Counsel omit the untrusted-input poisoning exception and read-only/provenance guard.
  - **Counterexample / Missing Test**: Explicitly exclude untrusted external-content ingestion sessions (which require read-only memory or provenance blocking per #L248-L253) and mutable repo state (where live code is ground truth per #L191-L192) in scope_boundary.

## 3. Seat 1b — Bounded Counsel Rebuttal

- *(No rebuttal round executed)*

## 4. Seat 3 — Epistemic Judge Ruling

- **Final Adjudicated Claim**: 受信任会话的 Agent 记忆系统应保留原始记录，由后台整理对照原话出新草案而非原地改写旧笔记
- **Verdict**: `guard` (confidence: `high-inference`)
- **Scope Boundary**: 源自第三方视频对 Claude Code / Managed Agents 记忆架构的拆解，仅适用于无外部不可信内容注入的会话笔记与 wiki 纠错（Agent 后台整理须输出新草案不直接覆盖旧文件，#L198-L201）；当事实取决于可变代码库状态时应以实时代码为准（#L191-L192），而读取外部网页或陌生邮件的 Agent 须将记忆设为只读并做来源过滤以防提示词注入污染（#L241-L253）。
- **Surviving Fatal Indictments**: IND-01
- **Verified Evidence Spans**: raw/videos/2026-12-11-personal-agent-memory.md#L63-L69, raw/videos/2026-12-11-personal-agent-memory.md#L171-L181, raw/videos/2026-12-11-personal-agent-memory.md#L191-L201, raw/videos/2026-12-11-personal-agent-memory.md#L224-L233, raw/videos/2026-12-11-personal-agent-memory.md#L241-L253
- **Stricken False-Entailment Spans**: raw/videos/2026-12-11-personal-agent-memory.md#L179-L194

### Judicial Rationale

采纳检方 IND-01（fatal）与 IND-02（scope_leak）：原卡命题“而不是让模型自己整理笔记”与原文 #L178（“另一局先跑一遍整理”）、#L198（“整理交给agent”）直接矛盾，原引 #L179-L194 漏掉了 #L171-L178 的宝可梦山洞三次掉回原路与启动整理段落，且原证伪条件属循环同义反复。更关键的是，同篇 #L241-L253 明确给出了原始记录不可盲信的安全边界：Agent 读取外部网页或邮件时隐藏的提示注入会进入原始记录、写入笔记并在整理时被提至顶层常驻上下文，必须配以只读记忆与出处拦截。依据法则 1、2、4，剔除残缺引文 #L179-L194 并补齐 #L171-L181、#L191-L201、#L241-L253，主卡裁定为受信任会话下的记忆核验与非原地覆盖守则（guard），同时将“无条件视一切原始会话为安全真值且排斥模型整理”的谬误分拆至辅助账本标为 refuted。
