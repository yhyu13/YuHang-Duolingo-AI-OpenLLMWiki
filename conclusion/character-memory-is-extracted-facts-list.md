---
type: conclusion
claim: "据 2025-04 官方披露，Video Call with Lily 跨通话记忆靠通话后抽取事实清单注入下次 System 指令"
status: conditional
confidence: high-inference
scope_boundary: "严格限于 2025-04-22 多邻国官方大众向博客公开说明的 Video Call with Lily 记忆机制；不推及 Video Calls with Falstaff 等其他 AI 角色、学习者常规练习统计记忆模型或 2025-04 之后的版本演进，且该简化科普不排除后台在注入 System 指令前对 List of Facts 做去重、容量裁剪或相关性筛选。"
evidence_sources:
  - "[[raw/documents/2025-04-22-video-call-lily-ai.md#L69-L83]]"
  - "[[raw/documents/2026-03-30-video-call-research-report.md#L21-L23]]"
  - "[[raw/documents/2025-04-22-video-call-lily-ai.md#L74-L83]]"
evidence_hashes:
  - "raw/documents/2025-04-22-video-call-lily-ai.md#L69-L83:8858392c7acd89ae7c67739173bacf52361b6d0c835bdeaf0ebd3b4525f75000"
  - "raw/documents/2026-03-30-video-call-research-report.md#L21-L23:f35d958d3a6d2ef1eaa33ea5698189f30961ad85c703afe7a28478ce09f81ec8"
  - "raw/documents/2025-04-22-video-call-lily-ai.md#L74-L83:451bd79bd334b2609d579094ba66d0c7313082c517f7c4a7e42d3273694c719a"
related_entities:
  - "[[entity/duolingo-video-call-lily]]"
  - "[[entity/personal-agent-memory-architecture]]"
falsification_condition: "多邻国官方工程文档证实 2025-04 生产版 Video Call with Lily 并未采用通话结束后由 LLM 从转录抽取用户事实清单并写入下次通话 System 指令的机制（例如实际直接拼接原始历史转录或无跨会话事实抽取）。"
strongest_dissent: "2025-04 官方博客属面向大众学习者的简化科普（大量使用拟人化表述与“[etc]”省略），当高频学习者累积数百次通话事实后，若后台完全不存在去重、预算上限裁剪或按需检索过滤而全量直塞 System 提示，将导致提示过载与生成质量退化。"
debate_ref: "debates/character-memory-is-extracted-facts-list.md"
updated: 2026-12-30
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

### 三席辩论裁决摘要 (Pro-Forum Tribunal Verdict)
- **裁决状态**: `conditional` (`epistemic_zone: truth_core`, `confidence: high-inference`)
- **适用边界 (scope_boundary`)**: 严格限于 2025-04-22 多邻国官方大众向博客公开说明的 Video Call with Lily 记忆机制；不推及 Video Calls with Falstaff 等其他 AI 角色、学习者常规练习统计记忆模型或 2025-04 之后的版本演进，且该简化科普不排除后台在注入 System 指令前对 List of Facts 做去重、容量裁剪或相关性筛选。
- **辩论回执**: [[debates/character-memory-is-extracted-facts-list.md]]
- **裁决理由**: Sustaining IND-01 (fatal) and IND-02 (scope_leak): under Law 2, inflating an April 2025 blog post about Video Call with Lily to cover all Duolingo AI characters across all time fails against other shipped characters such as Video Calls with Falstaff (2026-03-30#L21-L23) and continuous learner statistical modeling. Furthermore, because the April 2025 post is an explicitly simplified consumer overview (#L69-L71, #L101), silence on vector retrieval or fact-list pruning cannot prove absence of backend filtering prior to System-prompt injection. Narrowed to a dated, feature-specific 'conditional' claim with a non-dichotomous falsification condition.
