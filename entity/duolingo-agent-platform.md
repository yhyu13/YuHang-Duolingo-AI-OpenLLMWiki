---
type: entity
category: architecture
aliases:
  - Duolingo Agent Platform
  - 多邻国 Agent 平台
  - AgentDefinition / AgentWorkflow
status: solid
created: 2026-12-17
updated: 2026-12-17
---

# 多邻国 AI Agent 平台 (Duolingo Agent Platform)

### 定义 (Definition)
多邻国内部共享的 AI agent 平台：开发者用 AgentDefinition 在 registry 里定义一次 agent，平台用 Temporal 的 AgentWorkflow 统一负责执行环境、运行、可观测、编排与评估。

### 核心机制与特征 (Mechanisms & Properties)
- **为什么建平台**：本地原型容易，上云生产化难——每个 agent 都要配 MCP servers、凭据、克隆仓库、加载项目上下文；还要能被 Slack、内部站点、CLI、其他 Temporal workflow 调用（[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L23-L31]]）。
- **AgentDefinition**：声明 name、description、owner、system_prompt、model、mcp_servers、output_type，存进 registry 供不同入口复用（[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L33-L44]]）。
- **AgentWorkflow（Temporal）**：只是 wrapper，不是 agent 本身；做四件事——加载定义、准备执行环境、用 LLM provider SDK 跑 agent、返回输出。调用方只传 agent_name 和 prompt（[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L46-L63]]）。
- **为什么用 Temporal**：agent 可能跑几分钟、调外部工具、等人类输入、以需要重试/调试的方式失败；Temporal 持久化状态、安全重试、跨系统协调长任务（[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L64-L72]]）。
- **定义与执行解耦**：runtimes 从 Claude Agents SDK、Codex CLI 到 OpenAI Agents SDK，加新 runtime 不用改 agent 定义与调用方式（[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L75-L84]]）。
- **Agent evals**：用 authored scenarios 跑真实 agent，捕获输出、改动的文件和 git diff；graders 有 structured_output、diff_assertions、no_op_consistency，LLM-as-judge 只是可选；评估本身也跑在 Temporal 上（[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L86-L128]]）。
- **效果**：创建 agent 从数周变成约 10 分钟；每个 agent 自动获得持久性、可观测、编排、评估和多入口调用；已用于修 CI、处理 code review 评论、release manager 的 Slack bot（[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L129-L133]]）。

### 边界与典型误区 (Boundaries & Common Fallacies)
- **典型混淆**：不要把 AgentWorkflow 当成 agent 本身——官方明确说它只是抽象共享基础设施的 wrapper（[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L50-L52]]）。
- **适用边界**：博客给的是简化定义示例（如 model="gpt-5.5"），不是开源实现；内部实现细节与模型名可能变化。

### 关联实体 (Related Entities)
- 前置: [[entity/duolingo-agentic-workflows]]
- 相关: [[entity/evaluation-first-design]]、[[entity/duolingo-ai-bug-fixing-agent]]
- 相关: [[entity/duolingo-video-call-lily]]
