---
type: conclusion
claim: "修改代码的 agent 评估必须核验实际仓库 diff 与状态一致性，不可仅采信模型文本自述"
status: guard
confidence: high-inference
scope_boundary: "适用于修改代码仓库的 agent 离线与回归评估（如多邻国平台的 diff_assertions 与 no_op_consistency 确定性评分器）；精确文本 diff 过脆时需配合可选 LLM-as-judge，且静态 diff 检查不能替代编译、pre-commit 与 CI 单测执行验证；非代码工件任务不适用。"
evidence_sources:
  - "[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L86-L89]]"
  - "[[raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L113-L123]]"
  - "[[raw/documents/2025-12-04-building-ai-agent-feature-flags.md#L38-L38]]"
evidence_hashes:
  - "raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L86-L89:d07bf904193132912ba1fa30200c713c493b81844e1be38b152f0936d09a0a23"
  - "raw/documents/2026-08-04-production-ready-ai-agent-platform.md#L113-L123:2c3b02ac1520a17150c441cf18253094d32929b1128a1c00a5575759e5031c49"
  - "raw/documents/2025-12-04-building-ai-agent-feature-flags.md#L38-L38:ecf6eb72a4e039e1ea10ff66f617bcde044393ec6b48865b13d4429133270657"
related_entities:
  - "[[entity/duolingo-agent-platform]]"
  - "[[entity/evaluation-first-design]]"
  - "[[entity/duolingo-ai-bug-fixing-agent]]"
falsification_condition: "在生产级改代码 agent 评估集中，仅依赖构建后 CI/单元测试执行退出码（不设静态 git diff 断言）或仅核验结构化输出（实测自述与仓库状态零背离）即可达到不低于 diff 检查的缺陷检出率且误杀率更低。"
strongest_dissent: "静态文本 diff 断言对语义等价的合法重构过于脆弱，且无法验证改动能否通过编译与运行期测试，单独作为主判据易产生假阴性或漏掉运行期错误。"
debate_ref: "debates/agent-evals-must-inspect-diffs-not-prose.md"
updated: 2026-12-30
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

### 三席辩论裁决摘要 (Pro-Forum Tribunal Verdict)
- **裁决状态**: `guard` (`epistemic_zone: truth_core`, `confidence: high-inference`)
- **适用边界 (scope_boundary`)**: 适用于修改代码仓库的 agent 离线与回归评估（如多邻国平台的 diff_assertions 与 no_op_consistency 确定性评分器）；精确文本 diff 过脆时需配合可选 LLM-as-judge，且静态 diff 检查不能替代编译、pre-commit 与 CI 单测执行验证；非代码工件任务不适用。
- **辩论回执**: [[debates/agent-evals-must-inspect-diffs-not-prose.md]]
- **裁决理由**: Sustaining IND-01 (fatal) and IND-02 (scope_leak): under Law 2, a single qualitative platform post without quantitative false-positive prose telemetry—and with explicit admissions that static diff assertions are brittle (#L122) and do not replace CI/unit-test execution (2025-12-04-building-ai-agent-feature-flags.md#L38)—cannot stand as an unconditional 'verified' fact. Ruled 'guard' (confidence='high-inference') with Counsel's tautological falsifier replaced by a testable execution-gate / empirical-divergence falsification condition.
