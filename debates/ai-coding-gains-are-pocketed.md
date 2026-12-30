---
type: debate_receipt
target_card: "conclusion/ai-coding-gains-are-pocketed"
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

# Pro-Forum Debate Receipt — `conclusion/ai-coding-gains-are-pocketed`

- **Verdict Status**: `agnostic` (`epistemic_zone: auxiliary`, `assertable: false`)
- **Seat 1 (Counsel)**: `aa69941f-d2eb-4dfc-8a3f-7c06a5a05318` (`gemini-4-hydrogen-tiered-high (flash)`) — Trace: `debates/traces/session-traces.zip#counsel--aa69941f-d2eb-4dfc-8a3f-7c06a5a05318.transcript.jsonl`
- **Seat 2 (Prosecutor)**: `efcc2cfa-1a5a-4ae3-8bd0-0980ab60e0fb` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#prosecutor--efcc2cfa-1a5a-4ae3-8bd0-0980ab60e0fb.transcript.jsonl`
- **Seat 3 (Epistemic Judge)**: `12711e6e-76ae-47da-b946-82a61031c263` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#judge--12711e6e-76ae-47da-b946-82a61031c263.transcript.jsonl`

## 1. Seat 1 — Counsel Brief & Entailment Map

- **Proposed Claim**: 据多邻国 CEO 访谈观察，大型团队因协作、既有代码库与失败调试，AI 提效呈局部而非 10 倍
- **Epistemic Kind**: `empirical` (recommended: `conditional`)
- **Proposed Scope Boundary**: 基于 2026-04-10 多邻国 CEO Luis von Ahn 访谈口述经验，适用对象为需跨部门协作、开会并维护既有大型代码库的公司；一人公司或从零新建代码库不在其“无 10 倍提速”范围内（且原文未提供内部定量遥测报表）。
- **Falsification Condition**: 若存在可核验的内部研发度量表明大型既有代码库团队在端到端功能交付上实现持续 10 倍提速，且 AI 失败路径调试不再抵消顺利路径节省的时间，则该经验判断被证伪。

### Entailment Map
1. **Clause**: CEO 指出 AI 编程顺利路径很快，但失败路径调试极耗时，有时花费超过前面省下的时间
   - **Span**: `raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L406-L410`
   - **Verbatim Quote**: "the the happy path is really fast. Okay, [11:45] it worked. But the unhappy path makes it [11:47] so that it takes so long that you end up [11:49] spending more effort on that than the [11:51] time you saved on the other things."
2. **Clause**: 公司整体未见 10 倍功能产出，提速仅呈局部口袋状分布，而一人公司更快且 AI 对既有代码库不如全新代码库擅长
   - **Span**: `raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L450-L461`
   - **Verbatim Quote**: "know, a little faster. So overall, we're [13:09] not seeing like we're putting out 10 [13:11] times as many features. We're not. We're [13:13] seeing some speed ups here and there in [13:15] different pockets of the company. But [13:16] again, it's what you said. One-person [13:18] companies are a lot faster, but it's [13:20] because you don't have to interface with [13:22] all the other parts of the company, etc. [13:24] Also, AI is not as good with existing [13:26] code bases rather than with a brand new [13:28] code base."

## 2. Seat 2 — Prosecutor 5-Vector Audit & Indictments

### 5-Vector Audit
- **`V1_CITATION_ENTAILMENT`**: Original card cites #L395-L410 and #L430-L455 of 2026-04-10-duolingo-ceo-ai-interview.md (plus an uncited body anchor #L1065-L1076) from noisy YouTube auto-captions (#L7). In the cited lines themselves, CEO Luis von Ahn repeatedly answers 'I don't know' regarding company-wide AI productivity (#L432), failure rates (#L399-L400), and coding speedup (#L449-L450), and earlier states management is not tracking AI task replacement (#L85-L87). Unmeasured oral guesswork does not entail an empirical law.
- **`V2_OMITTED_COUNTEREVIDENCE`**: Both original card ('调试与协作环节无法同步加速') and Counsel omit direct counterevidence from Duolingo's own later engineering blogs: (1) November 2026 AI STR Fix (2026-11-04-ai-bug-fixing-agent.md#L21-L46) specifically automated hours of debugging, log/event triage, experiment/PR attribution, and CI repair on Duolingo's existing large codebase; (2) Duolingo's agent platform cut production agent setup from 'several weeks' to 'about 10 minutes' (>10x on that workflow, 2026-08-04-production-ready-ai-agent-platform.md#L130-L131); (3) two non-engineers built the fastest-growing Chess course in 6 months (#L49-L53).
- **`V3_SCOPE_SUBJECT_INFLATION`**: Original card states an unconditional industry-wide causal conclusion ('AI 编程提效是局部的，不是公司级 10 倍；调试与协作环节无法同步加速'), and Counsel still assigns epistemic_kind='empirical', recommended_status='conditional' across large organizations maintaining existing codebases based solely on one CEO's unmeasured podcast remarks.
- **`V4_FORECAST_AS_FACT`**: Luis explicitly qualifies his remarks temporally ('we're starting to see a difference here, but it wasn't the case a year ago', #L373-L375; 'at least at the moment', #L447-L448). Turning a transient April 2026 snapshot into a durable rule that debugging cannot accelerate alongside coding fails even within Duolingo's own 2026 timeline.
- **`V5_CIRCULAR_FALSIFIER`**: Counsel's falsification condition demands verifiable internal R&D telemetry showing sustained 10x end-to-end feature delivery, highlighting that the affirmative claim itself lacks any internal R&D telemetry in raw/.

### Indictments
- **`IND-01` [`fatal` · `V3_SCOPE_SUBJECT_INFLATION`]**: AI 编程提效是局部的，不是公司级 10 倍 / Counsel epistemic_kind='empirical', recommended_status='conditional' across large existing-codebase organizations
  - **Span**: `raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L430-L435`
  - **Verbatim Quote**: "So if we compare today [12:32] and a year ago, how much more productive [12:34] the company is with AI? I don't know. [12:36] It's more in pockets. And I don't know [12:38] if any larger company that has seen like [12:40] a 10x speed up in like"
  - **Defect Proof**: When asked how much more productive Duolingo is with AI, Luis von Ahn literally replies 'I don't know. It's more in pockets' (#L432-L433), admits 'We as a management team are not necessarily tracking' (#L85-L87), and guesses AI failure fractions with 'I don't know, what fraction time it doesn't work' (#L399-L400). Anecdotal single-executive podcast impressions without DORA/PR/cycle-time telemetry cannot ground a cross-company empirical Truth Core rule (must be demoted to agnostic for cross-org empirical claims, or strictly bounded as Duolingo CEO's April 2026 qualitative impression with confidence!='fact').
  - **Counterexample / Missing Test**: Controlled engineering productivity telemetry (PR cycle time, defect escape rate, debug time, feature throughput) across large existing-codebase teams before and after agentic tooling.
- **`IND-02` [`scope_leak` · `V2_OMITTED_COUNTEREVIDENCE`]**: 调试与协作环节无法同步加速
  - **Span**: `raw/documents/2026-11-04-ai-bug-fixing-agent.md#L46-L46`
  - **Verbatim Quote**: "AI STR Fix has fixed release-blocking bugs. It automates hours of manual work on each STR bug ticket it runs on. Teams are now adding their own AI context steps to automate manual triage work specific to the bugs they own."
  - **Defect Proof**: Seven months after the April 2026 interview, Duolingo's own DevX AI engineering blog proves that debugging, log reconstruction, A/B experiment isolation, PR blame, owner routing, and CI fixing on Duolingo's existing codebase WERE substantially accelerated by AI STR Fix, refuting the claim that debugging and coordination steps cannot accelerate alongside code generation.
  - **Counterexample / Missing Test**: Duolingo's AI STR Fix (Nov 2026) automating multi-hour bug investigation, reproduction, engineer routing, and release-blocking bug fixes on existing production repositories.

## 3. Seat 1b — Bounded Counsel Rebuttal

- *(No rebuttal round executed)*

## 4. Seat 3 — Epistemic Judge Ruling

- **Final Adjudicated Claim**: 大型既有代码库团队受跨部门协作与失败调试拖累，AI 研发提效仅呈局部特征而难达公司级 10 倍产出
- **Verdict**: `agnostic` (confidence: `hypothesis`)
- **Scope Boundary**: 源于 2026-04-10 多邻国 CEO 播客口头印象（多次声明“I don't know”且管理层未系统追踪），针对需跨部门协作与维护既有大型代码库的企业研发产出判断；多邻国自身 2026-11 的 AI STR Fix 已在既有大型代码库上实现数小时调试、归因与负责人路由自动化。
- **Surviving Fatal Indictments**: IND-01
- **Verified Evidence Spans**: raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L85-L88, raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L395-L411, raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L430-L461, raw/documents/2026-11-04-ai-bug-fixing-agent.md#L45-L47
- **Agnostic Reason**: `insufficient_evidence`
- **Decisive Test**: 采集大型既有代码库团队在部署编码与排障 agent（如 AI STR Fix）前后的受控工程遥测（PR 周期、调试耗时占比、缺陷逃逸率与端到端特性吞吐量）。

### Judicial Rationale

Sustaining IND-01 (fatal) and IND-02 (scope_leak): under Laws 2 and 3, unmeasured causal generalizations grounded solely in anecdotal podcast remarks where the speaker literally answers 'I don't know' (#L399, #L432, #L449) and confirms management is not tracking AI task metrics (#L85-L87) cannot enter Truth Core. Moreover, the original sub-claim that debugging and coordination cannot accelerate alongside coding is contradicted within Duolingo's own corpus by November 2026 AI STR Fix (2026-11-04-ai-bug-fixing-agent.md#L45-L47), mandating demotion to 'agnostic' ('insufficient_evidence').
