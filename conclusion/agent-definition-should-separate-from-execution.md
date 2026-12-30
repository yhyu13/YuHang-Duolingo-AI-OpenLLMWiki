---
type: conclusion
claim: "依托既有 Temporal 基建将 AgentDefinition 与执行工作流解耦，可复用多入口触发与演进 runtime"
status: conditional
confidence: high-inference
scope_boundary: "限于已具备全公司级 Temporal 触发基建的多团队共享生产平台（如多邻国 AgentDefinition 注册表 + AgentWorkflow 封装）；工具级活动重试、Temporal UI 工具调用可观测性及 LLM Gateway 路由仍依赖 OpenAI Agents SDK + Temporal 插件（Codex CLI 子进程不自动具备），且多轮复杂工作流仍需 1-2 天定制开发。"
supersedes:
  - "[[conclusion/agent-definition-should-separate-from-execution--agnostic]]"
evidence_sources:
  - "[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L23-L24]]"
  - "[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L33-L58]]"
  - "[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L72-L72]]"
  - "[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L75-L84]]"
  - "[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L129-L133]]"
  - "[[raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md#L49-L50]]"
  - "[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L75-L81]]"
evidence_hashes:
  - "raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L23-L24:b2154052cd0b9ecbc114e178d154d8be24e6b6e7e44bc246dcc896eeeb3db71e"
  - "raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L33-L58:3c8ccef2dc9787bd589ecd6617cb76bc6064c11332e5aad8c372e9ed8f7fcaaa"
  - "raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L72-L72:013815e05bbdde8551b35b1784849227eae0165a089f69b4fcc477c174d47dbc"
  - "raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L75-L84:ced414bf7184dad076e1223c6d84212ee41f6b63df63dbe7ac615bbd19d46f13"
  - "raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L129-L133:ec1b10abd332fa53c4633397309db4c8670efe27fff082bd5a4fe21b8b71fc73"
  - "raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md#L49-L50:ea4081af06841c074e7ee969b9e5adab62882252d11272e904f8f501a912bf6f"
  - "raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L75-L81:44b14638f7a88bacf539acbb94aa9e39a7de6fa8a9af8577c79c031592ad1731"
related_entities:
  - "[[entity/duolingo-agent-platform]]"
  - "[[entity/duolingo-agentic-workflows]]"
  - "[[entity/evaluation-first-design]]"
falsification_condition: "在同等具备多入口调用与多团队复用需求的 Temporal 生产环境中，将每个 agent 与特定 SDK、仓库克隆及凭据紧耦合实现，仍能在不重复建设基础设施的前提下以约 10 分钟交付新 agent 并无损切换底层 runtime。"
strongest_dissent: "仅靠外层 AgentWorkflow 抽象并不能自动抹平底层 runtime 能力差异：细粒度工具重试与网关代理由 OpenAI Agents SDK 插件提供，而复杂修 bug 与多步流程（如 AI STR Fix）仍需专门的多阶段编排代码。"
debate_ref: "debates/agent-definition-should-separate-from-execution.md"
updated: 2026-12-30
---


# 把 agent 定义与执行分离

### 核心主张声明 (Claim Statement)
多邻国把 agent 的“做什么”（AgentDefinition）与“怎么跑”（Temporal 的 AgentWorkflow）分开，使重试、可观测、编排、评估和多入口调用成为平台默认能力。

### 论证链条 (Chain of Reasoning)
1. **经验现象 (Observation)**：各团队重复搭建 MCP、凭据、克隆仓库、加载上下文；于是建共享平台，开发者定义一次 agent，平台处理执行、观测、编排、评估（[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L23-L31]]）。
2. **机制演绎 (Deduction)**：AgentDefinition 进 registry；AgentWorkflow 做四件事（加载定义、准备环境、跑 agent、返回输出）；调用方只传 agent_name 和 prompt（[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L33-L63]]）。
3. **备选解释排除 (Alternative Rejection)**：定义与执行解耦后，新增 OpenAI Agents SDK runtime 不用改 agent 定义与调用方式（[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L75-L81]]）；创建 agent 从数周缩短到约 10 分钟（[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L129-L133]]）。

### 证伪条件与失效边界 (Falsification Boundary)
若团队只有一两个 agent、没有跨入口调用和评估需求，额外抽象层带来的成本超过收益，则本结论不适用。

### 铁人反方论据 (Steel-man Counter-Argument)
抽象会限制定制；多邻国自己也说简单 JSON 表单不够用，复杂工作流仍需写 Temporal 代码（[[raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md#L48-L50]]）。

### 采纳代价与代偿 (Cost & Trade-offs)
平台建设本身要投入；但把基础设施收进平台后，每个新 agent 自动获得持久性、观测、评估与多入口能力（[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L131-L133]]）。

### 三席辩论裁决摘要 (Pro-Forum Tribunal Verdict)
- **裁决状态**: `conditional` (`epistemic_zone: truth_core`, `confidence: high-inference`)
- **适用边界 (scope_boundary`)**: 限于已具备全公司级 Temporal 触发基建的多团队共享生产平台（如多邻国 AgentDefinition 注册表 + AgentWorkflow 封装）；工具级活动重试、Temporal UI 工具调用可观测性及 LLM Gateway 路由仍依赖 OpenAI Agents SDK + Temporal 插件（Codex CLI 子进程不自动具备），且多轮复杂工作流仍需 1-2 天定制开发。
- **辩论回执**: [[debates/agent-definition-should-separate-from-execution.md]]
- **辅助分拆卡片**: [[conclusion/agent-definition-should-separate-from-execution--agnostic]] (`agnostic`)
- **裁决理由**: Sustaining IND-01 (fatal) and IND-02 (scope_leak): under Law 2, the original universal necessity claim ('才能') and Counsel's cross-org generalization exceed single-company evidence where multi-surface rollout relied on pre-existing Temporal trigger infrastructure (#L72) and fine-grained tool retry/observability required the OpenAI Agents SDK + Temporal plugin (#L82-L84). Under Law 4, the canonical card is narrowed to a bounded 'conditional' architectural finding for Temporal-backed platforms, while the unverified cross-organization necessity claim against SDK/gateway middleware is split to Auxiliary as 'agnostic'.
