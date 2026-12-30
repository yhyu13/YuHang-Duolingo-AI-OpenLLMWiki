---
type: debate_receipt
target_card: "conclusion/character-memory-is-extracted-facts-list"
verdict_status: conditional
epistemic_zone: truth_core
counsel_run_id: "aa69941f-d2eb-4dfc-8a3f-7c06a5a05318"
counsel_model: "gemini-4-hydrogen-tiered-high (flash)"
counsel_trace: "debates/traces/session-traces.zip#counsel--aa69941f-d2eb-4dfc-8a3f-7c06a5a05318.transcript.jsonl"
prosecutor_run_id: "efcc2cfa-1a5a-4ae3-8bd0-0980ab60e0fb"
prosecutor_model: "gemini-4-carbon-high (pro)"
prosecutor_trace: "debates/traces/session-traces.zip#prosecutor--efcc2cfa-1a5a-4ae3-8bd0-0980ab60e0fb.transcript.jsonl"
judge_run_id: "12711e6e-76ae-47da-b946-82a61031c263"
judge_model: "gemini-4-carbon-high (pro)"
judge_trace: "debates/traces/session-traces.zip#judge--12711e6e-76ae-47da-b946-82a61031c263.transcript.jsonl"
updated: 2026-12-30
---

# Pro-Forum Debate Receipt — `conclusion/character-memory-is-extracted-facts-list`

- **Verdict Status**: `conditional` (`epistemic_zone: truth_core`, `assertable: true`)
- **Seat 1 (Counsel)**: `aa69941f-d2eb-4dfc-8a3f-7c06a5a05318` (`gemini-4-hydrogen-tiered-high (flash)`) — Trace: `debates/traces/session-traces.zip#counsel--aa69941f-d2eb-4dfc-8a3f-7c06a5a05318.transcript.jsonl`
- **Seat 2 (Prosecutor)**: `efcc2cfa-1a5a-4ae3-8bd0-0980ab60e0fb` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#prosecutor--efcc2cfa-1a5a-4ae3-8bd0-0980ab60e0fb.transcript.jsonl`
- **Seat 3 (Epistemic Judge)**: `12711e6e-76ae-47da-b946-82a61031c263` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#judge--12711e6e-76ae-47da-b946-82a61031c263.transcript.jsonl`

## 1. Seat 1 — Counsel Brief & Entailment Map

- **Proposed Claim**: 截至 2025-04 官方披露，多邻国 Video Call with Lily 的跨通话记忆通过事后抽取事实清单并注入 System 指令实现
- **Epistemic Kind**: `empirical` (recommended: `conditional`)
- **Proposed Scope Boundary**: 仅限 2025-04-22 多邻国官方博客公开披露的 Video Call with Lily 实现机制（通话后由 LLM 从转录抽取重要信息加入 List of Facts，再写入下次通话的 System 指令）；不排斥其他角色或 2025-04 之后版本迭代引入向量检索等机制。
- **Falsification Condition**: 若多邻国官方工程说明证实 2025-04 时期的 Video Call with Lily 并非在通话后从转录抽取 List of Facts 注入 System 指令，而是依赖隐式权重或在线向量检索，则本结论被证伪。

### Entailment Map
1. **Clause**: 每次 Video Call 挂断后，系统将通话转录交给 LLM 抽取关于用户的重要信息并加入 List of Facts，再作为下次通话 System 指令的一部分提供给 Lily
   - **Span**: `raw/documents/2025-04-22-video-call-lily-ai.md#L74-L78`
   - **Verbatim Quote**: "If you’ve done several Video Calls, you may wonder, “How does Lily remember that about me?!” when she brings up information from previous calls. This is because after Lily hangs up, we take the call’s transcript, show it to the LLM, and ask “What important information have we learned about the User ?” The information gleaned is then added to a List of Facts. The updated list becomes part of the instructions that the System gives to Lily during your next call."
2. **Clause**: 具体实现即在对话开始前由 System 将用户的 List of Facts（如养两只狗、学建筑、爱吃 taco）直接写入提示
   - **Span**: `raw/documents/2025-04-22-video-call-lily-ai.md#L79-L83`
   - **Verbatim Quote**: "That is to say, before Lily begins talking, the System says “Remember this User ? Here’s a List of Facts: They said they have two dogs, they’re studying architecture, and their favorite food is tacos.” That way, Lily might mention “How are your dogs doing?” or “Have you tried any good tacos lately?” to make the call seem personalized and magical."

## 2. Seat 2 — Prosecutor 5-Vector Audit & Indictments

### 5-Vector Audit
- **`V1_CITATION_ENTAILMENT`**: 2025-04-22-video-call-lily-ai.md#L74-L83 entails that after a Video Call with Lily ends, an LLM extracts important user facts from the transcript into a 'List of Facts' injected into the System instructions for the next call. However, because this consumer blog explicitly simplifies prompt mechanics (using '[etc]' at #L101 and 'whispers in Lily’s ear' at #L71), its silence on vector retrieval, deduplication, or fact-list pruning does NOT positively prove the absence of backend filtering/retrieval as user history grows.
- **`V2_OMITTED_COUNTEREVIDENCE`**: Original card omits that Duolingo operates other AI speaking characters and learner-memory mechanisms—such as Video Calls with Falstaff for guided beginner practice (2026-03-30-video-call-research-report.md#L21-L27) and Duolingo's continuous per-user statistical exercise memory model (2023-09-28-cgtn-duolingo-ai-language-learning.md#L40-L44)—none of which are documented as reducing memory to Lily's 'List of Facts'.
- **`V3_SCOPE_SUBJECT_INFLATION`**: Original card inflates a single April 2025 consumer blog explainer about one feature ('Video Call with Lily') into a timeless statement covering all Duolingo AI characters ('多邻国 AI 角色的记忆是抽取后的事实清单'). Counsel properly restricts subject and date to 2025-04 Video Call with Lily public disclosure.
- **`V4_FORECAST_AS_FACT`**: Clean in Counsel's dated formulation; original card's timeless present tense risked projecting an April 2025 architecture snapshot indefinitely without post-2025 memory architecture disclosures.
- **`V5_CIRCULAR_FALSIFIER`**: Counsel's falsification condition sets up a false dichotomy between 'extracting List of Facts into System instructions' and 'online vector retrieval'—ignoring hybrid implementations where facts are extracted post-call into a store and top-k relevant facts are retrieved/pruned to assemble the System prompt's List of Facts.

### Indictments
- **`IND-01` [`fatal` · `V3_SCOPE_SUBJECT_INFLATION`]**: Original card claim: '多邻国 AI 角色的记忆是抽取后的事实清单，不是模型自由回忆'
  - **Span**: `raw/documents/2026-03-30-video-call-research-report.md#L21-L23`
  - **Verbatim Quote**: "Starting to speak a new language can feel intimidating—but the right support makes all the difference. In Video Calls with Falstaff , learners get supportive, guided practice to learn useful phrases for conversation."
  - **Defect Proof**: Duolingo ships multiple distinct AI characters and learner-modeling systems (including Video Calls with Falstaff for guided beginner speaking practice and per-user statistical skill memory in 2023-09-28-cgtn-duolingo-ai-language-learning.md#L40-L44), whereas 'List of Facts' in 2025-04-22-video-call-lily-ai.md#L74-L83 describes only Video Call with Lily as of April 2025. Subject inflation across all Duolingo AI characters and undated permanence bars unconditional 'verified' status.
  - **Counterexample / Missing Test**: Architectural documentation for Video Calls with Falstaff and post-April-2025 iterations of Video Call with Lily.
- **`IND-02` [`scope_leak` · `V1_CITATION_ENTAILMENT`]**: Original card Alternative Rejection ('而非检索式记忆库——博客没有提到向量库、embedding 或按需检索') and Counsel's mutually exclusive falsifier excluding retrieval/pruning behind List of Facts
  - **Span**: `raw/documents/2025-04-22-video-call-lily-ai.md#L69-L71`
  - **Verbatim Quote**: "After a certain number of back-and-forths, engineers have created a program where the System jumps in and whispers in Lily’s ear “Psst! Say it’s time to go.” This prevents the call from going on forever."
  - **Defect Proof**: The April 2025 post is an explicitly simplified consumer-facing overview that uses anthropomorphic metaphors (#L69-L71) and elides prompt specifications with 'The question needs to… [etc]' (#L101). While #L74-L83 positively entails post-call LLM fact extraction and System-prompt injection of a List of Facts, arguing from silence that no deduplication, token-cap pruning, or relevance retrieval selects which facts enter that System prompt over hundreds of calls exceeds what a non-technical blog overview entails.
  - **Counterexample / Missing Test**: Engineering specification or long-horizon multi-hundred-call test checking whether List of Facts undergoes compaction, cap/pruning, or semantic retrieval before System-prompt injection.

## 3. Seat 1b — Bounded Counsel Rebuttal

- *(No rebuttal round executed)*

## 4. Seat 3 — Epistemic Judge Ruling

- **Final Adjudicated Claim**: 据 2025-04 官方披露，Video Call with Lily 跨通话记忆靠通话后抽取事实清单注入下次 System 指令
- **Verdict**: `conditional` (confidence: `high-inference`)
- **Scope Boundary**: 严格限于 2025-04-22 多邻国官方大众向博客公开说明的 Video Call with Lily 记忆机制；不推及 Video Calls with Falstaff 等其他 AI 角色、学习者常规练习统计记忆模型或 2025-04 之后的版本演进，且该简化科普不排除后台在注入 System 指令前对 List of Facts 做去重、容量裁剪或相关性筛选。
- **Surviving Fatal Indictments**: IND-01
- **Verified Evidence Spans**: raw/documents/2025-04-22-video-call-lily-ai.md#L69-L83, raw/documents/2026-03-30-video-call-research-report.md#L21-L23

### Judicial Rationale

Sustaining IND-01 (fatal) and IND-02 (scope_leak): under Law 2, inflating an April 2025 blog post about Video Call with Lily to cover all Duolingo AI characters across all time fails against other shipped characters such as Video Calls with Falstaff (2026-03-30#L21-L23) and continuous learner statistical modeling. Furthermore, because the April 2025 post is an explicitly simplified consumer overview (#L69-L71, #L101), silence on vector retrieval or fact-list pruning cannot prove absence of backend filtering prior to System-prompt injection. Narrowed to a dated, feature-specific 'conditional' claim with a non-dichotomous falsification condition.
