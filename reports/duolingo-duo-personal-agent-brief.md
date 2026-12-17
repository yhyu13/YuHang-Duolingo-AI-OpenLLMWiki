# 多邻国 Duo / Personal Agent 公开资料检索简报

- **检索日期**: 2026-12-17
- **问题**: 多邻国的 Duo（多儿）Personal Agent 是怎么做的？
- **附带 B 站视频**: https://b23.tv/QflJby0 （BV1HWCtzkEki，《拆开 Personal Agent Memory 给你看哦》，UP 主「心晴九天」，2026-12-11，7:53）
  - **核对结论**: 该视频讲的是 Claude Code / Anthropic 的 Personal Agent 记忆架构，**与多邻国无关**（本地转写全文未出现“多邻国/Duolingo”）。转写存 raw/videos/2026-12-11-personal-agent-memory.md。

## 一句话结论

公开资料中没有多邻国名为 “Duo Personal Agent” 的单一系统或官方架构说明；能核实的是三条分开的线：

1. **Duo 通知个性化（2020）**：预写通知模板池 + bandit 算法选“今天发哪条”，用遗忘曲线控制重复；~2 亿条提醒 / 34 天。
2. **面向学习者的 AI 角色记忆（2025）**：Video Call with Lily —— 通话 transcript 交给 LLM 抽 “List of Facts”，下次通话作为 System 指令的一部分注入；另有 Conversation Prep 首问、Mid-Call Evaluation。
3. **面向内部工程的 agent 平台（2025–2026）**：AgentDefinition + Temporal AgentWorkflow（2026-08）；JSON 表单创建 agentic workflows、CodingAgent 封装 Codex CLI / Claude Code SDK（2025-12）；AI STR Fix 自动修 bug（2026-11）。

## 来源清单（Duolingo 官方博客）

| 日期 | 标题 | 链接 | 对应 raw |
| --- | --- | --- | --- |
| 2020-09-03 | “Hi, it’s Duo”: Meet the AI behind the meme | https://blog.duolingo.com/hi-its-duo-the-ai-behind-the-meme/ | raw/documents/2020-09-03-duo-notifications-bandit.md |
| 2025-04-22 | Get to know the AI behind every Video Call with Lily | https://blog.duolingo.com/ai-and-video-call/ | raw/documents/2025-04-22-video-call-lily-ai.md |
| 2025-12-04 | Building an AI agent to remove feature flags | https://blog.duolingo.com/buildingaiagents/ | raw/documents/2025-12-04-building-ai-agent-feature-flags.md |
| 2025-12-11 | Scaling Engineering with Agentic Workflows | https://blog.duolingo.com/agentic-workflows/ | raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md |
| 2026-03-30 | Research report: Our Video Call feature boosts learners’ speaking skills | https://blog.duolingo.com/video-call-research-report/ | raw/documents/2026-03-30-video-call-research-report.md |
| 2026-08-04 | How Duolingo Built a Production-Ready AI Agent Platform | https://blog.duolingo.com/production-ready-ai-agent-platform/ | raw/documents/2026-08-04-production-ready-ai-agent-platform.md |
| 2026-11-04 | How We Built an AI Agent to Fix Software Bugs | https://blog.duolingo.com/ai-bug-fixing-agent/ | raw/documents/2026-11-04-ai-bug-fixing-agent.md |

## 还没找到的

- 没有官方文章把 Duo 称为 “Personal Agent”，也没有公开的 Duo 记忆/长期记忆架构。
- Lily 的 List of Facts 如何存储、检索、编辑、删除，官方未公开。
- 内部 agent 平台的成功率、成本、失败案例未公开。

## 相关卡片

- 综合: [[synthesis/duolingo-duo-personal-agent]]
- 实体: [[entity/duo-notification-bandit]]、[[entity/duolingo-video-call-lily]]、[[entity/duolingo-agent-platform]]、[[entity/duolingo-agentic-workflows]]、[[entity/duolingo-ai-bug-fixing-agent]]、[[entity/personal-agent-memory-architecture]]
- 结论: [[conclusion/character-memory-is-extracted-facts-list]]、[[conclusion/agent-definition-should-separate-from-execution]]、[[conclusion/agent-evals-must-inspect-diffs-not-prose]]、[[conclusion/agentic-workflows-are-accessible-to-non-engineers]]、[[conclusion/raw-records-are-the-ground-truth-for-memory-correction]]、[[conclusion/agent-context-belongs-in-files-not-prompts]]
