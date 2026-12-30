---
type: debate_receipt
target_card: "conclusion/evaluation-before-interface"
verdict_status: guard
epistemic_zone: truth_core
counsel_run_id: "d29f6477-a488-4064-a138-9a81122bb7ae"
counsel_model: "gemini-4-hydrogen-tiered-high (flash)"
counsel_trace: "debates/traces/session-traces.zip#counsel--d29f6477-a488-4064-a138-9a81122bb7ae.transcript.jsonl"
prosecutor_run_id: "287061bc-69fd-4562-84aa-bbe9bdcdca1c"
prosecutor_model: "gemini-4-carbon-high (pro)"
prosecutor_trace: "debates/traces/session-traces.zip#prosecutor--287061bc-69fd-4562-84aa-bbe9bdcdca1c.transcript.jsonl"
judge_run_id: "27d2955b-352e-4f1d-8825-cd4b14b77aa0"
judge_model: "gemini-4-carbon-high (pro)"
judge_trace: "debates/traces/session-traces.zip#judge--27d2955b-352e-4f1d-8825-cd4b14b77aa0.transcript.jsonl"
updated: 2026-12-30
---

# Pro-Forum Debate Receipt — `conclusion/evaluation-before-interface`

- **Verdict Status**: `guard` (`epistemic_zone: truth_core`, `assertable: true`)
- **Seat 1 (Counsel)**: `d29f6477-a488-4064-a138-9a81122bb7ae` (`gemini-4-hydrogen-tiered-high (flash)`) — Trace: `debates/traces/session-traces.zip#counsel--d29f6477-a488-4064-a138-9a81122bb7ae.transcript.jsonl`
- **Seat 2 (Prosecutor)**: `287061bc-69fd-4562-84aa-bbe9bdcdca1c` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#prosecutor--287061bc-69fd-4562-84aa-bbe9bdcdca1c.transcript.jsonl`
- **Seat 3 (Epistemic Judge)**: `27d2955b-352e-4f1d-8825-cd4b14b77aa0` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#judge--27d2955b-352e-4f1d-8825-cd4b14b77aa0.transcript.jsonl`

## 1. Seat 1 — Counsel Brief & Entailment Map

- **Proposed Claim**: 设计 AI 交互系统时应先定义成功指标与所需数据，再反向指导界面与采集触点设计
- **Epistemic Kind**: `guard` (recommended: `guard`)
- **Proposed Scope Boundary**: 源自 Angel Ortmann Lee 2026 演讲中的工程设计准则，适用于需要通过人机交互回流评测或训练数据的 AI 系统；raw/ 中未提供“先定指标 vs 先做界面”的对照实验。
- **Falsification Condition**: 若在生产级迭代中，先完成通用界面再事后补充评估指标的对照组，在证据完备度、数据清洗成本与模型迭代收益上不劣于前置设计组，则该准则失去必要性。

### Entailment Map
1. **Clause**: 应主动从一开始定义系统成功标准、具体指标与改进所需数据，而非事后补问如何评估
   - **Span**: `raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L228-L228`
   - **Verbatim Quote**: "[23:09](https://www.youtube.com/watch?v=CDqzWpwkSls&t=1389s) Proactively think about what defines success for your AI system. Think about how you can be measuring that with concrete metrics and what data will you need to improve the system from the start."
2. **Clause**: 评估决策应反向决定交互设计，确保系统获得下一步迭代的硬证据
   - **Span**: `raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L230-L230`
   - **Verbatim Quote**: "[23:21](https://www.youtube.com/watch?v=CDqzWpwkSls&t=1401s) Those decisions will be informing the way you design that interaction such that you can ensure that you have the hard evidence for that next step. Every interaction should be helping the user to teach them how to improve the system and be a partner with the AI."
3. **Clause**: 官方笔记复述：评估设计应在界面定稿前开始并塑造交互本身
   - **Span**: `raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L185-L185`
   - **Verbatim Quote**: "Evaluation should begin before the interface is finished. Define what success means for the whole AI system, choose concrete metrics, and identify the data needed to improve it. Those requirements should shape the interaction itself. The goal is to obtain evidence for the next iteration while helping users act as partners who can guide and correct the system."

## 2. Seat 2 — Prosecutor 5-Vector Audit & Indictments

### 5-Vector Audit
- **`V1_CITATION_ENTAILMENT`**: PARTIAL DEFECT ON ORIGINAL: The exact timing constraint 'before the interface is finished' appears only in the secondary AI Engineer editorial write-up (official-notes.md#L185, flagged as secondary on #L5) using normative 'should begin', whereas the primary talk transcript (#L226-L230) advises proactively defining success metrics 'from the start' without proving pre-UI freeze necessity.
- **`V2_OMITTED_COUNTEREVIDENCE`**: DEFECT FOUND: Uncited Duolingo primary engineering posts in raw/ show successful production systems where interfaces/agents shipped BEFORE formal evaluation infrastructure existed: Duolingo's feature-flag coding agent was productionized in ~1 week and 'immediately successful' 'with no real validation' (2025-12-04-building-ai-agent-feature-flags.md#L36-L38), Duolingo's AI agent platform built eval infrastructure only AFTER agents became reusable (2026-08-04-production-ready-ai-agent-platform.md#L86-L88), Video Call with Lily added mid-call learner-led checks after observing post-launch behavior (2025-04-22-video-call-lily-ai.md#L135-L138), and even DET's +21 pp study changed guideline copy on an already-finished UI (official-notes.md#L71).
- **`V3_SCOPE_SUBJECT_INFLATION`**: FATAL TO VERIFIED: Original card inflates a conference talk's normative design principle ('should begin') into an unconditional universal requirement ('必须在界面完成前定义') with zero controlled experiment comparing upfront-eval vs iterative post-launch eval.
- **`V4_FORECAST_AS_FACT`**: CLEAN: Normative engineering design rule, no dated future projection.
- **`V5_CIRCULAR_FALSIFIER`**: ACCEPTABLE IN COUNSEL: Counsel's comparative falsifier (testing upfront vs post-interface eval instrumentation on data-cleaning cost and model-iteration gain) is testable, provided scope excludes rapid PR-gated internal prototypes.

### Indictments
- **`IND-01` [`fatal` · `V3_SCOPE_SUBJECT_INFLATION`]**: 评估口径必须在界面完成前定义，并反向决定交互收集哪些证据
  - **Span**: `raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L86-L88`
  - **Verbatim Quote**: "Once agents are reusable, the next challenge is knowing whether they are getting better or worse. This is especially important for agents that change code. It is not enough to ask whether the agent’s output sounds reasonable; we need to know whether it made the right change. That’s why we built agent eval infrastructure."
  - **Defect Proof**: Original card turns a secondary-note 'should begin' recommendation into an unconditional universal law ('必须在界面完成前定义') without comparative empirical proof, contradicted by Duolingo's own agent platform engineering sequence where formal eval infrastructure was built after reusable agents were already deployed.
  - **Counterexample / Missing Test**: Duolingo's own post-deployment eval rollout (2026-08-04-production-ready-ai-agent-platform.md#L86-L88) and DET's zero-UI-change guideline intervention (official-notes.md#L71); blocks verified status in favor of a bounded guard.
- **`IND-02` [`scope_leak` · `V2_OMITTED_COUNTEREVIDENCE`]**: Counsel proposed_claim (guard): 设计 AI 交互系统时应先定义成功指标与所需数据，再反向指导界面与采集触点设计
  - **Span**: `raw/documents/2025-12-04-building-ai-agent-feature-flags.md#L38-L38`
  - **Verbatim Quote**: "Currently PRs are generated purely through Codex and sent as is (with a friendly “apply pre-commit” comment on the PR to fix the simplest errors), but with no real validation."
  - **Defect Proof**: Both original card and Counsel omit Duolingo's own rapid internal agent workflow (#L36-L38) and Video Call mid-call eval iteration (2025-04-22-video-call-lily-ai.md#L135-L138), where shipping an initial interface/workflow first and adding validation/checks from observed production failure modes was explicitly effective.
  - **Counterexample / Missing Test**: Bound guard scope explicitly to human-in-the-loop products that depend on structured interaction telemetry as training/eval ground truth, excluding rapid human-PR-reviewed internal prototypes.

## 3. Seat 1b — Bounded Counsel Rebuttal

- *(No rebuttal round executed)*

## 4. Seat 3 — Epistemic Judge Ruling

- **Final Adjudicated Claim**: 依赖交互回流评测或训练数据的 AI 系统应在定稿界面前先定义成功指标与证据触点
- **Verdict**: `guard` (confidence: `high-inference`)
- **Scope Boundary**: 源自 Angel Ortmann Lee 2026 演讲的设计守则，适用于需靠人机交互日志沉淀评测/训练硬证据的闭环 AI 产品；不适用于人工 PR 审核兜底的内部快速原型（如多邻国无验证先上线的 feature-flag Agent 及复用后才补建评测基础设施的 Agent 平台），且 raw/ 无前置与后置定义指标的受控对照实验。
- **Surviving Fatal Indictments**: IND-01
- **Verified Evidence Spans**: raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L226-L230, raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L108-L116, raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L185-L189, raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L86-L88

### Judicial Rationale

采纳检方 IND-01（fatal）与 IND-02（scope_leak）：原卡将演讲与二次会议笔记中的规范性建议（should begin）夸大为无条件普适铁律（“必须在界面完成前定义”），缺乏前置 vs 后置评测对照实验，且多邻国自身生产级 Agent 平台（2026-08-04-production-ready-ai-agent-platform.md#L86-L88）与 feature-flag 清理 Agent（2025-12-04-building-ai-agent-feature-flags.md#L36-L38）均在工作流投产复用后才补建评测体系，DET 监考研究亦是在既有 UI 不变前提下仅改指南文案（official-notes.md#L71）。依据法则 2，禁止裁定 verified，与辩方一致裁定为限定在交互回流评测/训练闭环系统内的工程守则（guard）。
