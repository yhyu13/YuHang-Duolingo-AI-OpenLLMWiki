---
type: debate_receipt
target_card: "conclusion/capture-post-approval-diff"
verdict_status: guard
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

# Pro-Forum Debate Receipt — `conclusion/capture-post-approval-diff`

- **Verdict Status**: `guard` (`epistemic_zone: truth_core`, `assertable: true`)
- **Seat 1 (Counsel)**: `aa69941f-d2eb-4dfc-8a3f-7c06a5a05318` (`gemini-4-hydrogen-tiered-high (flash)`) — Trace: `debates/traces/session-traces.zip#counsel--aa69941f-d2eb-4dfc-8a3f-7c06a5a05318.transcript.jsonl`
- **Seat 2 (Prosecutor)**: `efcc2cfa-1a5a-4ae3-8bd0-0980ab60e0fb` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#prosecutor--efcc2cfa-1a5a-4ae3-8bd0-0980ab60e0fb.transcript.jsonl`
- **Seat 3 (Epistemic Judge)**: `12711e6e-76ae-47da-b946-82a61031c263` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#judge--12711e6e-76ae-47da-b946-82a61031c263.transcript.jsonl`

## 1. Seat 1 — Counsel Brief & Entailment Map

- **Proposed Claim**: 将交互日志用于评估或训练时，应捕获用户批准后的修改 diff，避免假阳性信号污染数据集
- **Epistemic Kind**: `guard` (recommended: `guard`)
- **Proposed Scope Boundary**: 适用于将人机交互遥测（批准/拒绝）作为模型评估或训练反馈标签、且允许用户事后修改或删除已批准输出的系统（源自 Angel Ortmann Lee 2026 AI Engineer 演讲交互设计原则）；不适用于用户无法二次编辑的输出场景。
- **Falsification Condition**: 在允许用户批准后手动修改或删除的系统中，仅记录二元批准事件且不记录后续 diff 仍能准确区分“模型完全正确”与“用户批准后返工修复”，且不污染下游评估/训练集。

### Entailment Map
1. **Clause**: 许多系统只记录“是/否”批准而未捕获 diff，导致用户点“是”后又手动修改或全部删改的情况被漏记
   - **Span**: `raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L216-L216`
   - **Verbatim Quote**: "However, a lot of systems don't really capture that diff, and the model falls short because what you get on that decision is a yes or no, and the human clicked yes, then manually went in and changed something or erased it completely."
2. **Clause**: 若不捕获该 diff，模型不足或完全错误的结果会被记为正向信号从而污染数据集
   - **Span**: `raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L218-L218`
   - **Verbatim Quote**: "If you don't capture that diff, which could be something f- the A- the AI falling short or maybe completely being wrong, you actually capture a false signal that then can pollute your data sets."
3. **Clause**: 官方演讲整理重申必须捕获 AI 提案与用户保留内容之间的 diff，否则批准后修复会作为假阳性强化错误行为
   - **Span**: `raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L177-L177`
   - **Verbatim Quote**: "Consider the sequence Lee highlights: a user accepts an output, then manually changes it or deletes it. If logging stops at acceptance, the system records success while losing the correction that would explain the failure. **Capture the diff between what the AI proposed and what the user kept.** Otherwise, approval followed by repair can enter the dataset as a false positive and reinforce the very behavior the user corrected."

## 2. Seat 2 — Prosecutor 5-Vector Audit & Indictments

### 5-Vector Audit
- **`V1_CITATION_ENTAILMENT`**: 2026-07-08-build-ai-systems-for-discernment-not-approval.md#L212-L220 and official notes #L175-L179 entail Angel Ortmann Lee's telemetry design principle: when interaction signals feed evals or training, logging only binary approval misses subsequent manual edits/deletions and can introduce false-positive training signals.
- **`V2_OMITTED_COUNTEREVIDENCE`**: Original card body asserts '用户先批准、随后手动修改或删除，是模型失败的直接证据' (direct proof of model failure). Raw sources contradict this rigid equivalence: Lee explicitly hedges ('probably signifies something bad', #L214; 'could be something... falling short', #L218), notes developer edits often capture 'stylistic preferences' (#L186), and the official notes (#L201) highlight policy exceptions (e.g., a hearing aid triggering a valid headphone-like alert) where an override does NOT mean the perceptual detection failed.
- **`V3_SCOPE_SUBJECT_INFLATION`**: While Lee's talk includes a controlled empirical experiment on DET proctor guidelines (50% -> 71% fake-alert rejection, #L74-L96), her 'capture post-approval diff' point (#L212-L220) is presented as a qualitative design principle with zero empirical dataset-pollution measurements or downstream model training ablations. Counsel's recommended_status='guard' (rather than 'verified') properly reflects a design guardrail, provided non-error user edits (style/policy exceptions) are accounted for.
- **`V4_FORECAST_AS_FACT`**: Clean: framed as an engineering telemetry design guardrail for interactive AI systems with editable outputs.
- **`V5_CIRCULAR_FALSIFIER`**: Counsel's falsification_condition is tautological: it requires a system logging ONLY a binary approval bit (and zero post-approval diff) to distinguish 'no post-approval edit' from 'post-approval repair'—which is information-theoretically impossible from a single bit. A testable falsifier must instead test empirical downstream impact (e.g., whether post-approval edit rates are too low or too confounded by stylistic edits to measurably improve eval/model quality over explicit touchpoint feedback).

### Indictments
- **`IND-01` [`fatal` · `V2_OMITTED_COUNTEREVIDENCE`]**: Original card claim statement: '用户先批准、随后手动修改或删除，是模型失败的直接证据' (and unbenchmarked elevation to universal empirical fact)
  - **Span**: `raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L201-L201`
  - **Verbatim Quote**: "- A hearing aid can correctly trigger a headphone-like detection without warranting a violation. A single yes-or-no review can turn that policy exception into a bad training label."
  - **Defect Proof**: Post-approval edits or human overrides are not unconditionally direct proof of model failure: raw/ explicitly shows overrides and edits can arise from valid policy exceptions on accurate detections (#L201) or user 'stylistic preferences' (2026-07-08-build-ai-systems-for-discernment-not-approval.md#L186), and Lee presents post-approval diff logging as a qualitative design principle without empirical dataset-corruption metrics. This forbids 'verified' status and requires scoping as a telemetry 'guard' that distinguishes defect repairs from stylistic/policy edits.
  - **Counterexample / Missing Test**: Post-approval user edits driven by personal coding/writing style preferences or downstream context changes where the initial AI proposal was functionally valid, plus an ablation comparing models trained with vs without post-approval diff filtering.
- **`IND-02` [`scope_leak` · `V5_CIRCULAR_FALSIFIER`]**: Counsel falsification_condition: '在允许用户批准后手动修改或删除的系统中，仅记录二元批准事件且不记录后续 diff 仍能准确区分“模型完全正确”与“用户批准后返工修复”，且不污染下游评估/训练集。'
  - **Span**: `raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L218-L218`
  - **Verbatim Quote**: "If you don't capture that diff, which could be something f- the A- the AI falling short or maybe completely being wrong, you actually capture a false signal that then can pollute your data sets."
  - **Defect Proof**: Demanding that a binary approval flag alone separate two post-approval sub-cases without observing any post-approval signal is mathematically tautological (0 bits of post-approval information). A non-circular falsification condition should test whether omitting raw content diffs fails to degrade downstream eval/training accuracy because either post-approval rewrite rates are negligible or lightweight explicit touchpoint feedback (#L244-L246) / final outcome checks already filter false approvals.
  - **Counterexample / Missing Test**: Empirical comparison of training label precision and downstream model performance using binary approval + final CI/outcome pass vs full post-approval text diff capture.

## 3. Seat 1b — Bounded Counsel Rebuttal

- *(No rebuttal round executed)*

## 4. Seat 3 — Epistemic Judge Ruling

- **Final Adjudicated Claim**: 用交互反馈构建评估或训练集时，应捕获用户批准后的修改 diff，防假阳性标签污染数据
- **Verdict**: `guard` (confidence: `high-inference`)
- **Scope Boundary**: 适用于允许用户在点击批准/接受后继续手动修改或删除 AI 输出、并将交互事件用作模型评估或训练反馈标签的系统（源自多邻国 Angel Ortmann Lee 演讲设计原则）；使用时须结合上下文区分模型缺陷修复与用户个人风格偏好或策略豁免（如助听器触发耳机检测），不可将事后编辑一律视为模型感知失败。
- **Surviving Fatal Indictments**: IND-01
- **Verified Evidence Spans**: raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L184-L186, raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L212-L220, raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L175-L179, raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L201-L201

### Judicial Rationale

Sustaining IND-01 (fatal) and IND-02 (scope_leak): under Law 2, post-approval edits or overrides are not unconditionally direct proof of model failure because raw/ explicitly documents valid policy exceptions (#L201, hearing aid vs headphone detection) and developer stylistic preferences (#L186), and the talk offers a qualitative telemetry design principle without dataset-corruption ablation metrics. Ruled 'guard' (confidence='high-inference') with explicit disambiguation of stylistic/policy edits and a non-circular empirical ablation falsifier replacing Counsel's tautological 1-bit condition.
