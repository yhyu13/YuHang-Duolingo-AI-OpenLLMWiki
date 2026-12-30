---
type: debate_receipt
target_card: "conclusion/ai-content-needs-human-checking--refuted"
verdict_status: refuted
epistemic_zone: auxiliary
counsel_run_id: "aa69941f-d2eb-4dfc-8a3f-7c06a5a05318"
counsel_model: "gemini-4-hydrogen-tiered-high (flash)"
counsel_trace: "debates/traces/session-traces.zip#counsel--aa69941f-d2eb-4dfc-8a3f-7c06a5a05318.transcript.jsonl"
prosecutor_run_id: "efcc2cfa-1a5a-4ae3-8bd0-0980ab60e0fb"
prosecutor_model: "gemini-4-carbon-high (pro)"
prosecutor_trace: "debates/traces/session-traces.zip#prosecutor--efcc2cfa-1a5a-4ae3-8bd0-0980ab60e0fb.transcript.jsonl"
judge_run_id: "12711e6e-76ae-47da-b946-82a61031c263"
judge_model: "gemini-4-carbon-high (pro)"
judge_trace: "debates/traces/session-traces.zip#judge--12711e6e-76ae-47da-b946-82a61031c263.transcript.jsonl"
lineage_parent: "conclusion/ai-content-needs-human-checking"
updated: 2026-12-30
---

# Pro-Forum Debate Receipt — `conclusion/ai-content-needs-human-checking--refuted`

- **Verdict Status**: `refuted` (`epistemic_zone: auxiliary`, `assertable: false`)
- **Seat 1 (Counsel)**: `aa69941f-d2eb-4dfc-8a3f-7c06a5a05318` (`gemini-4-hydrogen-tiered-high (flash)`) — Trace: `debates/traces/session-traces.zip#counsel--aa69941f-d2eb-4dfc-8a3f-7c06a5a05318.transcript.jsonl`
- **Seat 2 (Prosecutor)**: `efcc2cfa-1a5a-4ae3-8bd0-0980ab60e0fb` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#prosecutor--efcc2cfa-1a5a-4ae3-8bd0-0980ab60e0fb.transcript.jsonl`
- **Seat 3 (Epistemic Judge)**: `12711e6e-76ae-47da-b946-82a61031c263` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#judge--12711e6e-76ae-47da-b946-82a61031c263.transcript.jsonl`
- **Split Lineage Note**: Split auxiliary (refuted) extracted during Pro-Forum adjudication of conclusion/ai-content-needs-human-checking.

## 1. Seat 1 — Counsel Brief & Entailment Map

- **Proposed Claim**: 批量 AI 生成教学内容需保留人工检查或抽检闸门，不可凭单次 demo 推断批量质量
- **Epistemic Kind**: `guard` (recommended: `guard`)
- **Proposed Scope Boundary**: 面向学习者的批量 AI 叙事/教学内容生产（依据 2026-04-10 多邻国 CEO 访谈所述 100 篇故事仅约 30 篇可用的实践经验）；不排除未来高可靠自动评估在特定结构化题型中替代部分人工复核。
- **Falsification Condition**: 在无人工检查与抽检的情况下，批量 AI 生成叙事教学内容稳定达到与人工筛选后同等的质量合格率且未出现不合理内容。

### Entailment Map
1. **Clause**: CEO 指出单次 demo 故事看似惊艳，但批量生成 100 篇故事时往往只有约 30 篇可用，仍需人工检查筛选，所有内容均设检查或抽检环节保障质量
   - **Span**: `raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L419-L430`
   - **Verbatim Quote**: "because when you see a demo and you ask [12:10] it to come up with a story, somehow [12:11] those demos always look amazing. But [12:13] then when you try to come up with a [12:14] hundred stories, you realize that only [12:16] like 30 are good and the other 70 are So [12:18] humans still need to check and select. [12:20] >> Oh, check. Yeah, yeah, all our content [12:22] needs to be there there's a lot of steps [12:25] to try to either check it or spot check [12:28] it or or something to make sure that the [12:30] quality's high."

## 2. Seat 2 — Prosecutor 5-Vector Audit & Indictments

### 5-Vector Audit
- **`V1_CITATION_ENTAILMENT`**: 2026-04-10-duolingo-ceo-ai-interview.md#L414-L430 entails only that in Luis von Ahn's experience with AI story generation ('narrative like stories'), single demos look great while roughly 30 of 100 batch-generated stories are good, so Duolingo applies human checking or spot-checking steps.
- **`V2_OMITTED_COUNTEREVIDENCE`**: Original card asserts unconditionally 'AI 生成教学内容必须保留人工检查与筛选', omitting Duolingo's own synchronous generative teaching system Video Call with Lily (2025-04-22-video-call-lily-ai.md#L90-L108, #L136-L152), where learner-facing vocabulary questions and mid-call pedagogical responses are generated live by LLMs without any human pre-delivery screening—and where controlled studies still measured significant speaking gains (2026-03-30-video-call-research-report.md#L31-L40). Also omits Duolingo DET evidence (2026-07-08-build-ai-systems-for-discernment-not-approval.md#L16, #L78-L80) that naive human checking fails ~50% of the time due to automation bias.
- **`V3_SCOPE_SUBJECT_INFLATION`**: Original card inflates an informal oral illustration about narrative stories ('only like 30 are good') into a universal mandate over all AI-generated instructional content. Counsel appropriately narrows toward batch narrative/teaching content as a 'guard', which must explicitly exclude real-time conversational generation and avoid treating '30/100' as a formal psychometric benchmark.
- **`V4_FORECAST_AS_FACT`**: Clean: Counsel explicitly leaves open future high-reliability automated evaluation replacing portions of manual review on structured item types.
- **`V5_CIRCULAR_FALSIFIER`**: Counsel's falsification condition (unreviewed batch narrative generation matching human-screened quality pass rates with zero nonsensical items) is testable. Note also the negated anti-pattern ('inferring batch LLM narrative pass rates from cherry-picked single-story demos', #L419-L425).

### Indictments
- **`IND-01` [`fatal` · `V2_OMITTED_COUNTEREVIDENCE`]**: AI 生成教学内容必须保留人工检查与筛选
  - **Span**: `raw/documents/2025-04-22-video-call-lily-ai.md#L90-L92`
  - **Verbatim Quote**: "In fact, when your Video Call is ringing, that’s when the System is formulating the first question."
  - **Defect Proof**: Duolingo's own real-time AI speaking tutor (Video Call with Lily) generates CEFR- and vocabulary-targeted learner prompts and mid-call conversational feedback dynamically at call time via Conversation Prep and Mid-Call Evaluation prompts without human pre-delivery checking or selection, yet achieved statistically superior speaking test gains (2026-03-30-video-call-research-report.md#L31-L40). This refutes universal scope over all AI-generated instructional content and forbids 'verified' status.
  - **Counterexample / Missing Test**: Live LLM-generated instructional questions and conversational turns in Video Call with Lily delivered directly to learners with automated Mid-Call Evaluation checks rather than human screening.
- **`IND-02` [`scope_leak` · `V3_SCOPE_SUBJECT_INFLATION`]**: 批量 AI 生成教学内容需保留人工检查或抽检闸门（将口头叙事故事 30/100 估算外推至全部批量教学题型，且忽略人工审核橡皮图章风险）
  - **Span**: `raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L422-L425`
  - **Verbatim Quote**: "[12:13] then when you try to come up with a [12:14] hundred stories, you realize that only [12:16] like 30 are good and the other 70 are So [12:18] humans still need to check and select."
  - **Defect Proof**: The 'only like 30 are good' remark is an informal spoken estimate specifically about open-ended narrative stories ('narrative like stories', #L414), not an audited defect rate across structured grammar/vocabulary exercises, and Duolingo's own DET research (2026-07-08-build-ai-systems-for-discernment-not-approval.md#L16, #L78-L80) shows human review without discernment-engineered friction degrades into 50% rubber-stamping.
  - **Counterexample / Missing Test**: Audited pass-rate breakdown by instructional content type (narrative stories vs structured drills) and reviewer calibration metrics against cognitive surrender.

## 3. Seat 1b — Bounded Counsel Rebuttal

- *(No rebuttal round executed)*

## 4. Seat 3 — Epistemic Judge Ruling

- **Final Adjudicated Claim**: 离线批量 AI 生成叙事教学内容须设人工检查或抽检闸门，不可凭单次 demo 推断批量合格率
- **Verdict**: `guard` (confidence: `high-inference`)
- **Scope Boundary**: 限于离线批量生产的叙事故事与课程内容（依据多邻国批量生成 100 篇故事仅约 30 篇合格的经验）；实时对话练习（如 Video Call with Lily 在响铃期及通话中由 LLM 即时生成并自动评估的练习提问）不适用人工预审，且人工审核环节本身须按辨别力交互设计配置摩擦以防 50% 橡皮图章偏见。
- **Surviving Fatal Indictments**: IND-01
- **Verified Evidence Spans**: raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L414-L430, raw/documents/2025-04-22-video-call-lily-ai.md#L90-L92, raw/documents/2026-03-30-video-call-research-report.md#L31-L34, raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L78-L80

### Judicial Rationale

Sustaining IND-01 (fatal) and IND-02 (scope_leak): under Law 2, universal mandate over all AI-generated instructional content is refuted by Duolingo's own synchronous Video Call with Lily, which generates learner-facing questions live without human pre-screening (2025-04-22#L90-L92) and achieved verified speaking score gains (2026-03-30#L31-L34). Scoped to offline batch narrative/course generation, #L414-L430 supports a quality 'guard' (noting DET automation-bias constraints on human review, 2026-07-08#L78-L80). Under Law 4 Case 2, the explicitly negated dead-end anti-pattern—extrapolating single-story demo quality to unscreened batch narrative production—is split to Auxiliary as 'refuted'.
