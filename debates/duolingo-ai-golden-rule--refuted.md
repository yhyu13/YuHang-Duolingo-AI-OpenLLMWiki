---
type: debate_receipt
target_card: "conclusion/duolingo-ai-golden-rule--refuted"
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
lineage_parent: "conclusion/duolingo-ai-golden-rule"
updated: 2026-12-30
---

# Pro-Forum Debate Receipt — `conclusion/duolingo-ai-golden-rule--refuted`

- **Verdict Status**: `refuted` (`epistemic_zone: auxiliary`, `assertable: false`)
- **Seat 1 (Counsel)**: `d29f6477-a488-4064-a138-9a81122bb7ae` (`gemini-4-hydrogen-tiered-high (flash)`) — Trace: `debates/traces/session-traces.zip#counsel--d29f6477-a488-4064-a138-9a81122bb7ae.transcript.jsonl`
- **Seat 2 (Prosecutor)**: `287061bc-69fd-4562-84aa-bbe9bdcdca1c` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#prosecutor--287061bc-69fd-4562-84aa-bbe9bdcdca1c.transcript.jsonl`
- **Seat 3 (Epistemic Judge)**: `27d2955b-352e-4f1d-8825-cd4b14b77aa0` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#judge--27d2955b-352e-4f1d-8825-cd4b14b77aa0.transcript.jsonl`
- **Split Lineage Note**: Split auxiliary (refuted) extracted during Pro-Forum adjudication of conclusion/duolingo-ai-golden-rule.

## 1. Seat 1 — Counsel Brief & Entailment Map

- **Proposed Claim**: 据 CEO 访谈自述，多邻国以造福学习者为 AI 准则并撤回了正式员工 AI 使用率绩效考核
- **Epistemic Kind**: `empirical` (recommended: `conditional`)
- **Proposed Scope Boundary**: 源自 2026-04-10 CEO Luis von Ahn 公开访谈自述，适用于撤回考核备忘录后的多邻国正式员工绩效体系；不涵盖外包内容翻译承包商缩减策略（见 2026-04-24 第三方解说），且缺乏独立内部审计数据。
- **Falsification Condition**: 若多邻国官方文件或内部员工证实 AI 使用率仍作为正式员工硬性绩效考核指标，或产品决策以使用 AI 为由明确损害学习者利益，则本结论失效。

### Entailment Map
1. **Clause**: CEO 称内部黄金法则是只用 AI 造福学习者
   - **Span**: `raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L73-L74`
   - **Verbatim Quote**: "have this golden rule. We're only going [01:27] to use AI to benefit our learners. Some"
2. **Clause**: 公司曾将 AI 使用纳入绩效考核，因员工质疑是否为用而用而撤回，回归以工作结果为准
   - **Span**: `raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L166-L181`
   - **Verbatim Quote**: "right, at Duolingo? For a while it was [04:25] part of performance reviews. We decided [04:26] not to do that and I'll tell you why. I [04:27] sent the memo to the company that said, [04:29] you know, part of your performance [04:31] review is going to be usage of AI. [04:33] And we found that people were [04:36] I don't know if they were doing that, [04:37] but they were kind of asking, like, "Do [04:39] you just want us to use AI for AI's [04:40] sake?" [04:42] And at the end we backtracked and we [04:43] said, "No, look, [04:45] the most important thing in your [04:46] performance is that you are doing, you [04:49] know, whatever your job is as well as"
3. **Clause**: 边界限定：外包翻译承包商仍受 AI 替代策略影响，与正式员工不裁员口径并存
   - **Span**: `raw/videos/2026-04-24-duolingo-ai-transformation-case.md#L10-L10`
   - **Verbatim Quote**: "语言学习平台Duolingo自2023年起多次削减内容翻译承包商，2025年4月CEO在全员信中宣布“AI优先”战略，称未来只在无法自动化时才增加人手。公司明确将“逐步停止使用承包商从事AI能胜任的工作”。此举引发舆论轩然大波，CEO事后承认“我没有给出足够的背景解释”，并澄清不会裁减正式员工，公司从未进行过全职员工裁员。一个押注AI内容生产、又不得不管理舆论风险的典型案例。"

## 2. Seat 2 — Prosecutor 5-Vector Audit & Indictments

### 5-Vector Audit
- **`V1_CITATION_ENTAILMENT`**: DEFECT FOUND: Original card cites #L73-L75 for '而不是用 AI 替代人', which actually cuts off mid-sentence at 'Some people may imagine that you know, some' (the layoff denial is on L76-L78). Furthermore, Counsel's proposed_claim injects '正式员工' into the performance-review backtrack (#L166-L181), whereas L169-L171 states 'sent the memo to the company' without employee-class qualification, importing '正式员工' from a low-view third-party Bilibili commentary (2026-04-24-duolingo-ai-transformation-case.md#L4, #L10).
- **`V2_OMITTED_COUNTEREVIDENCE`**: FATAL DEFECT: Original card claims Duolingo anchors AI solely in benefiting learners rather than replacing people, omitting 2026-04-24-duolingo-ai-transformation-case.md#L10-L10 (repeated cuts to content-translation contractors since 2023, April 2025 'AI-first' memo adding headcount only when work cannot be automated, and phasing out contractors on AI-capable tasks) as well as #L66-L68 ('nobody gets hired unless team proves AI can do the work first') and #L130-L133 (mandatory vibe-coding across HR and finance for internal KPI dashboards, unrelated to learner benefit).
- **`V3_SCOPE_SUBJECT_INFLATION`**: FATAL DEFECT: Both original card and Counsel (recommended_status='conditional', epistemic_kind='empirical') elevate an uncorroborated, self-interested CEO podcast interview into an empirical Truth Core organizational fact despite zero internal HR policy documents, zero audited learner-benefit metrics, and direct internal contradiction with mandatory non-learner internal AI usage (#L130-L133, #L154-L156).
- **`V4_FORECAST_AS_FACT`**: CLEAN WITH CAVEAT: 'We're only going to use AI to benefit our learners' (#L73-L74) is phrased as an ongoing policy pledge rather than a dated technological forecast, though unverified prospectively.
- **`V5_CIRCULAR_FALSIFIER`**: WEAK FALSIFIER & RETIRED POLICY: '造福学习者 / 明确损害学习者利益' lacks any operationalized metric in raw/, making the second falsifier branch vulnerable to post-hoc rationalization; additionally, the abandoned AI-usage performance-review memo (#L169-L190) represents an explicitly tried-and-retracted management anti-pattern.

### Indictments
- **`IND-01` [`fatal` · `V2_OMITTED_COUNTEREVIDENCE`]**: 多邻国把 AI 使用锚定在造福学习者，而非用 AI 使用率考核员工 / 只用 AI 造福学习者，而不是用 AI 替代人
  - **Span**: `raw/videos/2026-04-24-duolingo-ai-transformation-case.md#L10-L10`
  - **Verbatim Quote**: "语言学习平台Duolingo自2023年起多次削减内容翻译承包商，2025年4月CEO在全员信中宣布“AI优先”战略，称未来只在无法自动化时才增加人手。公司明确将“逐步停止使用承包商从事AI能胜任的工作”。"
  - **Defect Proof**: Original card asserts Duolingo uses AI solely to benefit learners rather than replace human workers, directly omitting contractor reductions since 2023 and the April 2025 AI-first headcount gate phasing out contractors on AI-capable work.
  - **Counterexample / Missing Test**: 2023–2025 contractor reductions and headcount automation gating in raw/videos/2026-04-24-duolingo-ai-transformation-case.md#L10-L10; missing independent HR policy and headcount audit.
- **`IND-02` [`fatal` · `V3_SCOPE_SUBJECT_INFLATION`]**: Counsel recommended_status=conditional (empirical): 据 CEO 访谈自述，多邻国以造福学习者为 AI 准则并撤回了正式员工 AI 使用率绩效考核
  - **Span**: `raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L130-L133`
  - **Verbatim Quote**: "[03:20] not just engineers. Every single person, [03:22] people from you know, HR, people from [03:25] the finance team, everybody had to vibe [03:27] code something. So, everybody"
  - **Defect Proof**: Elevating a single CEO's verbal PR 'golden rule' ('only going to use AI to benefit our learners') into empirical Truth Core status contradicts his own statement 2 minutes later that HR and finance had to vibe-code internal tools/dashboards, as well as internal engineering cost-saving agents (2025-12-04-building-ai-agent-feature-flags.md#L15), with zero independent internal audit.
  - **Counterexample / Missing Test**: Mandatory non-learner vibe-coding across HR/finance (#L130-L133) and internal engineering automation; requires primary HR memo text and independent organizational audit to substantiate as empirical Truth Core.
- **`IND-03` [`scope_leak` · `V1_CITATION_ENTAILMENT`]**: Counsel proposed_claim: 撤回了正式员工 AI 使用率绩效考核 (#L166-L181) & Original #L73-L75 for '而不是用 AI 替代人'
  - **Span**: `raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L169-L171`
  - **Verbatim Quote**: "[04:27] sent the memo to the company that said, [04:29] you know, part of your performance [04:31] review is going to be usage of AI."
  - **Defect Proof**: Lines 166-181 state 'sent the memo to the company' without specifying '正式员工' (which Counsel cross-imported from a non-authoritative third-party Bilibili summary about layoffs in 2026-04-24-duolingo-ai-transformation-case.md#L4, #L10), and original #L73-L75 stops before lines 76-78 where firing people is discussed.
  - **Counterexample / Missing Test**: Correct span to #L73-L78 and remove unentailed '正式员工' interpolation from the performance-review clause unless primary memo text is produced.

## 3. Seat 1b — Bounded Counsel Rebuttal

- *(No rebuttal round executed)*

## 4. Seat 3 — Epistemic Judge Ruling

- **Final Adjudicated Claim**: 组织推进 AI 增效时应以实际工作结果而非硬性 AI 使用率指标作为绩效考核标准
- **Verdict**: `guard` (confidence: `high-inference`)
- **Scope Boundary**: 源自 2026-04-10 多邻国 CEO 访谈披露的内部管理复盘：公司曾发备忘录将 AI 使用纳入绩效考核，因引发“为用 AI 而用 AI”质疑而撤回并回归结果导向（#L166-L190）；不构成外部独立审计证明，亦不涵盖公司对外包翻译承包商的缩减及新增编制的自动化前置审批门槛。
- **Surviving Fatal Indictments**: IND-01, IND-02
- **Verified Evidence Spans**: raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L165-L190
- **Stricken False-Entailment Spans**: raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L73-L75

### Judicial Rationale

采纳检方 IND-01、IND-02（均属 fatal）及 IND-03：原卡与辩方将 CEO 访谈中未经审计的公关口号（“只用 AI 造福学习者”）升格为经验事实，不仅遗漏了 2023 年起削减内容翻译承包商与 2025-04“仅在无法自动化时增员”的外包替代事实（2026-04-24-duolingo-ai-transformation-case.md#L10-L10），更与同场访谈中 HR/财务全员须用 AI 编写内部 KPI 看板（#L130-L133）及内部省时清理 feature flag Agent（2025-12-04-building-ai-agent-feature-flags.md#L15-L15）直接矛盾；且原引 #L73-L75 半句截断、#L166-L181 并未限定“正式员工”。依据法则 1、2、4，剔除失真引文 #L73-L75，将主卡降级收敛为撤回 AI 使用率绩效考核的组织管理守则（guard），并将被反例证伪的“仅用于造福学习者、不替代人力或内部降本”公关全称命题分拆至辅助账本标记为 refuted。
