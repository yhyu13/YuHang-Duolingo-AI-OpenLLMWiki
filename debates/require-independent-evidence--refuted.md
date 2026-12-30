---
type: debate_receipt
target_card: "conclusion/require-independent-evidence--refuted"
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
lineage_parent: "conclusion/require-independent-evidence"
updated: 2026-12-30
---

# Pro-Forum Debate Receipt — `conclusion/require-independent-evidence--refuted`

- **Verdict Status**: `refuted` (`epistemic_zone: auxiliary`, `assertable: false`)
- **Seat 1 (Counsel)**: `d29f6477-a488-4064-a138-9a81122bb7ae` (`gemini-4-hydrogen-tiered-high (flash)`) — Trace: `debates/traces/session-traces.zip#counsel--d29f6477-a488-4064-a138-9a81122bb7ae.transcript.jsonl`
- **Seat 2 (Prosecutor)**: `287061bc-69fd-4562-84aa-bbe9bdcdca1c` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#prosecutor--287061bc-69fd-4562-84aa-bbe9bdcdca1c.transcript.jsonl`
- **Seat 3 (Epistemic Judge)**: `27d2955b-352e-4f1d-8825-cd4b14b77aa0` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#judge--27d2955b-352e-4f1d-8825-cd4b14b77aa0.transcript.jsonl`
- **Split Lineage Note**: Split auxiliary (refuted) extracted during Pro-Forum adjudication of conclusion/require-independent-evidence.

## 1. Seat 1 — Counsel Brief & Entailment Map

- **Proposed Claim**: 在 DET 顺序研究中，改用要求独立视频证据的指南后，伪造 copy-typing 警报拒绝率由 50% 升至 71%
- **Epistemic Kind**: `empirical` (recommended: `conditional`)
- **Proposed Scope Boundary**: 限定于 DET 顺序准实验对照（Study 1: 2025-01-30~02-13；Study 2: 2025-07-15~07-31，各 N=170），模型与 UI 未变仅修改指南；论文指出跨月非随机抽样存在混杂可能，且真实警报拒绝率同步由 9% 升至 13%。
- **Falsification Condition**: 若同步随机分组的前瞻实验显示，将 AI 信号界定为初报并要求独立证据不能在统计上显著提升伪造警报拒绝率，则本结论失效。

### Entailment Map
1. **Clause**: 2025-03-28 指南修订要求仅在视频中观察到可疑行为时才可保留 copy-typing 标记
   - **Span**: `raw/papers/2025-when-machines-mislead.md#L16-L16`
   - **Verbatim Quote**: "- On March 28, 2025, the guidelines were revised to remove “irregular typing patterns” as a criterion, add “presence of an external resource,” and instruct proctors not to apply a copy-typing flag unless suspicious behaviors were observed in the video evidence."
2. **Clause**: 伪造警报拒绝率从 50% 升至 71%（p=.001），同时真实警报拒绝率从 9% 升至 13%（p=.003）
   - **Span**: `raw/papers/2025-when-machines-mislead.md#L20-L21`
   - **Verbatim Quote**: "- Results: model-implied percentage of proctors rejecting fake copy-typing signals was 50% in Study 1 and 71% in Study 2; the estimated effect of the revision is β1 = 0.880 (p = .001) on the log-odds scale. - Results: rejection of genuine copy-typing signals was 9% (Study 1) → 13% (Study 2); a small but statistically significant increase (p = .003)."
3. **Clause**: 论文自我限定：两项研究使用不同场次且相隔数月，难以将差异完全归因于指南修订
   - **Span**: `raw/papers/2025-when-machines-mislead.md#L23-L23`
   - **Verbatim Quote**: "- Limitations (from paper): the two studies were conducted on different sets of test sessions and several months apart; unobserved differences in session characteristics or other contextual changes may have contributed to the observed effects, making it difficult to attribute differences solely to the revised guidelines."
4. **Clause**: 改进仅修改了文字指南，未改动底层模型或交互界面
   - **Span**: `raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L71-L71`
   - **Verbatim Quote**: "**The team changed the instructions, not the model or the UI.** A copy change made the reviewer's responsibility and evidentiary standard explicit. The result illustrates why adding human oversight is incomplete unless the system also specifies what the human must independently establish."

## 2. Seat 2 — Prosecutor 5-Vector Audit & Indictments

### 5-Vector Audit
- **`V1_CITATION_ENTAILMENT`**: BUNDLED INTERVENTION NUANCE: Talk transcript (#L90) describes 'preliminary alert' + 'independent evidence in video', whereas the peer-reviewed paper abstract/notes (2025-when-machines-mislead.md#L16) show the March 28, 2025 revision bundled THREE edits together: removing 'irregular typing patterns' as a criterion, adding 'presence of an external resource', and requiring suspicious behaviors in video evidence—so 'demoting AI alert to preliminary' was never isolated independently.
- **`V2_OMITTED_COUNTEREVIDENCE`**: MAJOR OMISSION IN BOTH ORIGINAL AND COUNSEL: Both completely omit raw/papers/2025-when-machines-mislead.md#L22, which reports that between-study fake-signal rejection did NOT increase significantly for Western test takers (p = .104) OR Indian test takers (p = .303)—the entire statistically significant between-study increase (p = .001) was concentrated in Chinese test takers (who had a severely depressed Study 1 baseline β = −2.230, p < .001), while Indian test takers remained significantly lower than Western in Study 2 (p = .029)! Counsel also omits the statistically significant rise in rejecting genuine cheating signals (9% -> 13%, p = .003, #L21) from proposed_claim itself.
- **`V3_SCOPE_SUBJECT_INFLATION`**: FATAL TO ORIGINAL CAUSAL CLAIM: Original card states a general causal rule ('把 AI 警报降为初报并要求独立证据，可显著提高伪造警报拒绝率'), whereas the paper (#L23) explicitly warns that Study 1 (Jan–Feb 2025) and Study 2 (Jul 2025) used different non-randomized session batches 5 months apart, 'making it difficult to attribute differences solely to the revised guidelines'. Counsel properly narrows to the DET sequential quasi-experiment.
- **`V4_FORECAST_AS_FACT`**: CLEAN: Historical 2025 sequential study, no future forecast.
- **`V5_CIRCULAR_FALSIFIER`**: CLEAN: Prospective randomized controlled trial falsifier is sharp, non-circular, and directly addresses the sequential-study confound.

### Indictments
- **`IND-01` [`fatal` · `V3_SCOPE_SUBJECT_INFLATION`]**: 把 AI 警报降为初报并要求独立证据，可显著提高伪造警报拒绝率
  - **Span**: `raw/papers/2025-when-machines-mislead.md#L23-L23`
  - **Verbatim Quote**: "- Limitations (from paper): the two studies were conducted on different sets of test sessions and several months apart; unobserved differences in session characteristics or other contextual changes may have contributed to the observed effects, making it difficult to attribute differences solely to the revised guidelines."
  - **Defect Proof**: Original card states an unconfounded general causal effect, exceeding the paper's sequential non-randomized design (5 months apart, N=170 per wave, single copy-typing signal, bundled removal of 'irregular typing patterns' #L16) and explicit causal-attribution disclaimer.
  - **Counterexample / Missing Test**: Missing simultaneous randomized controlled trial isolating evidence-framing from criterion removal across alert types (blocks verified status).
- **`IND-02` [`scope_leak` · `V2_OMITTED_COUNTEREVIDENCE`]**: Counsel proposed_claim & scope_boundary: 在 DET 顺序研究中，改用要求独立视频证据的指南后，伪造 copy-typing 警报拒绝率由 50% 升至 71%
  - **Span**: `raw/papers/2025-when-machines-mislead.md#L22-L22`
  - **Verbatim Quote**: "Between-study rejection rates increased significantly for Chinese test takers (p = .001), but not significantly for Western (p = .104) or Indian (p = .303) test takers."
  - **Defect Proof**: Both original card and Counsel completely omit #L22: between Study 1 and Study 2, fake-signal rejection failed to show a statistically significant increase for Western (p = .104) or Indian (p = .303) test takers, with the aggregate 50%->71% jump driven by Chinese test takers (p = .001) while Indian test takers remained significantly lower than Western in Study 2 (p = .029), alongside a significant 9%->13% (p = .003) increase in rejecting genuine alerts (#L21).
  - **Counterexample / Missing Test**: Non-significant subgroup changes for Western (p = .104) and Indian (p = .303) test takers (#L22) and genuine-alert rejection penalty (#L21) must be explicitly bounded in the claim/scope.

## 3. Seat 1b — Bounded Counsel Rebuttal

- *(No rebuttal round executed)*

## 4. Seat 3 — Epistemic Judge Ruling

- **Final Adjudicated Claim**: DET 顺序准实验中修订指南要求视频佐证后总体假警报拒绝率升至 71%，伴真警报拒率升至 13%
- **Verdict**: `conditional` (confidence: `fact`)
- **Scope Boundary**: 限定于 DET 2025 跨月非随机顺序对比（Study 1: 01-30~02-13 与 Study 2: 07-15~07-31，各 N=170，仅测伪造 copy-typing 信号，模型与 UI 未变）：（1）2025-03-28 修订同时捆绑删除“异常打字模式”、新增“外部资料”与要求视频可疑行为三项改动（#L16）；（2）跨期假警报拒绝率提升仅在中国籍考生子群显著（p=.001），西方（p=.104）与印度籍考生（p=.303）均不显著且 Study 2 印度籍仍显著低于西方（p=.029，#L22）；（3）真实警报拒绝率同步由 9% 显著升至 13%（p=.003，#L21），论文声明跨月样本差异使效应难以完全归因于指南（#L23）。
- **Surviving Fatal Indictments**: IND-01
- **Verified Evidence Spans**: raw/papers/2025-when-machines-mislead.md#L15-L23, raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L88-L96, raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L69-L71

### Judicial Rationale

采纳检方 IND-01（fatal）与 IND-02（scope_leak）：原卡作出了无混杂的一般因果断言，忽略了论文 #L16（三项规则捆绑修订）与 #L23（相隔数月、不同场次的非随机准实验，难以完全归因于指南）的限制，依律 2 禁止 verified。更严重的是，原卡与辩方均遗漏了论文 #L22 的关键子群统计反例：西方考生（p=.104）与印度籍考生（p=.303）的跨期伪造警报拒绝率提升均不显著（总体 50%→71% 主要由基线极低的中国籍考生子群 p=.001 驱动，且 Study 2 印度籍仍显著偏低 p=.029），同时辩方在主命题中省去了真警报拒绝率由 9% 显著升至 13%（p=.003，#L21）的代价。故将主卡裁定为严格限定在 DET 顺序准实验总体结果与代价并列的 conditional 事实结论，并依律 4 将被 #L21-L22 证伪的“跨全考生子群普适显著提升且无真警报漏判代价”过度概括分拆至辅助账本标为 refuted。
