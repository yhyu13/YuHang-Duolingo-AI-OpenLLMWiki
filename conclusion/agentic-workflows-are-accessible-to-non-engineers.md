---
type: conclusion
claim: "把 coding agent 封进模板化 workflow，非工程师也能 5 分钟造一个"
status: solid
confidence: high-inference
evidence_sources:
  - "[[raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md#L24-L39]]"
  - "[[raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md#L47-L52]]"
related_entities:
  - "[[entity/duolingo-agentic-workflows]]"
  - "[[entity/vibe-coding-at-duolingo]]"
  - "[[entity/duolingo-agent-platform]]"
falsification_condition: "若复杂多步工作流仍必须工程师写 Temporal 代码、非工程师无法独立交付，则“非工程师也能造”只在简单模式成立。"
strongest_dissent: "JSON 表单只覆盖单次 pass 的简单模式；prompt 写不好、或需要多步与额外工具时，仍要工程介入（1–2 天）。"
updated: 2026-12-17
---

# 把 coding agent 封进模板化 workflow

### 核心主张声明 (Claim Statement)
多邻国把常见的“克隆仓库→改代码→提交/PR”模式做成 JSON 表单和共享 workflow，PM、研究员等非工程师也能在 5 分钟内创建 agent。

### 论证链条 (Chain of Reasoning)
1. **经验现象 (Observation)**：官方说常见模式下创建 agent 不到 5 分钟，且“不只工程师——PM、研究员、每个人都能建”（[[raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md#L24-L39]]）。
2. **机制演绎 (Deduction)**：表单收集 prompt、目标 repo、0+ 参数；prompt 在 Codex 或 Claude 里打磨；staging 端到端测试；merge 后进入内部工具列表并 Slack 通知（[[raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md#L36-L47]]）。
3. **备选解释排除 (Alternative Rejection)**：需要多步的复杂流程走 BootstrapTemporalWorkflow（平均 1–2 天），说明门槛降低靠的是模板化与平台，而非“非工程师不需要工程能力”。

### 证伪条件与失效边界 (Falsification Boundary)
若复杂多步工作流仍必须工程师写 Temporal 代码、非工程师无法独立交付，则“非工程师也能造”只在简单模式成立。

### 铁人反方论据 (Steel-man Counter-Argument)
JSON 表单只覆盖单次 pass 的简单模式；prompt 写不好、或需要多步与额外工具时，仍要工程介入（1–2 天）。

### 采纳代价与代偿 (Cost & Trade-offs)
平台要统一提供 CodingAgent（Codex CLI / Claude Code SDK）、Github util（共享 bot token）与重试机制（[[raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md#L50-L82]]）。
