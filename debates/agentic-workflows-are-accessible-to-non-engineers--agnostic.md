---
type: debate_receipt
target_card: "conclusion/agentic-workflows-are-accessible-to-non-engineers--agnostic"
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
lineage_parent: "conclusion/agentic-workflows-are-accessible-to-non-engineers"
updated: 2026-12-30
---

# Pro-Forum Debate Receipt — `conclusion/agentic-workflows-are-accessible-to-non-engineers--agnostic`

- **Verdict Status**: `agnostic` (`epistemic_zone: auxiliary`, `assertable: false`)
- **Seat 1 (Counsel)**: `aa69941f-d2eb-4dfc-8a3f-7c06a5a05318` (`gemini-4-hydrogen-tiered-high (flash)`) — Trace: `debates/traces/session-traces.zip#counsel--aa69941f-d2eb-4dfc-8a3f-7c06a5a05318.transcript.jsonl`
- **Seat 2 (Prosecutor)**: `efcc2cfa-1a5a-4ae3-8bd0-0980ab60e0fb` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#prosecutor--efcc2cfa-1a5a-4ae3-8bd0-0980ab60e0fb.transcript.jsonl`
- **Seat 3 (Epistemic Judge)**: `12711e6e-76ae-47da-b946-82a61031c263` (`gemini-4-carbon-high (pro)`) — Trace: `debates/traces/session-traces.zip#judge--12711e6e-76ae-47da-b946-82a61031c263.transcript.jsonl`
- **Split Lineage Note**: Split auxiliary (agnostic) extracted during Pro-Forum adjudication of conclusion/agentic-workflows-are-accessible-to-non-engineers.

## 1. Seat 1 — Counsel Brief & Entailment Map

- **Proposed Claim**: 在单轮模板化改代码场景下，非工程师可通过 JSON 表单在 5 分钟内创建共享 agent
- **Epistemic Kind**: `conditional_rule` (recommended: `conditional`)
- **Proposed Scope Boundary**: 限于多邻国内部遵循“克隆仓库→单轮 agent 修改→提交/PR”常见模式的场景，且前提是已有共享 Temporal/GitHub bot/CodingAgent 平台及创作者在 Codex/Claude 中完成 prompt 调试；需多轮 pass 或动态工具编排的复杂工作流仍需定制 Temporal 开发（平均 1-2 天）。
- **Falsification Condition**: 在已提供同类单轮 JSON 表单模板与后台基础设施的条件下，PM、研究员等非工程师仍无法在 5 分钟内独立配置并发布可用的单轮工作流。

### Entailment Map
1. **Clause**: 遵循典型模式的工作流可在 5 分钟内创建完成
   - **Span**: `raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md#L24-L24`
   - **Verbatim Quote**: "Better yet, for workflows that follow typical patterns, Duos can now create an agent in under five minutes."
2. **Clause**: 单轮 agentic pass 常见模式下无需编写定制代码即可在 5 分钟内创建并共享工作流，PM 与研究员均可操作
   - **Span**: `raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md#L35-L37`
   - **Verbatim Quote**: "When a creator only needs a single agentic pass for an agent to make its change, this pattern can cover a large number of scenarios. Make your first agentic workflow in less than 5 minutes! For common patterns like this, we’ve made it easy for Duos to create a new workflow and share it internally without requiring any custom code. This is not limited to Engineers—PMs, researchers, everyone can set up an agent."
3. **Clause**: 创作者只需填写简单 JSON 表单（prompt、目标仓库与 0 个或多个参数）
   - **Span**: `raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md#L39-L39`
   - **Verbatim Quote**: "Our Duos start by filling out a simple JSON form about the workflow. This form allows them to provide a prompt, a code repo for it to run against, and 0 or more parameters (useful for sharing and reusing the workflow)."
4. **Clause**: 需要多轮 pass、额外工具或运行时决策的复杂工作流无法由简单 JSON 表单覆盖，需基于 BootstrapTemporalWorkflow 定制（平均 1-2 天）
   - **Span**: `raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md#L49-L50`
   - **Verbatim Quote**: "The simple JSON workflow covers a number of scenarios, but it is too simplistic for others, which may need to make multiple agentic passes, run additional tools, determine which tasks to run at runtime, or otherwise do some more interesting work. Custom workflows are still very easy to make! By running the BootstrapTemporalWorkflow and copying from the existing workflows, our average time for new workflow creation is 1-2 days."

## 2. Seat 2 — Prosecutor 5-Vector Audit & Indictments

### 5-Vector Audit
- **`V1_CITATION_ENTAILMENT`**: 2025-12-11-scaling-engineering-with-agentic-workflows.md#L24 and #L35-L39 state that Duos can fill out a JSON form to create a single-pass workflow in under 5 minutes and that 'PMs, researchers, everyone can set up an agent'. However, those lines state system permission/capability, NOT empirical proof that non-engineers independently build and ship working code-modifying agents end-to-end in 5 minutes.
- **`V2_OMITTED_COUNTEREVIDENCE`**: CRITICAL OMISSION: Lines 41-47 of the exact same post reveal that the '< 5 minutes' figure excludes crafting and testing the prompt in Codex or Claude across situations ('Generally, we take some time to craft it in Codex or Claude, and make sure it works as intended in a variety of situations'), staging end-to-end testing, and merging the JSON form into the repository. Furthermore, Duolingo's August 2026 follow-up post (2026-08-04-production-ready-ai-agent-platform.md#L131) revises creation time to 'about 10 minutes' for 'A developer'.
- **`V3_SCOPE_SUBJECT_INFLATION`**: Both original card and Counsel ('在单轮模板化改代码场景下，非工程师可通过 JSON 表单在 5 分钟内创建共享 agent') elevate a promotional blog subheading from an explicitly 'early, and by no means definitive' post (#L90-L91) into a generalizable cross-org conditional rule with zero non-engineer adoption metrics, completion-time measurements, or PR quality data.
- **`V4_FORECAST_AS_FACT`**: Lines 84-88 note that Docker-in-Docker issues on Temporal blocked a large set of features and expanding agent.json beyond single-pass workflows remained future work; Counsel kept multi-step workflows out of scope.
- **`V5_CIRCULAR_FALSIFIER`**: Counsel's falsification condition tests whether PMs/researchers can independently configure and publish a usable single-pass workflow within 5 minutes—precisely the empirical user study that is absent from raw/.

### Indictments
- **`IND-01` [`fatal` · `V2_OMITTED_COUNTEREVIDENCE`]**: 非工程师也能 5 分钟造一个 / 在单轮模板化改代码场景下，非工程师可通过 JSON 表单在 5 分钟内创建共享 agent
  - **Span**: `raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md#L41-L45`
  - **Verbatim Quote**: "The prompt is the core of a workflow, so Duos test this prompt until they judge it successful. Generally, we take some time to craft it in Codex or Claude , and make sure it works as intended in a variety of situations. Once the prompt is ready and the form filled out, the workflow can be staged for end to end testing."
  - **Defect Proof**: The '< 5 minutes' claim counts only filling out the JSON form after a working prompt already exists, omitting the core time required to iteratively craft and validate the code-modification prompt in Codex or Claude across edge cases, run staged end-to-end tests, and merge the configuration (#L41-L47). In addition, raw/ provides zero empirical examples or metrics of PMs/researchers actually shipping code-change agents within 5 minutes.
  - **Counterexample / Missing Test**: End-to-end timed trial of non-engineers (PMs/researchers) including prompt authoring in Codex/Claude, E2E staging against a real code repository, and PR merge approval.
- **`IND-02` [`scope_leak` · `V3_SCOPE_SUBJECT_INFLATION`]**: Counsel epistemic_kind='conditional_rule' generalizing single-company blog copy into a cross-org rule while omitting Duolingo's later 'about 10 minutes' developer figure and explicit provisional disclaimer
  - **Span**: `raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md#L90-L91`
  - **Verbatim Quote**: "Agentic workflows are still in their early days at Duolingo, and the pattern captured by this blog post is only one of many. More broadly, both the capabilities of agentic workflows and the best ways to support them with infrastructure remain very much open questions. With that in mind, this is an early, and by no means definitive, attempt to answer these questions."
  - **Defect Proof**: The authors explicitly disclaim definitive conclusions (#L90-L91), state in #L24 that 'Our engineers use these custom agents', and eight months later report in 2026-08-04-production-ready-ai-agent-platform.md#L131 that 'creating an agent takes about 10 minutes' for 'A developer'. Any surviving claim must be strictly scoped to Duolingo's internal self-reported JSON form configuration step (post-prompt-testing), not an empirically verified cross-org 5-minute non-engineer build law.
  - **Counterexample / Missing Test**: 2026-08-04-production-ready-ai-agent-platform.md#L131 reporting ~10 minutes for a developer to define an agent via the internal UI, plus zero measured non-engineer completion rates.

## 3. Seat 1b — Bounded Counsel Rebuttal

- *(No rebuttal round executed)*

## 4. Seat 3 — Epistemic Judge Ruling

- **Final Adjudicated Claim**: 在多邻国既有单轮工作流平台上，prompt 验证通过后非工程师可凭 JSON 表单数分钟内配置共享 agent
- **Verdict**: `conditional` (confidence: `high-inference`)
- **Scope Boundary**: 严格限于多邻国内部已具备共享 Temporal/GitHub bot/CodingAgent 平台、任务符合“克隆→单轮修改→提交/PR”固定模板、且创作者已在 Codex/Claude 中完成 prompt 迭代验证之后的表单配置阶段（2026-08 平台 UI 对开发者创建耗时更新为约 10 分钟）；多轮编排仍需 1-2 天定制 Temporal 开发。
- **Surviving Fatal Indictments**: IND-01
- **Verified Evidence Spans**: raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md#L24-L39, raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md#L41-L50, raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md#L90-L91, raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L130-L131
- **Stricken False-Entailment Spans**: raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md#L47-L52

### Judicial Rationale

Sustaining IND-01 (fatal) and IND-02 (scope_leak): #L41-L47 proves the '< 5 minutes' figure excludes prompt crafting/validation in Codex or Claude, staged E2E testing, and form merging, while 2026-08-04#L131 reports ~10 minutes for a developer and #L90-L91 disclaims definitive conclusions. Under Law 1, #L47-L52 (overlapping Python CodingAgent SDK code for engineers at #L51-L52) is replaced by exact spans #L41-L50 and #L90-L91. Under Law 4, the main card is narrowed to 'conditional' covering post-prompt-validation declarative form registration on Duolingo's platform, while the unmeasured end-to-end 5-minute non-engineer build claim is split to Auxiliary as 'agnostic' ('untested').
