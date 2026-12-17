---
type: conclusion
claim: "多邻国 AI 角色的记忆是抽取后的事实清单，不是模型自由回忆"
status: provisional
confidence: high-inference
evidence_sources:
  - "[[raw/documents/2025-04-22-video-call-lily-ai.md#L74-L83]]"
related_entities:
  - "[[entity/duolingo-video-call-lily]]"
  - "[[entity/personal-agent-memory-architecture]]"
falsification_condition: "若多邻国公开说明 Lily 使用向量检索或长期记忆库、而非 List of Facts 注入 System 指令，则本结论失效。"
strongest_dissent: "这是 2025-04 官方博客的简化说明；真实系统可能已升级为更复杂的记忆检索，List of Facts 只是对外解释。"
updated: 2026-12-17
---

# 多邻国 AI 角色的记忆是抽取后的事实清单

### 核心主张声明 (Claim Statement)
多邻国公开的 Lily 记忆机制是：通话结束后用 LLM 从 transcript 抽出关于用户的重要事实，加入 List of Facts，下次通话时作为 System 指令的一部分交给 Lily。

### 论证链条 (Chain of Reasoning)
1. **经验现象 (Observation)**：官方博客写道，Lily 挂断后把通话 transcript 给 LLM，问 “What important information have we learned about the User?”，抽出的信息加入 List of Facts（[[raw/documents/2025-04-22-video-call-lily-ai.md#L74-L78]]）。
2. **机制演绎 (Deduction)**：更新后的 List of Facts 成为下一次通话 System 给 Lily 的指令的一部分，例如“他们养了两只狗、学建筑、最爱吃 taco”（[[raw/documents/2025-04-22-video-call-lily-ai.md#L79-L83]]）。
3. **备选解释排除 (Alternative Rejection)**：这更像“抽取事实 + 注入提示”而非检索式记忆库——博客没有提到向量库、embedding 或按需检索。

### 证伪条件与失效边界 (Falsification Boundary)
若多邻国公开说明 Lily 使用向量检索或长期记忆库、而非 List of Facts 注入 System 指令，则本结论失效。

### 铁人反方论据 (Steel-man Counter-Argument)
这是 2025-04 官方博客的简化说明；真实系统可能已升级为更复杂的记忆检索，List of Facts 只是对外解释。

### 采纳代价与代偿 (Cost & Trade-offs)
List of Facts 简单、可控，但把所有事实塞进每次通话的指令，事实多了会膨胀并可能过时；通用 Personal Agent 的四层架构（原始记录→笔记→wiki→上下文）提供了另一条路（[[entity/personal-agent-memory-architecture]]）。
