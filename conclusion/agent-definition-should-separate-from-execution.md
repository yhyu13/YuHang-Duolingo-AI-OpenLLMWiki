---
type: conclusion
claim: "把 agent 定义与执行分离，平台才能统一重试、观测和评估"
status: solid
confidence: high-inference
evidence_sources:
  - "[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L23-L24]]"
  - "[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L33-L58]]"
  - "[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L75-L81]]"
  - "[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L129-L133]]"
related_entities:
  - "[[entity/duolingo-agent-platform]]"
  - "[[entity/duolingo-agentic-workflows]]"
  - "[[entity/evaluation-first-design]]"
falsification_condition: "若团队只有一两个 agent、没有跨入口调用和评估需求，额外抽象层带来的成本超过收益，则本结论不适用。"
strongest_dissent: "抽象会限制定制；多邻国自己也说简单 JSON 表单不够用，复杂工作流仍需写 Temporal 代码。"
updated: 2026-12-17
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
