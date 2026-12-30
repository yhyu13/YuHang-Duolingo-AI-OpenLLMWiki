---
type: debate_receipt
target_card: "conclusion/agent-context-belongs-in-files-not-prompts"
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

# Pro-Forum Debate Receipt — `conclusion/agent-context-belongs-in-files-not-prompts`

- **Verdict Status**: `guard` (`epistemic_zone: truth_core`, `assertable: true`)
- **Seat 1 (Counsel)**: `aa69941f-d2eb-4dfc-8a3f-7c06a5a05318` (`gemini-4-hydrogen-tiered-high (flash)`) — Trace: `debates/traces/session-traces.zip#counsel--aa69941f-d2eb-4dfc-8a3f-7c06a5a05318.transcript.jsonl`
- **Seat 2 (Prosecutor)**: `efcc2cfa-1a5a-4ae3-8bd0-0980ab60e0fb` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#prosecutor--efcc2cfa-1a5a-4ae3-8bd0-0980ab60e0fb.transcript.jsonl`
- **Seat 3 (Epistemic Judge)**: `12711e6e-76ae-47da-b946-82a61031c263` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#judge--12711e6e-76ae-47da-b946-82a61031c263.transcript.jsonl`

## 1. Seat 1 — Counsel Brief & Entailment Map

- **Proposed Claim**: 多步调查型 agent 的中间发现应写入工作目录文件，避免堆入 prompt 污染上下文
- **Epistemic Kind**: `guard` (recommended: `guard`)
- **Proposed Scope Boundary**: 多邻国 AI STR Fix 等需跨步骤传递调查上下文的多步代码/工单 agent（Claude Agent SDK 工作目录模式）；单步短任务不适用此工程约束。
- **Falsification Condition**: 若多步调查任务将全部中间发现直接塞入 prompt 而不落盘，在同等上下文窗口与成本预算下仍能保持与文件接力同等或更高的定位与修复准确率。

### Entailment Map
1. **Clause**: AI STR Fix 将每步调查发现作为文件写入工作目录而非 prompt，供后续 agent 复用而不污染上下文窗口
   - **Span**: `raw/documents/2026-11-04-ai-bug-fixing-agent.md#L22-L22`
   - **Verbatim Quote**: "As AI STR Fix progresses, we document each step’s findings as files to the working directory (not the prompt) so later agents can build on earlier work without polluting their context window, much like how engineers use what they’ve learned to guide the next step of an investigation."
2. **Clause**: 为控制上下文与 token 开销，系统先用启发式规则过滤无关追踪事件再由 agent 生成时间线
   - **Span**: `raw/documents/2026-11-04-ai-bug-fixing-agent.md#L28-L28`
   - **Verbatim Quote**: "To avoid spending tokens on clearly irrelevant events, we apply a heuristic pre-filter: Keep events from the relevant client and backend, prioritize errors and events closest to the report, and collapse repetitive events."

## 2. Seat 2 — Prosecutor 5-Vector Audit & Indictments

### 5-Vector Audit
- **`V1_CITATION_ENTAILMENT`**: Original card and Counsel cite 2026-11-04-ai-bug-fixing-agent.md#L22-L23 and #L28-L30. While #L22 confirms AI STR Fix writes step findings as files in the working directory rather than the prompt, #L28-L30 actually describes deterministic heuristic pre-filtering of tracking events and A/B experiments before LLM ingestion—not an ablation comparing file-based state relay against prompt-based state passing.
- **`V2_OMITTED_COUNTEREVIDENCE`**: Both original card and Counsel omit Duolingo's own distributed Temporal worker constraint in 2025-12-04-building-ai-agent-feature-flags.md#L21: when multi-step workflows execute activities across separate Temporal workers, local working directory files written by one activity do not exist on downstream worker instances. Furthermore, #L39-L42 of the AI STR Fix post notes that file context alone still produced convention violations and broken tests until self-review, Fix CI, and feature-research stages were added.
- **`V3_SCOPE_SUBJECT_INFLATION`**: Original card states a universal rule ('agent 调查的中间发现应写成文件') from a single qualitative blog post with zero token/accuracy benchmark against structured prompt summarization. Counsel's guard formulation improves status calibration but still omits the shared-filesystem / single-worker boundary.
- **`V4_FORECAST_AS_FACT`**: Clean: AI STR Fix is described as an active internal system as of November 2026 without relying on unshipped future capabilities.
- **`V5_CIRCULAR_FALSIFIER`**: Counsel's falsification condition (testing prompt accumulation vs file relay under equal context/cost budget on multi-step investigations) is empirically testable; although the post contrasts 'Claude, fix this bug' (#L11-L19) with staged context gathering, raw/ contains no failed benchmark of 'intermediate findings in prompt' to warrant a separate refuted split card.

### Indictments
- **`IND-01` [`fatal` · `V1_CITATION_ENTAILMENT`]**: agent 调查的中间发现应写成文件，而不是全堆在 prompt 里（以 #L28-L30 作为写文件优于堆 prompt 的备选解释排除证据）
  - **Span**: `raw/documents/2026-11-04-ai-bug-fixing-agent.md#L28-L28`
  - **Verbatim Quote**: "To avoid spending tokens on clearly irrelevant events, we apply a heuristic pre-filter: Keep events from the relevant client and backend, prioritize errors and events closest to the report, and collapse repetitive events."
  - **Defect Proof**: Lines 28-30 prove only that raw telemetry/experiment inputs require deterministic pre-filtering before LLM consumption; neither #L22 nor #L28-L30 provides any controlled comparison or failure metric showing working-directory files outperform structured prompt state or workflow payload summaries. This blocks unconditional verified status.
  - **Counterexample / Missing Test**: Missing controlled A/B benchmark on identical multi-step STR tickets comparing working-directory file relay against structured prompt state/summarization under matched token budgets.
- **`IND-02` [`scope_leak` · `V2_OMITTED_COUNTEREVIDENCE`]**: 多步调查型 agent 的中间发现应写入工作目录文件，避免堆入 prompt 污染上下文
  - **Span**: `raw/documents/2025-12-04-building-ai-agent-feature-flags.md#L21-L21`
  - **Verbatim Quote**: "But in Temporal, each activity may run on a separate worker, so cloning in a separate activity is not a viable option—we could find ourselves cloning the code and then trying to operate on it on a different instance that doesn’t have the code at all."
  - **Defect Proof**: In Duolingo's own multi-step Temporal workflow architecture (2025-12-11-scaling-engineering-with-agentic-workflows.md#L81-L82), separate retryable activities can execute on different worker instances that do not share a local working directory. Prescribing local working-directory files for multi-step agents without restricting to single-worker shared-workspace execution (or externalized artifact storage) leaks across distributed multi-step runtimes.
  - **Counterexample / Missing Test**: Multi-step Temporal workflows where each step runs as an isolated activity on separate ECS/worker instances lacking shared local disk state.

## 3. Seat 1b — Bounded Counsel Rebuttal

- *(No rebuttal round executed)*

## 4. Seat 3 — Epistemic Judge Ruling

- **Final Adjudicated Claim**: 共享工作目录的多步调查 agent 应将中间发现落盘为文件，避免直接堆入 prompt 污染上下文
- **Verdict**: `guard` (confidence: `high-inference`)
- **Scope Boundary**: 限于单 worker 或共享工作目录的多步代码与工单调查 agent（如多邻国 AI STR Fix 的 Claude Agent SDK 模式）；跨独立 worker 实例执行的分布式 Temporal 多步活动不共享本地磁盘，需改用工作流状态或外部存储传递，且单步短任务无需文件落盘。
- **Surviving Fatal Indictments**: IND-01
- **Verified Evidence Spans**: raw/documents/2026-11-04-ai-bug-fixing-agent.md#L22-L23, raw/documents/2025-12-04-building-ai-agent-feature-flags.md#L21-L21
- **Stricken False-Entailment Spans**: raw/documents/2026-11-04-ai-bug-fixing-agent.md#L28-L30

### Judicial Rationale

Sustaining IND-01 (fatal) and IND-02 (scope_leak): under Law 1, #L28-L30 is stricken because it describes deterministic heuristic pre-filtering of raw tracking events and A/B experiments prior to LLM ingestion rather than comparing file-based state relay against prompt-based state passing. Under Law 2, absence of a controlled ablation against structured prompt state bars 'verified'. #L22-L23 supports an engineering context-hygiene 'guard' strictly bounded by Duolingo's own multi-worker Temporal filesystem isolation constraint (2025-12-04-building-ai-agent-feature-flags.md#L21).
