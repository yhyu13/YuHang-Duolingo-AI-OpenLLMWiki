---
type: conclusion
claim: "agent 调查的中间发现应写成文件，而不是全堆在 prompt 里"
status: solid
confidence: high-inference
evidence_sources:
  - "[[raw/documents/2026-11-04-ai-bug-fixing-agent.md#L22-L23]]"
  - "[[raw/documents/2026-11-04-ai-bug-fixing-agent.md#L28-L30]]"
related_entities:
  - "[[entity/duolingo-ai-bug-fixing-agent]]"
  - "[[entity/duolingo-agent-platform]]"
falsification_condition: "若任务只有单步、无需跨步骤复用上下文，写文件的收益就不明显。"
strongest_dissent: "写文件增加了文件管理与清理成本；对于短任务，直接放进 prompt 更简单。"
updated: 2026-12-17
---

# agent 的中间发现应写成文件

### 核心主张声明 (Claim Statement)
多邻国的 AI STR Fix 把每一步调查发现写成工作目录里的文件，而不是全塞进 prompt，让后续 agent 复用又不污染上下文窗口。

### 论证链条 (Chain of Reasoning)
1. **经验现象 (Observation)**：官方说每个任务给 system prompt、user prompt、skills 和含工单与仓库的工作目录；随着进度推进，把每一步发现作为文件写入工作目录（不是 prompt）（[[raw/documents/2026-11-04-ai-bug-fixing-agent.md#L22-L23]]）。
2. **机制演绎 (Deduction)**：这样后续 agent 能在前一步成果上继续，而不必把全部历史塞进上下文窗口；类似工程师把调查所得带到下一步。
3. **备选解释排除 (Alternative Rejection)**：同时官方用启发式预过滤（只保留相关客户端/后端事件、按时间与重复度折叠）避免把 token 花在无关数据上（[[raw/documents/2026-11-04-ai-bug-fixing-agent.md#L28-L30]]），说明上下文预算是被认真对待的约束。

### 证伪条件与失效边界 (Falsification Boundary)
若任务只有单步、无需跨步骤复用上下文，写文件的收益就不明显。

### 铁人反方论据 (Steel-man Counter-Argument)
写文件增加了文件管理与清理成本；对于短任务，直接放进 prompt 更简单。

### 采纳代价与代偿 (Cost & Trade-offs)
需要约定工作目录结构与文件命名；换来的是可追溯的调查记录与更干净的上下文。
