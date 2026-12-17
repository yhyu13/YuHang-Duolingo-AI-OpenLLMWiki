---
type: synthesis
topic: "多邻国的 Duo / Personal Agent 是怎么做的：公开资料拼图"
entities:
  - "[[entity/duo-notification-bandit]]"
  - "[[entity/duolingo-video-call-lily]]"
  - "[[entity/duolingo-agent-platform]]"
  - "[[entity/duolingo-agentic-workflows]]"
  - "[[entity/personal-agent-memory-architecture]]"
  - "[[entity/evaluation-first-design]]"
status: provisional
updated: 2026-12-17
---

# 多邻国的 Duo / Personal Agent 是怎么做的

### 核心张力与权衡 (Core Tension & Trade-offs)
公开检索没有找到多邻国名为“Duo Personal Agent”的单一系统或架构文档。可核实的是三条分开的线：Duo 通知选择算法（2020，[[entity/duo-notification-bandit]]）、面向学习者的 AI 角色 Video Call with Lily 及其 List of Facts 记忆（2025，[[entity/duolingo-video-call-lily]]）、面向内部工程的 agent 平台与 agentic workflows（2025–2026，[[entity/duolingo-agent-platform]]、[[entity/duolingo-agentic-workflows]]）。把它们当成一个“个人 agent”会混淆“角色人格/记忆”与“内部自动化平台”两种完全不同的系统。

### 交互动力学分析 (Interaction Dynamics)
- **面向学习者**：Duo 的“人格”来自预写文案池 + bandit 选择（[[raw/documents/2020-09-03-duo-notifications-bandit.md#L26-L35]]）；Lily 的“记忆”来自通话结束后 LLM 抽取的 List of Facts，下次通话作为 System 指令的一部分（[[raw/documents/2025-04-22-video-call-lily-ai.md#L74-L83]]）。
- **面向内部工程**：agent 定义进 registry，Temporal 的 AgentWorkflow 负责执行、重试、观测与评估；员工用 JSON 表单创建 agentic workflow（[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L23-L58]]、[[raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md#L36-L47]]）。
- **对照通用记忆架构**：第三方视频里的四层记忆（原始记录 → 笔记 → wiki → 上下文）比多邻国公开的 List of Facts 更复杂；多邻国没有公开原始记录留存、记忆编辑/删除等细节（[[entity/personal-agent-memory-architecture]]）。
- **共同点**：两者都把“评估/验证”放在关键位置——多邻国 agent 平台用 diff 断言与仓库状态做 eval（[[entity/evaluation-first-design]]）。

### 模式矩阵 / 方案对比 (Matrix & Comparative Analysis)
| 问题 | 多邻国公开做法 | 证据强度 |
| --- | --- | --- |
| Duo 怎么决定发什么通知 | 预写模板池 + bandit 选择 + 遗忘曲线控制重复 | 官方博客（2020）+ KDD 论文 |
| Lily 怎么记住你 | 通话 transcript → LLM 抽 List of Facts → 下次注入 System 指令 | 官方博客（2025-04-22） |
| 内部 agent 怎么跑 | AgentDefinition + Temporal AgentWorkflow；evals 用 diff 断言 | 官方博客（2026-08-04） |
| 非工程师怎么造 agent | JSON 表单 → 内部工具列表；CodingAgent 封装 Codex CLI / Claude Code SDK | 官方博客（2025-12-11） |
| 通用 Personal Agent 记忆 | 原始记录/笔记/wiki/上下文四层 + 后台整理 | 第三方视频（2026-12-11），非多邻国 |

### 衍生原子推论 (Derived Conclusions)
- 见推论: [[conclusion/character-memory-is-extracted-facts-list]]
- 见推论: [[conclusion/agent-definition-should-separate-from-execution]]
- 见推论: [[conclusion/agent-evals-must-inspect-diffs-not-prose]]
- 见推论: [[conclusion/agentic-workflows-are-accessible-to-non-engineers]]
- 见推论: [[conclusion/raw-records-are-the-ground-truth-for-memory-correction]]
- 见推论: [[conclusion/agent-context-belongs-in-files-not-prompts]]
