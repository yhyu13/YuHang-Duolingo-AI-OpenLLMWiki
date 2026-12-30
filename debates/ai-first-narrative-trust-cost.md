---
type: debate_receipt
target_card: "conclusion/ai-first-narrative-trust-cost"
verdict_status: agnostic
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
updated: 2026-12-30
---

# Pro-Forum Debate Receipt — `conclusion/ai-first-narrative-trust-cost`

- **Verdict Status**: `agnostic` (`epistemic_zone: auxiliary`, `assertable: false`)
- **Seat 1 (Counsel)**: `aa69941f-d2eb-4dfc-8a3f-7c06a5a05318` (`gemini-4-hydrogen-tiered-high (flash)`) — Trace: `debates/traces/session-traces.zip#counsel--aa69941f-d2eb-4dfc-8a3f-7c06a5a05318.transcript.jsonl`
- **Seat 2 (Prosecutor)**: `efcc2cfa-1a5a-4ae3-8bd0-0980ab60e0fb` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#prosecutor--efcc2cfa-1a5a-4ae3-8bd0-0980ab60e0fb.transcript.jsonl`
- **Seat 3 (Epistemic Judge)**: `12711e6e-76ae-47da-b946-82a61031c263` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#judge--12711e6e-76ae-47da-b946-82a61031c263.transcript.jsonl`

## 1. Seat 1 — Counsel Brief & Entailment Map

- **Proposed Claim**: 多邻国 2025-04“AI 优先”公开叙事曾引发舆论误解与部分用户抗议，迫使 CEO 事后澄清未裁员
- **Epistemic Kind**: `empirical` (recommended: `conditional`)
- **Proposed Scope Boundary**: 仅反映多邻国 2025-04 全员信事件（抗议声浪与文化温度质疑主要来自第三方低播放解说摘要，CEO 事后在 2026-04 一手访谈中回应外界误解并重申从未裁员）；现有证据未提供内部员工反弹调查或留存/收入受损的定量数据。
- **Falsification Condition**: 若有官方一手记录证明 2025-04 全员信后未出现公开舆论风波、用户抗议或 CEO 事后口径澄清需求，则本事实陈述被证伪。

### Entailment Map
1. **Clause**: 视频简介记录 2025-04 全员信宣布减少承包商与 AI 优先后引发舆论风波，CEO 事后承认缺乏足够背景解释并澄清未裁正式员工
   - **Span**: `raw/videos/2026-04-24-duolingo-ai-transformation-case.md#L10-L10`
   - **Verbatim Quote**: "2025年4月CEO在全员信中宣布“AI优先”战略，称未来只在无法自动化时才增加人手。公司明确将“逐步停止使用承包商从事AI能胜任的工作”。此举引发舆论轩然大波，CEO事后承认“我没有给出足够的背景解释”，并澄清不会裁减正式员工，公司从未进行过全职员工裁员。"
2. **Clause**: 第三方解说称 2025-04 全员信后出现部分用户抗议与卸载声音及对 AI 稀释文化温度的质疑
   - **Span**: `raw/videos/2026-04-24-duolingo-ai-transformation-case.md#L157-L166`
   - **Verbatim Quote**: "在2025年4月发出全员性之后 [05:43-05:45] 多林国就面临了部分 [05:45-06:15] 谢谢大家 [05:45-05:46] 用户的抗议声浪 [05:46-05:50] 甚至有一些狂热者提出要进行卸载 [05:50-05:55] 然后另一方面也有人去怀疑 [05:55-05:57] AI生成的内容是否会稀释 [05:57-05:59] 语言背后的文化温度 [05:59-06:00] 通俗来说就是 [06:00-06:02] AI生成的内容有没有灵魂"
3. **Clause**: CEO 在 2026-04 一手访谈中强调内部黄金法则是只用 AI 造福学习者，否认以 AI 替代员工裁员
   - **Span**: `raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L73-L78`
   - **Verbatim Quote**: "have this golden rule. We're only going [01:27] to use AI to benefit our learners. Some [01:29] people may imagine that you know, some [01:30] companies may be firing people and and [01:33] having AI do their job. That's not what [01:35] we're doing whatsoever."
4. **Clause**: CEO 与主持人明确指出外界网传属于误解，多邻国从未进行过裁员
   - **Span**: `raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L782-L788`
   - **Verbatim Quote**: "We have never [23:23] laid anybody off here. We have never [23:24] done a layoff. Despite what the internet [23:26] may think, Yeah, I think they [23:28] misunderstood you. [23:30] No. [23:30] >> We've never done a layoff here."

## 2. Seat 2 — Prosecutor 5-Vector Audit & Indictments

### 5-Vector Audit
- **`V1_CITATION_ENTAILMENT`**: FATAL PROVENANCE & ENTAILMENT FAILURE: Every concrete allegation of a '2025-04 AI-first memo', 'user protests', 'uninstalls', and CEO admission '我没有给出足够的背景解释' comes exclusively from raw/videos/2026-04-24-duolingo-ai-transformation-case.md (#L10, #L157-L166), whose own header (#L4) explicitly warns it is a low-view non-official third-party Bilibili commentary whose assertions cannot be relied upon without official Duolingo sources. Furthermore, '员工反弹' (employee backlash) in the original card is completely absent even from that third-party video, and the primary 2026-04-10 CEO interview (#L73-L78, #L782-L788) never mentions a 2025-04 memo, user protests, or uninstalls—only responding to a host question about tech-industry layoff rumors.
- **`V2_OMITTED_COUNTEREVIDENCE`**: No source in raw/ provides any measurement of churn, uninstall rate, retention drop, revenue damage, or employee turnover following April 2025; the very same third-party video (#L142-L155) claims rapid DAU (+51%) and paid subscriber (+37%) growth (citing 2024 figures), leaving post-2025-04 'trust cost' completely unquantified.
- **`V3_SCOPE_SUBJECT_INFLATION`**: Original card inflates an unverified third-party Bilibili narrative about one company into a cross-enterprise causal law ('把 AI 优先讲成替代人，会引发用户与员工反弹，效率收益伴随信任成本'). Counsel narrows to the single Duolingo event but inconsistently recommends Truth Core status='conditional' here while demoting Card 8 (sourced from the exact same uncorroborated third-party video #L4) to status='agnostic'.
- **`V4_FORECAST_AS_FACT`**: Original card projects a predictive cross-company behavioral law ('会引发...') from uncorroborated secondary commentary without longitudinal evidence.
- **`V5_CIRCULAR_FALSIFIER`**: Counsel's falsification condition shifts the burden of proof ('若有官方一手记录证明 2025-04 全员信后未出现公开舆论风波...则本事实陈述被证伪'), asking for official proof of a negative to falsify an uncorroborated third-party claim!

### Indictments
- **`IND-01` [`fatal` · `V1_CITATION_ENTAILMENT`]**: 把 AI 优先讲成替代人，会引发用户与员工反弹 / Counsel proposed_claim ('多邻国 2025-04“AI 优先”公开叙事曾引发舆论误解与部分用户抗议，迫使 CEO 事后澄清未裁员', recommended_status='conditional')
  - **Span**: `raw/videos/2026-04-24-duolingo-ai-transformation-case.md#L4-L4`
  - **Verbatim Quote**: "- **性质**: 第三方案例解说（非 Duolingo 官方发布，非工程师一手分享），播放量较低；视频中的数字与论断需以 Duolingo 官方公告/财报/一手访谈为准。"
  - **Defect Proof**: The raw file's own provenance header (#L4) explicitly disqualifies this low-view third-party commentary as standalone authority unless corroborated by official Duolingo announcements, filings, or primary interviews. Primary interview 2026-04-10-duolingo-ceo-ai-interview.md (#L73-L78, #L771-L788) discusses general industry AI layoff rumors without ever mentioning a 2025-04 memo, user protests, uninstalls, or an apology for missing context, and '员工反弹' is absent from all raw/ files. Under the exact same evidentiary standard Counsel applied to Card 8, uncorroborated third-party claims with burden-reversing falsifiers cannot enter Truth Core ('conditional') and belong in 'agnostic' (insufficient_evidence).
  - **Counterexample / Missing Test**: Primary official sources (the actual April 2025 CEO memo text, CEO's primary follow-up statement, and verified user retention/employee survey records) missing from raw/.
- **`IND-02` [`fatal` · `V2_OMITTED_COUNTEREVIDENCE`]**: 效率收益伴随信任成本（断言公开叙事造成实质留存、信任或员工稳定性损失）
  - **Span**: `raw/videos/2026-04-24-duolingo-ai-transformation-case.md#L142-L145`
  - **Verbatim Quote**: "[05:01-05:03] 但这一系列的转型 [05:03-05:06] 为多灵果带来了非常明显的业绩爆发 [05:06-05:09] 它的日活跃用户达到了4050万 [05:09-05:11] 同比大涨51%"
  - **Defect Proof**: Even within the third-party commentary, no post-2025-04 churn, uninstall rate, DAU drop, or employee attrition metric is presented to substantiate an empirical 'trust cost' offsetting efficiency gains; the only quantitative metrics in the transcript celebrate business growth while mixing noisy ASR lines ('[05:45-06:15] 谢谢大家' at #L159). Furthermore, Counsel's falsification condition commits a burden-of-proof inversion by demanding official primary proof of non-occurrence to falsify a third-party rumor.
  - **Counterexample / Missing Test**: Audited post-April-2025 quarterly filings (10-Q/10-K) or brand/churn telemetry measuring DAU, paid subscriber retention, and employee turnover before vs after the April 2025 memo.

## 3. Seat 1b — Bounded Counsel Rebuttal

- *(No rebuttal round executed)*

## 4. Seat 3 — Epistemic Judge Ruling

- **Final Adjudicated Claim**: 企业将 AI 优先战略表述为替代人力会触发用户抵制与员工反弹，并产生实质留存或品牌信任成本
- **Verdict**: `agnostic` (confidence: `hypothesis`)
- **Scope Boundary**: 围绕多邻国被第三方视频提及的 2025-04“AI 优先/停用部分承包商”风波及其跨企业外推；现有语料中关于全员信措辞、卸载抗议与事后致歉均仅出自明确标注需官方核实的低播放第三方 B 站视频，一手 CEO 访谈仅否认裁员而未证实员工反弹或留存受损。
- **Surviving Fatal Indictments**: IND-01, IND-02
- **Verified Evidence Spans**: raw/videos/2026-04-24-duolingo-ai-transformation-case.md#L4-L4, raw/videos/2026-04-24-duolingo-ai-transformation-case.md#L10-L10, raw/videos/2026-04-24-duolingo-ai-transformation-case.md#L156-L171, raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L782-L796
- **Stricken False-Entailment Spans**: raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L73-L75
- **Agnostic Reason**: `insufficient_evidence`
- **Decisive Test**: 调取 2025-04 多邻国 CEO 全员信及后续公开澄清的一手原文，并核查事件前后季度财报（10-Q/10-K）的 DAU、付费退订率、卸载率及内部员工离职率数据。

### Judicial Rationale

Sustaining IND-01 (fatal) and IND-02 (fatal): under Law 1, 2026-04-10#L73-L75 is stricken as a truncated mid-sentence fragment regarding learner-benefit rules that does not entail user/employee backlash or trust cost. Under Laws 2 and 3, every concrete claim of an April 2025 memo, user uninstall protests, and CEO apology comes solely from a low-view third-party Bilibili video whose own header (#L4) explicitly disqualifies its assertions without official Duolingo corroboration, '员工反弹' is absent from all raw/ files, and zero churn or retention-loss telemetry exists. Consistent with Card 8, uncorroborated third-party hearsay must be ruled 'agnostic' ('insufficient_evidence').
