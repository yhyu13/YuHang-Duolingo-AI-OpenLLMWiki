---
type: debate_receipt
target_card: "conclusion/separate-detection-from-policy"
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

# Pro-Forum Debate Receipt — `conclusion/separate-detection-from-policy`

- **Verdict Status**: `guard` (`epistemic_zone: truth_core`, `assertable: true`)
- **Seat 1 (Counsel)**: `d29f6477-a488-4064-a138-9a81122bb7ae` (`gemini-4-hydrogen-tiered-high (flash)`) — Trace: `debates/traces/session-traces.zip#counsel--d29f6477-a488-4064-a138-9a81122bb7ae.transcript.jsonl`
- **Seat 2 (Prosecutor)**: `287061bc-69fd-4562-84aa-bbe9bdcdca1c` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#prosecutor--287061bc-69fd-4562-84aa-bbe9bdcdca1c.transcript.jsonl`
- **Seat 3 (Epistemic Judge)**: `27d2955b-352e-4f1d-8825-cd4b14b77aa0` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#judge--27d2955b-352e-4f1d-8825-cd4b14b77aa0.transcript.jsonl`

## 1. Seat 1 — Counsel Brief & Entailment Map

- **Proposed Claim**: 当人工审核结果回流用于检测器训练或评估时，应将感知是否正确与是否违规分开记录
- **Epistemic Kind**: `guard` (recommended: `guard`)
- **Proposed Scope Boundary**: 源自 DET 耳机检测与助听器案例的交互/数据架构守则，适用于存在政策例外且审核结果回灌检测器训练/评测的系统；若审核标签绝不回流训练感知模型，合并按钮不造成训练标签污染。
- **Falsification Condition**: 若存在政策例外的系统长期将检测判定与违规处罚合并为单一布尔值并回流训练检测器，而未导致检测器假阴性上升或标签偏差，则本守则失效。

### Entailment Map
1. **Clause**: 单一是非题隐藏了“模型是否检测到类耳机物体”与“是否构成违规”两个不同问题（助听器案例）
   - **Span**: `raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L134-L134`
   - **Verbatim Quote**: "[12:37](https://www.youtube.com/watch?v=CDqzWpwkSls&t=757s) And secondly, are we applying a flag that this person had a violation for i- not correctly using headphones at this moment? Why is this important? For example, if there's somebody who has a hearing aid, that means that the model correctly predicted that there are headphones or earbuds detected."
2. **Clause**: 在合并界面下，审核员为避免误罚佩戴助听器者而选“否”，拆分为两项可避免坏信号损害模型
   - **Span**: `raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L138-L138`
   - **Verbatim Quote**: "[13:06](https://www.youtube.com/watch?v=CDqzWpwkSls&t=786s) Previously, as to not falsely accuse somebody of cheating, we would select no, but that would be a bad signal to give to our model. So breaking this up into two pieces is really important because we actually get more data and it's better quality, and we're not harming the model in the long run."
3. **Clause**: 分开记录才能同时保留正确的视觉检测反馈与公平的政策豁免结果
   - **Span**: `raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L96-L96`
   - **Verbatim Quote**: "In Lee's example, a hearing aid counts as a valid headphone-like visual detection, but wearing it should not trigger a violation. Under the combined control, a reviewer selects no to avoid penalizing the test taker. If that answer is also used as detector feedback, the system records the wrong lesson: it treats a policy exception as a detection error. Separating the decisions preserves both the detection judgment and the fair enforcement outcome."

## 2. Seat 2 — Prosecutor 5-Vector Audit & Indictments

### 5-Vector Audit
- **`V1_CITATION_ENTAILMENT`**: MINOR DEFECT ON ORIGINAL BODY (FIXED BY COUNSEL): Original card body cites official-notes.md#L94-L98 for TypeScript field names detectionCorrect and violationWarranted and links them to copy-typing-detection, whereas #L94-L98 discusses headphone/hearing-aid visual detection and those field names appear in #L100-L126 as an editorial TypeScript illustration by the AI Engineer website (flagged as secondary editorial write-up on #L5).
- **`V2_OMITTED_COUNTEREVIDENCE`**: PROPERLY BOUNDED BY COUNSEL: Original card's universal claim omitted the valid simplification branch where review outcomes are used exclusively for policy enforcement and never fed back into perceptual detector training/evaluation; Counsel explicitly incorporated this precondition into proposed_claim and scope_boundary.
- **`V3_SCOPE_SUBJECT_INFLATION`**: FATAL TO ORIGINAL UNIVERSAL CLAIM: Original card asserts an unconditional requirement ('必须分开记录') from a single qualitative DET headphone/hearing-aid UI redesign anecdote (#L128-L138) with zero quantitative before/after detector precision/recall ablation in raw/. Counsel appropriately classifies the bounded rule as status='guard'.
- **`V4_FORECAST_AS_FACT`**: CLEAN: Data-schema engineering guardrail, no dated future projection.
- **`V5_CIRCULAR_FALSIFIER`**: CLEAN IN COUNSEL: Counsel's falsifier specifically tests false-negative drift or label bias when merged boolean judgments in systems with policy exceptions are fed back into detector training; DET's retired single-CTA headphone prompt (#L128-L138) also documents the concrete anti-pattern.

### Indictments
- **`IND-01` [`fatal` · `V3_SCOPE_SUBJECT_INFLATION`]**: 检测正确与违规成立必须分开记录，否则政策例外会污染训练标签
  - **Span**: `raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L96-L96`
  - **Verbatim Quote**: "If that answer is also used as detector feedback, the system records the wrong lesson: it treats a policy exception as a detection error."
  - **Defect Proof**: Original card states an unconditional universal rule ('必须分开记录') without quantitative detector-retraining metrics in raw/, whereas the cited evidence explicitly conditions label corruption on (1) human enforcement outputs being reused as perceptual detector feedback and (2) policy exceptions diverging from perceptual object presence—blocking verified status in favor of Counsel's bounded guard.
  - **Counterexample / Missing Test**: Enforcement-only review workflows that do not feed decisions back into perceptual detector training, plus missing quantitative detector retraining ablation in raw/.
- **`IND-02` [`scope_leak` · `V1_CITATION_ENTAILMENT`]**: Original card Chain of Reasoning #2 citing official-notes.md#L94-L98 for detectionCorrect / violationWarranted and applying to copy-typing-detection
  - **Span**: `raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L5-L5`
  - **Verbatim Quote**: "> This file is the AI Engineer site's editorial write-up and slide notes for the talk, kept as a secondary source."
  - **Defect Proof**: Field names detectionCorrect and violationWarranted reside on lines #L100-L126 (outside #L94-L98) in an editorial TypeScript snippet written by AI Engineer rather than Duolingo production code, and the example concerns headphone/hearing-aid object detection rather than copy-typing keystroke detection.
  - **Counterexample / Missing Test**: Remove attribution of editorial TypeScript schema fields and copy-typing-detection from the headphone/hearing-aid evidence chain.

## 3. Seat 1b — Bounded Counsel Rebuttal

- *(No rebuttal round executed)*

## 4. Seat 3 — Epistemic Judge Ruling

- **Final Adjudicated Claim**: 当存在政策豁免且审核结果回流训练或评估感知模型时，应将感知检测真伪与违规判定分开记录
- **Verdict**: `guard` (confidence: `high-inference`)
- **Scope Boundary**: 源自 DET 视觉耳机检测与助听器医疗豁免案例（非 copy-typing 击键检测）的数据模式守则，仅适用于感知对象存在合法政策例外且人工复核标签会回流用于检测器训练或评估的系统；纯执法不回流训练的流程合并按钮不会污染模型，且 raw/ 未报告拆分前后模型精度的定量对比（official-notes 中 TypeScript 代码仅为编辑部二次示意）。
- **Surviving Fatal Indictments**: IND-01
- **Verified Evidence Spans**: raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L128-L138, raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L94-L96
- **Stricken False-Entailment Spans**: raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L94-L98

### Judicial Rationale

采纳检方 IND-01（fatal）与 IND-02（scope_leak）：原卡从单一助听器/耳机定性界面重设计案例推出无条件普适强制命题（“必须分开记录”），缺乏拆分前后检测器重训精度的定量数据，且忽略了审核结果不回灌训练感知模型时不发生训练标签污染的前提（official-notes.md#L96 显式以“If that answer is also used as detector feedback”为条件）。依据法则 2 禁止 verified，采纳辩方收敛后的架构守则（guard）；同时依据法则 1 与 IND-02 将越界引入二次编辑部 TypeScript 示意引语的 #L94-L98 收缩为精确对应助听器机制的 #L94-L96，并在边界中澄清该案例属视觉耳机检测而非 copy-typing 击键检测。
