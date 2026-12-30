---
type: debate_receipt
target_card: "conclusion/agent-evals-must-inspect-diffs-not-prose"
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

# Pro-Forum Debate Receipt — `conclusion/agent-evals-must-inspect-diffs-not-prose`

- **Verdict Status**: `guard` (`epistemic_zone: truth_core`, `assertable: true`)
- **Seat 1 (Counsel)**: `aa69941f-d2eb-4dfc-8a3f-7c06a5a05318` (`gemini-4-hydrogen-tiered-high (flash)`) — Trace: `debates/traces/session-traces.zip#counsel--aa69941f-d2eb-4dfc-8a3f-7c06a5a05318.transcript.jsonl`
- **Seat 2 (Prosecutor)**: `efcc2cfa-1a5a-4ae3-8bd0-0980ab60e0fb` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#prosecutor--efcc2cfa-1a5a-4ae3-8bd0-0980ab60e0fb.transcript.jsonl`
- **Seat 3 (Epistemic Judge)**: `12711e6e-76ae-47da-b946-82a61031c263` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#judge--12711e6e-76ae-47da-b946-82a61031c263.transcript.jsonl`

## 1. Seat 1 — Counsel Brief & Entailment Map

- **Proposed Claim**: 改代码的 agent 评估应检查仓库 diff 与输出一致性，不能只看文字输出
- **Epistemic Kind**: `guard` (recommended: `guard`)
- **Proposed Scope Boundary**: 多邻国生产级 agent 平台中修改代码的 agent 评估（以 diff_assertions、no_op_consistency 等确定性 grader 为基础，必要时辅以可选 LLM-as-judge）；纯对话或非代码工件任务需改用对应工件检查。
- **Falsification Condition**: 对修改代码的 agent 仅检查其自然语言或结构化文字自述而不检查实际 git diff 与仓库状态，仍能可靠检出“声称已修复但 diff 为空”或“声称未改动但修改了文件”的错误。

### Entailment Map
1. **Clause**: 对改代码的 agent，只看输出是否听起来合理是不够的，必须验证是否做出了正确改动
   - **Span**: `raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L87-L87`
   - **Verbatim Quote**: "This is especially important for agents that change code. It is not enough to ask whether the agent’s output sounds reasonable; we need to know whether it made the right change."
2. **Clause**: agent eval 在真实场景运行后捕获输出、改动文件与 git diff 再进行评分
   - **Span**: `raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L89-L89`
   - **Verbatim Quote**: "Agent evals run the real agent against authored scenarios. They capture the agent’s output, change files, and git diff before grading the result."
3. **Clause**: no_op_consistency 校验声称结果与仓库真实状态是否一致，防止空 diff 谎报修复或声称未改却改了文件
   - **Span**: `raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L120-L120`
   - **Verbatim Quote**: "If the output indicates that no change was needed but files changed, the eval fails. If the output indicates that a fix was made but the diff is empty, the eval also fails."
4. **Clause**: 确定性 grader 是评估基础，LLM-as-judge 仅作为精确 diff 断言过脆时的可选补充，有效评估必须检查工件而非仅看文字
   - **Span**: `raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L122-L123`
   - **Verbatim Quote**: "For cases where exact diff assertions are too brittle, we also support an optional LLM-as-judge. However, deterministic graders are the foundation. The LLM-as-judge is useful, but we do not want our only signal to be one model judging another model’s work. For agent evals to be useful, they need to inspect artifacts, not just prose."

## 2. Seat 2 — Prosecutor 5-Vector Audit & Indictments

### 5-Vector Audit
- **`V1_CITATION_ENTAILMENT`**: 2026-08-04-production-ready-ai-agent-platform.md#L86-L89 and #L113-L123 directly entail that Duolingo's agent eval suite captures agent output, changed files, and git diff, and enforces structured_output, diff_assertions, and no_op_consistency graders rather than trusting prose alone.
- **`V2_OMITTED_COUNTEREVIDENCE`**: Counsel notes diff_assertions brittleness (#L122), but omits Duolingo's own admission across 2025-12-04-building-ai-agent-feature-flags.md#L38 and 2026-11-04-ai-bug-fixing-agent.md#L40-L41 that static diff inspection alone does not prove a code change compiles or passes CI/unit tests—execution-level CI/test verification is still required for functional correctness.
- **`V3_SCOPE_SUBJECT_INFLATION`**: Original card marks confidence='fact' on a universal methodological prescription backed by a single qualitative platform blog post containing one illustrative YAML snippet (#L91-L108) and zero empirical eval precision/recall statistics. Counsel's demotion to recommended_status='guard' is better calibrated than 'verified', provided confidence and scope reflect an engineering design guardrail.
- **`V4_FORECAST_AS_FACT`**: Clean: the deterministic grader suite runs in production on Temporal (#L125-L128); future automated eval generation from engineer feedback (#L137) is not claimed.
- **`V5_CIRCULAR_FALSIFIER`**: DEFECTIVE in both original card and Counsel brief: original card's falsification_condition merely states an out-of-scope domain exclusion (pure chat tasks), while Counsel's falsification_condition is logically circular/impossible—demanding that prose-only inspection detect discrepancies against an unobserved git diff ('声称已修复但 diff 为空') without ever reading git diff or repo state.

### Indictments
- **`IND-01` [`fatal` · `V3_SCOPE_SUBJECT_INFLATION`]**: Original card confidence='fact' universal assertion '改代码的 agent 评估要看 git diff 与仓库状态，而不是只看文字' without empirical error-rate telemetry or execution-test boundary
  - **Span**: `raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L122-L122`
  - **Verbatim Quote**: "For cases where exact diff assertions are too brittle, we also support an optional LLM-as-judge. However, deterministic graders are the foundation."
  - **Defect Proof**: The source presents an architectural engineering guardrail from one internal platform post with zero quantitative benchmark of false-positive prose self-reports, admits exact diff assertions are brittle on valid alternative implementations (#L122), and elsewhere notes code changes still require CI/unit-test execution validation (2025-12-04-building-ai-agent-feature-flags.md#L38). This bars unconditional 'verified' empirical law status in favor of a bounded engineering 'guard'.
  - **Counterexample / Missing Test**: Semantically equivalent refactorings that fail static textual diff_assertions while passing unit tests/CI, or syntactically matching diffs ('import requests') that still break runtime tests.
- **`IND-02` [`scope_leak` · `V5_CIRCULAR_FALSIFIER`]**: Counsel falsification_condition: '对修改代码的 agent 仅检查其自然语言或结构化文字自述而不检查实际 git diff 与仓库状态，仍能可靠检出“声称已修复但 diff 为空”或“声称未改动但修改了文件”的错误。'
  - **Span**: `raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L120-L120`
  - **Verbatim Quote**: "checks that the reported outcome matches the repo state. If the output indicates that no change was needed but files changed, the eval fails. If the output indicates that a fix was made but the diff is empty, the eval also fails."
  - **Defect Proof**: Counsel's falsification condition is information-theoretically impossible (tautological): by definition, a mismatch between self-reported prose and unobserved repository state cannot be detected if observing repository state is forbidden. A valid non-circular falsifier must instead test either (a) whether direct test/CI execution on the resulting build artifact catches bad runs without inspecting git diff text, or (b) whether empirical divergence between structured agent output and repo state is zero across production runs.
  - **Counterexample / Missing Test**: Replace circular falsifier with an execution-based test: evaluating coding agents solely via post-run test-suite/CI exit codes without static diff_assertions achieves equal or higher defect detection with lower false-rejection brittleness.

## 3. Seat 1b — Bounded Counsel Rebuttal

- *(No rebuttal round executed)*

## 4. Seat 3 — Epistemic Judge Ruling

- **Final Adjudicated Claim**: 修改代码的 agent 评估必须核验实际仓库 diff 与状态一致性，不可仅采信模型文本自述
- **Verdict**: `guard` (confidence: `high-inference`)
- **Scope Boundary**: 适用于修改代码仓库的 agent 离线与回归评估（如多邻国平台的 diff_assertions 与 no_op_consistency 确定性评分器）；精确文本 diff 过脆时需配合可选 LLM-as-judge，且静态 diff 检查不能替代编译、pre-commit 与 CI 单测执行验证；非代码工件任务不适用。
- **Surviving Fatal Indictments**: IND-01
- **Verified Evidence Spans**: raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L86-L89, raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L113-L123, raw/documents/2025-12-04-building-ai-agent-feature-flags.md#L38-L38

### Judicial Rationale

Sustaining IND-01 (fatal) and IND-02 (scope_leak): under Law 2, a single qualitative platform post without quantitative false-positive prose telemetry—and with explicit admissions that static diff assertions are brittle (#L122) and do not replace CI/unit-test execution (2025-12-04-building-ai-agent-feature-flags.md#L38)—cannot stand as an unconditional 'verified' fact. Ruled 'guard' (confidence='high-inference') with Counsel's tautological falsifier replaced by a testable execution-gate / empirical-divergence falsification condition.
