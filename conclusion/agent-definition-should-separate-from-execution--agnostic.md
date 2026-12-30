---
type: conclusion
claim: "跨组织平台唯有引入独立工作流层分离 agent 定义与执行，才能实现统一重试、可观测性与评估"
status: agnostic
confidence: hypothesis
scope_boundary: "不具备既有全公司 Temporal 基建的一般研发组织在共享 SDK/LLM Gateway 中间件与独立工作流编排引擎之间的架构选型比较。"
lineage_parent: "conclusion/agent-definition-should-separate-from-execution"
superseded_by: "[[conclusion/agent-definition-should-separate-from-execution]]"
evidence_sources:
  - "[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L72-L72]]"
  - "[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L82-L84]]"
evidence_hashes:
  - "raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L72-L72:013815e05bbdde8551b35b1784849227eae0165a089f69b4fcc477c174d47dbc"
  - "raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L82-L84:3de6058dbd4bc6cc86c3cbc17e9b8777e809adb1483e54f5abcd2b6f17856dcd"
related_entities:
  - "[[entity/duolingo-agent-platform]]"
  - "[[entity/duolingo-agentic-workflows]]"
  - "[[entity/evaluation-first-design]]"
falsification_condition: "实证表明无独立工作流引擎的轻量共享 SDK + LLM Gateway 中间件方案即可在多团队间实现同等的统一重试、可观测性、评估接入与低成本 runtime 切换。"
strongest_dissent: "长耗时、需人工等待或跨进程崩溃恢复的 agent 任务在单进程 SDK 中间件中较难维持持久化状态，独立持久化工作流引擎在理论上仍具结构优势。"
agnostic_reason: insufficient_evidence
decisive_test: "在无既有全公司 Temporal 基建的组织中，开展独立工作流编排层与共享 SDK/Gateway 中间件架构在接入耗时、工具级重试成功率与运维开销上的对照实验。"
debate_ref: "debates/agent-definition-should-separate-from-execution--agnostic.md"
updated: 2026-12-30
---

# [AUXILIARY · DO NOT ASSERT AS FACT] 跨组织平台唯有引入独立工作流层分离 agent 定义与执行，才能实现统一重试、可观测性与评估

> **Epistemic Zone**: `auxiliary` (`status: agnostic`, `do_not_assert: true`)
> **Lineage Parent**: [[conclusion/agent-definition-should-separate-from-execution]]
> **Debate Receipt**: [[debates/agent-definition-should-separate-from-execution--agnostic.md]]

### 适用边界 (Scope Boundary)
不具备既有全公司 Temporal 基建的一般研发组织在共享 SDK/LLM Gateway 中间件与独立工作流编排引擎之间的架构选型比较。

### 待决原因与判别实验 (Agnostic Reason & Decisive Test)
- **Reason**: `insufficient_evidence`
- **Decisive Test**: 在无既有全公司 Temporal 基建的组织中，开展独立工作流编排层与共享 SDK/Gateway 中间件架构在接入耗时、工具级重试成功率与运维开销上的对照实验。

### 裁决溯源 (Tribunal Split Rationale)
Sustaining IND-01 (fatal) and IND-02 (scope_leak): under Law 2, the original universal necessity claim ('才能') and Counsel's cross-org generalization exceed single-company evidence where multi-surface rollout relied on pre-existing Temporal trigger infrastructure (#L72) and fine-grained tool retry/observability required the OpenAI Agents SDK + Temporal plugin (#L82-L84). Under Law 4, the canonical card is narrowed to a bounded 'conditional' architectural finding for Temporal-backed platforms, while the unverified cross-organization necessity claim against SDK/gateway middleware is split to Auxiliary as 'agnostic'.
