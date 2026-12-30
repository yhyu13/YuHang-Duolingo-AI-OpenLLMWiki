---
type: conclusion
claim: "共享工作目录的多步调查 agent 应将中间发现落盘为文件，避免直接堆入 prompt 污染上下文"
status: guard
confidence: high-inference
scope_boundary: "限于单 worker 或共享工作目录的多步代码与工单调查 agent（如多邻国 AI STR Fix 的 Claude Agent SDK 模式）；跨独立 worker 实例执行的分布式 Temporal 多步活动不共享本地磁盘，需改用工作流状态或外部存储传递，且单步短任务无需文件落盘。"
evidence_sources:
  - "[[raw/documents/2026-11-04-ai-bug-fixing-agent.md#L22-L23]]"
  - "[[raw/documents/2025-12-04-building-ai-agent-feature-flags.md#L21-L21]]"
evidence_hashes:
  - "raw/documents/2026-11-04-ai-bug-fixing-agent.md#L22-L23:e4eda94362390069e79af1713d47c9ad17d4afe893492d70c68a10e80c150299"
  - "raw/documents/2025-12-04-building-ai-agent-feature-flags.md#L21-L21:b9a9e408ea3df056a3adadcea6ea1506369efd17811efb14cb2aa4baa10e0a23"
related_entities:
  - "[[entity/duolingo-ai-bug-fixing-agent]]"
  - "[[entity/duolingo-agent-platform]]"
falsification_condition: "在共享工作目录的多步代码调查基准任务中，将各步中间发现经结构化摘要直接放入 prompt，在同等上下文预算与成本下取得不低于文件落盘接力的定位与修复准确率。"
strongest_dissent: "本地文件接力强依赖共享文件系统，在多邻国跨 worker 的分布式 Temporal 活动中会因实例隔离而失效，且对短链路单步任务平增文件管理与清理成本。"
debate_ref: "debates/agent-context-belongs-in-files-not-prompts.md"
updated: 2026-12-30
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

### 三席辩论裁决摘要 (Pro-Forum Tribunal Verdict)
- **裁决状态**: `guard` (`epistemic_zone: truth_core`, `confidence: high-inference`)
- **适用边界 (scope_boundary`)**: 限于单 worker 或共享工作目录的多步代码与工单调查 agent（如多邻国 AI STR Fix 的 Claude Agent SDK 模式）；跨独立 worker 实例执行的分布式 Temporal 多步活动不共享本地磁盘，需改用工作流状态或外部存储传递，且单步短任务无需文件落盘。
- **辩论回执**: [[debates/agent-context-belongs-in-files-not-prompts.md]]
- **裁决理由**: Sustaining IND-01 (fatal) and IND-02 (scope_leak): under Law 1, #L28-L30 is stricken because it describes deterministic heuristic pre-filtering of raw tracking events and A/B experiments prior to LLM ingestion rather than comparing file-based state relay against prompt-based state passing. Under Law 2, absence of a controlled ablation against structured prompt state bars 'verified'. #L22-L23 supports an engineering context-hygiene 'guard' strictly bounded by Duolingo's own multi-worker Temporal filesystem isolation constraint (2025-12-04-building-ai-agent-feature-flags.md#L21).
