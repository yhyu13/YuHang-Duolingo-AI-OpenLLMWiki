---
type: debate_receipt
target_card: "conclusion/friction-matched-to-stakes"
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

# Pro-Forum Debate Receipt — `conclusion/friction-matched-to-stakes`

- **Verdict Status**: `guard` (`epistemic_zone: truth_core`, `assertable: true`)
- **Seat 1 (Counsel)**: `d29f6477-a488-4064-a138-9a81122bb7ae` (`gemini-4-hydrogen-tiered-high (flash)`) — Trace: `debates/traces/session-traces.zip#counsel--d29f6477-a488-4064-a138-9a81122bb7ae.transcript.jsonl`
- **Seat 2 (Prosecutor)**: `287061bc-69fd-4562-84aa-bbe9bdcdca1c` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#prosecutor--287061bc-69fd-4562-84aa-bbe9bdcdca1c.transcript.jsonl`
- **Seat 3 (Epistemic Judge)**: `27d2955b-352e-4f1d-8825-cd4b14b77aa0` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#judge--27d2955b-352e-4f1d-8825-cd4b14b77aa0.transcript.jsonl`

## 1. Seat 1 — Counsel Brief & Entailment Map

- **Proposed Claim**: 交互设计应按决策风险匹配摩擦：高风险场景设结构化复核闸门，低监督闲聊保持顺畅
- **Epistemic Kind**: `guard` (recommended: `guard`)
- **Proposed Scope Boundary**: 源自 Angel Ortmann Lee 2026 演讲中的交互设计原则，对比 DET 高风险考试审核与低监督闲聊 AI；raw/ 中未包含跨风险等级的摩擦强度定量 A/B 实验。
- **Falsification Condition**: 若在多类风险场景的对照实验中，统一高摩擦或统一零摩擦均能同时优于按风险分层配置，则该设计原则失效。

### Entailment Map
1. **Clause**: 在高风险环节需刻意加入摩擦以促成慢思考，即让摩擦与风险相匹配
   - **Span**: `raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L200-L200`
   - **Verbatim Quote**: "[20:05](https://www.youtube.com/watch?v=CDqzWpwkSls&t=1205s) Lastly, for sustained attention, you want to build in friction exactly where the stakes are high. If you want the person to slow down and think deliberately, friction is your friend, which leads us to the next principle, to match the friction to the stakes."
2. **Clause**: 高风险决策需要结构化复核闸门防止退化为橡皮图章
   - **Span**: `raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L204-L204`
   - **Verbatim Quote**: "[20:33](https://www.youtube.com/watch?v=CDqzWpwkSls&t=1233s) This means that we want to be adding review gates that are well structured and friction so they can slow down and think about these things so that they can never become a rubber stamp."
3. **Clause**: 低监督、以愉悦体验为主的闲聊系统应尽量无摩擦和无缝
   - **Span**: `raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L208-L208`
   - **Verbatim Quote**: "[21:02](https://www.youtube.com/watch?v=CDqzWpwkSls&t=1262s) For systems where you have low oversight, for example, something delightful where you're just chatting with an AI, you want to make sure that it's relatively frictionless. Your design has to optimize for a happy, someone who's happy with that output and doesn't really feel like there's a lot of stopping points or scenarios where it's kind of difficult to"

## 2. Seat 2 — Prosecutor 5-Vector Audit & Indictments

### 5-Vector Audit
- **`V1_CITATION_ENTAILMENT`**: PARTIAL GAP: Cited talk passages (#L200-L210, #L240-L242) advocate UI friction and review gates, whereas the talk's sole empirical study (DET proctoring) achieved its effect via a guideline copy update without modifying the UI at all (official-notes.md#L71), and no empirical data on low-stakes chat friction is cited.
- **`V2_OMITTED_COUNTEREVIDENCE`**: DEFECT FOUND: Both original card and Counsel omit two critical counter-facts in the same raw corpus: (1) high-frequency unstructured friction in coding agents (pinging yes/no on every file or function change) ALSO causes rubber-stamping via habituation/alert fatigue (2026-07-08-build-ai-systems-for-discernment-not-approval.md#L166-L168); and (2) stricter evidentiary gates in high-stakes DET proctoring significantly increased rejection of GENUINE cheating alerts from 9% to 13% (p=.003, 2025-when-machines-mislead.md#L10, #L21), imposing a false-negative security cost rather than purely improving decision quality.
- **`V3_SCOPE_SUBJECT_INFLATION`**: FATAL TO VERIFIED: Original card frames 'match friction to stakes' as a general cross-domain law without any multi-tier friction A/B experiment; Counsel appropriately classifies it as status='guard', though needing the anti-habituation and false-negative caveats.
- **`V4_FORECAST_AS_FACT`**: CLEAN: Normative interaction-design principle, not a future forecast.
- **`V5_CIRCULAR_FALSIFIER`**: STRAWMAN FALSIFIER: Both original card and Counsel require a single uniform friction level (uniform high or uniform zero) to simultaneously outperform risk-stratified friction across ALL tasks and both accuracy and UX metrics—an asymmetrically extreme bar that shields high-stakes friction gates from falsification when alert fatigue or false-negative regressions exceed false-positive gains.

### Indictments
- **`IND-01` [`fatal` · `V3_SCOPE_SUBJECT_INFLATION`]**: 摩擦不是越多越好，应与决策风险和任务所需推理相匹配
  - **Span**: `raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L71-L71`
  - **Verbatim Quote**: "**The team changed the instructions, not the model or the UI.** A copy change made the reviewer's responsibility and evidentiary standard explicit."
  - **Defect Proof**: No UI friction gate or multi-stakes friction A/B experiment was executed in raw/—even the DET experiment left the UI unchanged—blocking verified status and restricting the card to a design guard.
  - **Counterexample / Missing Test**: Missing controlled A/B comparison varying UI friction intensity across high- and low-stakes tasks.
- **`IND-02` [`scope_leak` · `V2_OMITTED_COUNTEREVIDENCE`]**: Counsel proposed_claim (guard): 交互设计应按决策风险匹配摩擦：高风险场景设结构化复核闸门，低监督闲聊保持顺畅
  - **Span**: `raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L166-L168`
  - **Verbatim Quote**: "[16:18](https://www.youtube.com/watch?v=CDqzWpwkSls&t=978s) Another approach is that it will ping you a notification every single time it's changing some sort of file or function, and you have to keep clicking yes, yes, yes just so that you can get to the result.  [16:30](https://www.youtube.com/watch?v=CDqzWpwkSls&t=990s) Either way, in both of these cases, you're just becoming a rubber stamp."
  - **Defect Proof**: Simply adding friction in consequential engineering/review tasks degrades into rubber-stamping when friction takes the form of repetitive per-action approval prompts; furthermore, DET's stricter review criterion increased rejection of genuine cheating signals from 9% to 13% (p=.003, raw/papers/2025-when-machines-mislead.md#L21-L21). Both bounds are omitted from Counsel's claim and scope_boundary.
  - **Counterexample / Missing Test**: Repetitive per-edit coding-agent prompts (#L166-L168) and +4 pp genuine-alert rejection tradeoff (2025-when-machines-mislead.md#L21); narrow guard to low-frequency investigative checkpoints and tighten falsifier to test whether added high-stakes gates induce alert fatigue or net decision-utility loss.

## 3. Seat 1b — Bounded Counsel Rebuttal

- *(No rebuttal round executed)*

## 4. Seat 3 — Epistemic Judge Ruling

- **Final Adjudicated Claim**: 交互设计应按决策风险配置低频结构化复核闸门，避免高频弹窗疲劳并在低监督闲聊保持顺畅
- **Verdict**: `guard` (confidence: `high-inference`)
- **Scope Boundary**: 源自 Angel Ortmann Lee 2026 演讲的交互设计守则；raw/ 未包含跨风险等级 UI 摩擦强度的受控 A/B 实验（DET 实验未改动 UI 仅改文字指南），高风险复核严禁采用逐文件/逐函数高频确认弹窗（同样诱发橡皮图章，#L166-L168），且须计入复核门槛收紧导致的真阳性漏判代价（DET 真警报拒绝率 9%→13%，p=.003）。
- **Surviving Fatal Indictments**: IND-01
- **Verified Evidence Spans**: raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L200-L210, raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L240-L242, raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L166-L168, raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L163-L170, raw/papers/2025-when-machines-mislead.md#L21-L21
- **Stricken False-Entailment Spans**: raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L163-L171

### Judicial Rationale

采纳检方 IND-01（fatal）与 IND-02（scope_leak）：语料库中并未执行任何改动 UI 摩擦闸门的多风险层级对照实验（DET 唯一实证研究未改 UI 仅改文字指南，official-notes.md#L71），故依据法则 2 禁止 verified 并裁定为工程设计守则（guard）。同时吸纳 IND-02 补齐两项关键边界与非稻草人证伪条件：一是编码 Agent 逐文件/逐函数高频确认弹窗会因习惯化退化为橡皮图章（#L166-L168），摩擦须为低频结构化调查节点；二是 DET 收紧复核标准使真警报拒绝率从 9% 升至 13%（p=.003，2025-when-machines-mislead.md#L21）。另依法则 1 将跨节越界至下一标题行的 #L163-L171 修正为 #L163-L170。
