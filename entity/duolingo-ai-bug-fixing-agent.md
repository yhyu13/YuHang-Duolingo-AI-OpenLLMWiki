---
type: entity
category: tool
aliases:
  - AI STR Fix
  - 多邻国修 Bug Agent
status: solid
created: 2026-12-17
updated: 2026-12-17
---

# AI STR Fix（多邻国自动修 Bug Agent）

### 定义 (Definition)
多邻国 DevX AI 团队用 Claude Agent SDK 做的 bug 调查与修复 agent：为 Shake-to-Report (STR) 工单自动收集“AI context”，再让 agent 生成修复，把工程师从写修复转向验证与审查。

### 核心机制与特征 (Mechanisms & Properties)
- **起点不是一句 prompt**：先试 “Claude, fix this bug” 发现不行——修 bug 前工程师要先查日志、重建用户操作、看 A/B 实验、搜代码、复现、查近期 PR、找负责人（[[raw/documents/2026-11-04-ai-bug-fixing-agent.md#L15-L19]]）。
- **模型与输入**：Claude Agent SDK；Sonnet 处理多数任务，Opus 处理更难的；每个任务给 system prompt、user prompt、skills，以及含 Jira 工单信息和仓库副本的工作目录（[[raw/documents/2026-11-04-ai-bug-fixing-agent.md#L22-L22]]）。
- **中间发现写文件而不是塞 prompt**：每一步的发现写成工作目录里的文件，供后续 agent 复用，避免污染上下文窗口（[[raw/documents/2026-11-04-ai-bug-fixing-agent.md#L22-L23]]）。
- **先启发式预过滤**：用户事件、A/B 实验先按客户端/时间/重复度做启发式筛选，避免把 token 花在明显无关的数据上（[[raw/documents/2026-11-04-ai-bug-fixing-agent.md#L28-L30]]）。
- **自动补齐工程上下文**：相关代码文件、用户活动时间线、相关实验、相关 PR、复现步骤、可能负责的工程师；官方称推荐的前 3 个文件与修复 PR 改动的 3 个文件一致（[[raw/documents/2026-11-04-ai-bug-fixing-agent.md#L24-L36]]）。
- **逐步加环节**：自审（self-review）、Fix CI、实现前的 feature research、自动 beta build（[[raw/documents/2026-11-04-ai-bug-fixing-agent.md#L38-L43]]）。

### 边界与典型误区 (Boundaries & Common Fallacies)
- **典型混淆**：这不是“让模型直接写修复”的 agent；官方强调主要价值在把调查工作自动化，修完仍由工程师验证审查（[[raw/documents/2026-11-04-ai-bug-fixing-agent.md#L38-L38]]）。
- **适用边界**：面向多邻国内部 STR 工单与自家代码库；官方未公开成功率、token 成本与误修率。

### 关联实体 (Related Entities)
- 前置: [[entity/duolingo-agentic-workflows]]、[[entity/duolingo-agent-platform]]
- 相关: [[entity/human-in-the-loop]]、[[entity/evaluation-first-design]]
