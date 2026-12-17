---
type: conclusion
claim: "改代码的 agent 评估要看 git diff 与仓库状态，而不是只看文字"
status: solid
confidence: fact
evidence_sources:
  - "[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L86-L89]]"
  - "[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L113-L123]]"
related_entities:
  - "[[entity/duolingo-agent-platform]]"
  - "[[entity/evaluation-first-design]]"
  - "[[entity/duolingo-ai-bug-fixing-agent]]"
falsification_condition: "若评估对象不是代码改动（如纯对话任务），diff 断言不适用，需要改用输出结构或人工评分。"
strongest_dissent: "diff 断言对合法但不同的实现过于脆弱；LLM-as-judge 能处理模糊情况，但多邻国说它只是可选，确定性的 grader 才是基础。"
updated: 2026-12-17
---

# 改代码的 agent 评估要看 diff

### 核心主张声明 (Claim Statement)
多邻国的 agent eval 不只读 agent 的文字输出，而是用真实场景跑 agent，捕获输出、改动文件和 git diff 来评分。

### 论证链条 (Chain of Reasoning)
1. **经验现象 (Observation)**：官方说对改代码的 agent，只问“输出听起来合理吗”不够，要知道它有没有做对改动（[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L86-L89]]）。
2. **机制演绎 (Deduction)**：eval case 用 graders：structured_output 查结构化字段；diff_assertions 查真实 repo diff（要求特定改动、拦截危险改动、限制改动文件数）；no_op_consistency 检查“说没改”与“实际改了”是否矛盾（[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L99-L120]]）。
3. **备选解释排除 (Alternative Rejection)**：官方明确说 deterministic graders 是 foundation，LLM-as-judge 只是可选补充；“评估要看 artifacts，不是 prose”（[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L122-L123]]）。

### 证伪条件与失效边界 (Falsification Boundary)
若评估对象不是代码改动（如纯对话任务），diff 断言不适用，需要改用输出结构或人工评分。

### 铁人反方论据 (Steel-man Counter-Argument)
diff 断言对合法但不同的实现过于脆弱；LLM-as-judge 能处理模糊情况，但多邻国说它只是可选，确定性的 grader 才是基础。

### 采纳代价与代偿 (Cost & Trade-offs)
需要维护 repo fixtures 与 eval cases；但 eval 本身跑在 Temporal 上，可与生产 agent 共享持久性与并行重试（[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L124-L128]]）。
