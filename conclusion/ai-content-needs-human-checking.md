---
type: conclusion
claim: "AI 生成教学内容必须保留人工检查与筛选，不能按 demo 质量推断批量质量"
status: solid
confidence: high-inference
evidence_sources:
  - "[[raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L414-L430]]"
related_entities:
  - "[[entity/ai-productivity-in-pockets]]"
  - "[[entity/human-in-the-loop]]"
  - "[[entity/evaluation-first-design]]"
falsification_condition: "若批量生成配合自动验证能在无人复核下稳定达到同等质量，则本结论失效。"
strongest_dissent: "人工检查成本高、难扩展；自动评估与模型自我校验可能最终替代大部分人工筛选。"
updated: 2026-12-17
---

# AI 生成教学内容必须保留人工检查与筛选

### 核心主张声明 (Claim Statement)
AI 生成的教学内容不能按单个 demo 的质量推断批量质量；多邻国 CEO 说批量做 100 个故事可能只有 30 个可用，仍需人工检查、抽检与筛选。

### 论证链条 (Chain of Reasoning)
1. **经验现象 (Observation)**：CEO 说 demo 里的故事总是看起来很好，但批量做 100 个时只有约 30 个是好的，其余需要人检查与选择（[[raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L414-L430]]）。
2. **机制演绎 (Deduction)**：教学内容直接面向学习者，质量不稳会损害学习效果与品牌；人工检查、抽检是当前的质量闸门（[[raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L426-L430]]）。
3. **备选解释排除 (Alternative Rejection)**：这不是“模型再大一点就好”的简单问题——CEO 明确说 AI 在叙事生成上时好时坏，且会产出不合理内容。

### 证伪条件与失效边界 (Falsification Boundary)
若批量生成加自动验证能在无人复核下稳定达到同等质量，则本结论失效。

### 铁人反方论据 (Steel-man Counter-Argument)
人工检查成本高、难扩展；随着模型进步与自动评估成熟，人工筛选的比例可能大幅下降。

### 采纳代价与代偿 (Cost & Trade-offs)
需要保留内容审核/抽检团队与流程，并接受 AI 生成只覆盖部分产能；同时应投资自动评估来减少人工负担。
