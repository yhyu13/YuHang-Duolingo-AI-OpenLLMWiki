---
type: debate_receipt
target_card: "conclusion/human-review-is-not-discernment--refuted"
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
lineage_parent: "conclusion/human-review-is-not-discernment"
updated: 2026-12-30
---

# Pro-Forum Debate Receipt — `conclusion/human-review-is-not-discernment--refuted`

- **Verdict Status**: `refuted` (`epistemic_zone: auxiliary`, `assertable: false`)
- **Seat 1 (Counsel)**: `d29f6477-a488-4064-a138-9a81122bb7ae` (`gemini-4-hydrogen-tiered-high (flash)`) — Trace: `debates/traces/session-traces.zip#counsel--d29f6477-a488-4064-a138-9a81122bb7ae.transcript.jsonl`
- **Seat 2 (Prosecutor)**: `287061bc-69fd-4562-84aa-bbe9bdcdca1c` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#prosecutor--287061bc-69fd-4562-84aa-bbe9bdcdca1c.transcript.jsonl`
- **Seat 3 (Epistemic Judge)**: `27d2955b-352e-4f1d-8825-cd4b14b77aa0` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#judge--27d2955b-352e-4f1d-8825-cd4b14b77aa0.transcript.jsonl`
- **Split Lineage Note**: Split auxiliary (refuted) extracted during Pro-Forum adjudication of conclusion/human-review-is-not-discernment.

## 1. Seat 1 — Counsel Brief & Entailment Map

- **Proposed Claim**: 在 DET 伪造警报实验中，校准准确率超 90% 的人类审核员在旧指南下仍接受了 50% 的假警报
- **Epistemic Kind**: `empirical` (recommended: `conditional`)
- **Proposed Scope Boundary**: 限定于 DET（Duolingo English Test）远程监考实验（Study 1，N=170 个历史无作弊已认证场次），且仅测试盲态植入的伪造 copy-typing 警报与原版指南，论文明确指出样本量与警报类型受限。
- **Falsification Condition**: 若在同等盲态伪造警报实验中，未经独立证据要求修正的高校准审核员能稳定拒绝绝大多数（如 ≥90%）伪造警报，则本结论失效。

### Entailment Map
1. **Clause**: 校准准确率持续高于 90% 的审核员仍接受了 50% 的伪造警报
   - **Span**: `raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L78-L78`
   - **Verbatim Quote**: "[6:23](https://www.youtube.com/watch?v=CDqzWpwkSls&t=383s) So we found that despite the fact that our human reviewers are consistently scoring above 90% on their accuracy calibration metrics, they actually accepted 50% of these fake signals, meaning they were falsely accusing people of cheating half the, half the time."
2. **Clause**: 实验抽样限定：每项研究随机抽取 N=170 个无 copy-typing 信号且未发现作弊的已认证场次
   - **Span**: `raw/papers/2025-when-machines-mislead.md#L18-L18`
   - **Verbatim Quote**: "- Each study randomly selected N = 170 test sessions that met three conditions: no copy-typing signal was triggered, no misconduct was identified by proctors (all test takers had received certified scores), and the sessions had not been escalated to secondary review. Different sessions were sampled for the two studies."
3. **Clause**: 论文报告 Study 1 模型隐含伪造警报拒绝率为 50%（不同国籍考生之间亦存在差异）
   - **Span**: `raw/papers/2025-when-machines-mislead.md#L20-L20`
   - **Verbatim Quote**: "- Results: model-implied percentage of proctors rejecting fake copy-typing signals was 50% in Study 1 and 71% in Study 2; the estimated effect of the revision is β1 = 0.880 (p = .001) on the log-odds scale."
4. **Clause**: 论文明确边界限制：样本量、信号类型与伪造 copy-typing 警报范围有限
   - **Span**: `raw/papers/2025-when-machines-mislead.md#L23-L23`
   - **Verbatim Quote**: "Scope is limited in sample size, signal type, and fake copy-typing signals; other alert types may pose different challenges."

## 2. Seat 2 — Prosecutor 5-Vector Audit & Indictments

### 5-Vector Audit
- **`V1_CITATION_ENTAILMENT`**: VALID FOR BOUNDED STUDY 1 DATA, NOT UNIVERSAL CLAIM: Cited spans (#L78-L82, 2025-when-machines-mislead.md#L10-L12, official-notes.md#L54-L56) entail the experimental DET Study 1 result (calibration >90% proctors accepted 50% of fabricated copy-typing alerts across N=170 clean sessions), which Counsel accurately anchors.
- **`V2_OMITTED_COUNTEREVIDENCE`**: DEFECT FOUND: Both original card and Counsel omit two critical mechanisms in raw/papers/2025-when-machines-mislead.md: (1) #L16 reveals that the Study 1 ('original') guidelines explicitly listed 'irregular typing patterns' as a valid criterion—meaning proctors upholding a fake copy-typing alert (which signals anomalous keystroke patterns) were partly following an ill-specified rubric rather than purely exhibiting 'lack of evidence requirements / thoughtless rubber-stamping', and even AFTER independent video evidence was required in Study 2, 29% of fake signals were STILL accepted (#L10, #L20); (2) #L22 reveals the 50% Study 1 rate is a model-implied aggregate masking severe test-taker nationality heterogeneity (Chinese test takers had significantly lower fake-alert rejection than Western test takers, β = −2.230, p < .001), contradicting uniform blind coin-flipping.
- **`V3_SCOPE_SUBJECT_INFLATION`**: FATAL TO ORIGINAL UNIVERSAL CLAIM: Original card generalizes a single alert type (fabricated copy-typing, N=170 historical sessions) into a universal claim about human-in-the-loop review ('把人类放进审批环不等于获得独立判断；缺少证据要求时专家也会盖章式通过'), despite the paper's explicit limitation (#L23: 'Scope is limited in sample size, signal type, and fake copy-typing signals') and official-notes.md#L54 warning it is not the production false-accusation rate. Counsel properly narrows proposed_claim to the DET Study 1 empirical result.
- **`V4_FORECAST_AS_FACT`**: CLEAN: Historical 2025 experiment, zero future projection.
- **`V5_CIRCULAR_FALSIFIER`**: SPLIT CANDIDATE NOTE: Original card negates the naive human-in-the-loop assumption ('calibrated human reviewers reliably catch false AI alerts without explicit corroborating-evidence rules'), which was empirically falsified in DET Study 1 (50% fake-alert acceptance) and could optionally be preserved as an Auxiliary refuted dead-end while keeping Counsel's bounded Study 1 conditional finding.

### Indictments
- **`IND-01` [`fatal` · `V3_SCOPE_SUBJECT_INFLATION`]**: 把人类放进审批环不等于获得独立判断；缺少证据要求时专家也会盖章式通过
  - **Span**: `raw/papers/2025-when-machines-mislead.md#L23-L23`
  - **Verbatim Quote**: "Scope is limited in sample size, signal type, and fake copy-typing signals; other alert types may pose different challenges."
  - **Defect Proof**: Original card extrapolates one covert experiment on a single non-visual keystroke alert type (N=170 sessions) into an unqualified cross-domain statement about human-in-the-loop review, exceeding the paper's explicit scope limitation.
  - **Counterexample / Missing Test**: Restricted to DET Study 1 fabricated copy-typing alerts (supporting Counsel's conditional narrowing over verified universal status).
- **`IND-02` [`scope_leak` · `V2_OMITTED_COUNTEREVIDENCE`]**: Counsel proposed_claim & scope_boundary: 在 DET 伪造警报实验中，校准准确率超 90% 的人类审核员在旧指南下仍接受了 50% 的假警报
  - **Span**: `raw/papers/2025-when-machines-mislead.md#L16-L16`
  - **Verbatim Quote**: "- On March 28, 2025, the guidelines were revised to remove “irregular typing patterns” as a criterion, add “presence of an external resource,” and instruct proctors not to apply a copy-typing flag unless suspicious behaviors were observed in the video evidence."
  - **Defect Proof**: Old Study 1 guidelines explicitly included 'irregular typing patterns' as a criterion (which proctors cannot refute from video alone when presented an AI keystroke-anomaly alert), confounding pure automation-bias 'rubber-stamping' with compliance with the old rubric; moreover, 29% of fake signals were still accepted in Study 2 even after independent video evidence was required (#L20).
  - **Counterexample / Missing Test**: Include in scope_boundary that Study 1 guidelines explicitly listed 'irregular typing patterns' as a criterion and that 50% is a model-implied rate with strong test-taker nationality disparity.
- **`IND-03` [`scope_leak` · `V2_OMITTED_COUNTEREVIDENCE`]**: Counsel entailment_map[2] parenthetical '(不同国籍考生之间亦存在差异)' omitted from proposed_claim, scope_boundary, and cited quotes
  - **Span**: `raw/papers/2025-when-machines-mislead.md#L22-L22`
  - **Verbatim Quote**: "- Nationality: in Study 1, Chinese test takers were significantly less likely than Western test takers to reject fake signals (β = −2.230, p < .001); Indian test takers were marginally lower (p = .088)."
  - **Defect Proof**: The 50% rejection rate was a model-implied aggregate masking large demographic differences (β = −2.230, p < .001 for Chinese vs Western test takers), refuting the talk's simplified 'coin-flip without a second thought' interpretation (#L80) and requiring explicit scope disclosure.
  - **Counterexample / Missing Test**: Cite #L22 and record nationality heterogeneity and model-implied estimation in scope_boundary.

## 3. Seat 1b — Bounded Counsel Rebuttal

- *(No rebuttal round executed)*

## 4. Seat 3 — Epistemic Judge Ruling

- **Final Adjudicated Claim**: DET 盲测实验中，校准超 90% 的监考员在含异常打字旧指南下模型隐含接受了 50% 伪造警报
- **Verdict**: `conditional` (confidence: `fact`)
- **Scope Boundary**: 严格限定于 DET 2025 Study 1（N=170 个历史无作弊已认证场次、盲态植入单一伪造 copy-typing 信号）：（1）50% 为模型隐含估计值而非生产环境误判率，且存在强烈考生国籍异质性（中国籍考生假警报拒绝率显著低于西方考生，β=-2.230, p<.001，#L22）；（2）旧版指南将“异常打字模式”列为判据（#L16），监考员仅看视频难以证伪 AI 击键警报，混杂了规则遵从与自动化偏见，且改指南后 Study 2 仍有 29% 假警报被接受（#L20）；（3）论文声明样本量与信号类型受限（#L23）。
- **Surviving Fatal Indictments**: IND-01
- **Verified Evidence Spans**: raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L78-L82, raw/papers/2025-when-machines-mislead.md#L10-L10, raw/papers/2025-when-machines-mislead.md#L15-L23, raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L54-L56
- **Stricken False-Entailment Spans**: raw/papers/2025-when-machines-mislead.md#L10-L12

### Judicial Rationale

采纳检方 IND-01（fatal）及 IND-02、IND-03（scope_leak）：原卡将单一样本（N=170）、单一非视觉击键警报的盲测结果无条件外推为一切审批环的普适定律，超出论文 #L23 的显式范围限制，依律 2 禁止 verified。同时，Study 1 实测数据确凿（confidence: fact），故收敛为受控边界下的 conditional 经验结论，并在边界中完整披露旧指南包含“异常打字模式”条目（#L16）、考生国籍显著差异（中国籍 vs 西方 β=-2.230, p<.001，#L22）及 Study 2 残余 29% 误接受率（#L20）。依律 1 将含空行与标题行的 #L10-L12 修正为精确摘要行 #L10-L10 与实证要点 #L15-L23；并依律 4 将被该实验直接证伪的“高校准人工复核无需独立佐证规则即可可靠拦截假警报”朴素假设归档至辅助账本（refuted）。
