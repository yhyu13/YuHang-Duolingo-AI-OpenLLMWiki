---
type: entity
category: pattern
aliases:
  - Agentic Workflows
  - 多邻国 Agentic Workflows
  - CodingAgent
status: solid
created: 2026-12-17
updated: 2026-12-17
---

# 多邻国 Agentic Workflows

### 定义 (Definition)
多邻国让员工（不只工程师）用 JSON 表单或无代码方式创建、共享的编码 agent 工作流；典型模式是 clone repo → AI agent 改代码 → commit（可选开 PR），底层跑在 Temporal 上。

### 核心机制与特征 (Mechanisms & Properties)
- **已部署的能力**：Remove Deprecated Feature Flags、Launch / Shut Down an Experiment、Modify Terraform and Create PR（[[raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md#L26-L29]]）。
- **通用模式**：clone repo → AI agent 改代码 → commit 并可选开 PR；单次 agentic pass 覆盖大量场景（[[raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md#L30-L35]]）。
- **5 分钟创建**：填 JSON 表单（prompt、目标 repo、0+ 参数）；在 Codex 或 Claude 里打磨 prompt；staging 端到端测试；merge 后自动出现在内部工具列表，Slack 通知进度；PM、研究员也能建（[[raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md#L36-L47]]）。
- **自定义路径**：需要多步/额外工具时用 BootstrapTemporalWorkflow，平均 1–2 天；CodingAgent 库把 Codex CLI 与 Claude Code SDK 封成一套接口，切换 agent 通常只改一个 enum 参数（[[raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md#L48-L52]]）。
- **多步与重试**：每个 step 是单个可重试 activity，有自己的超时与重试策略，让单 agent 内多次 LLM 调用不会因非确定性导致整流程重启（[[raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md#L81-L82]]）。
- **起点**：2025-12-04 博客里的第一个工具（feature flag remover）用 Temporal + Codex CLI，原型约 1 天、生产化约 1 周（[[raw/documents/2025-12-04-building-ai-agent-feature-flags.md#L15-L16]]、[[raw/documents/2025-12-04-building-ai-agent-feature-flags.md#L36-L36]]）。

### 边界与典型误区 (Boundaries & Common Fallacies)
- **典型混淆**：不要把“无代码 JSON 表单”当成万能——官方说它只覆盖简单单次 pass；复杂工作流仍要写 Temporal 代码（[[raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md#L48-L50]]）。
- **适用边界**：2025-12 时仍是早期实践；Docker-in-Docker on Temporal 等问题还在解决（[[raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md#L84-L90]]）。

### 关联实体 (Related Entities)
- 后继: [[entity/duolingo-agent-platform]]
- 相关: [[entity/vibe-coding-at-duolingo]]、[[entity/duolingo-ai-bug-fixing-agent]]
- 相关: [[entity/ai-productivity-in-pockets]]
