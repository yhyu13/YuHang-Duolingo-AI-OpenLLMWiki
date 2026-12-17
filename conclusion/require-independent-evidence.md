---
type: conclusion
claim: "把 AI 警报降为初报并要求独立证据，可显著提高伪造警报拒绝率"
status: solid
confidence: high-inference
evidence_sources:
  - "[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L88-L96]]"
  - "[[raw/papers/2025-when-machines-mislead.md#L15-L21]]"
  - "[[raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L69-L71]]"
related_entities:
  - "[[entity/discernment-oriented-interaction]]"
  - "[[entity/automation-bias]]"
  - "[[entity/duolingo-english-test-proctoring]]"
  - "[[entity/friction-and-review-gates]]"
falsification_condition: "若随机分组的前瞻实验显示，仅改变证据要求无法提高伪造警报拒绝率，或提升幅度在统计上不可区分于零，则该结论失效。"
strongest_dissent: "两项研究使用不同场次、相隔数月，指南变化不是唯一变量；且真实警报拒绝率也从 9% 升至 13%，存在放过真实作弊的代价。"
updated: 2026-12-17
---

# 要求独立证据能显著提高伪造警报拒绝率

### 核心主张声明 (Claim Statement)
把 AI 信号降级为“初步警报”，并要求审核员在维持标记前找到独立证据，可以显著提高对伪造警报的拒绝率——而且不需要改模型或界面。

### 论证链条 (Chain of Reasoning)
1. **经验现象 (Observation)**：指南修订后，伪造警报的模型隐含拒绝率从 50% 升到 71%（β1 = 0.880, p = .001）；真实警报拒绝率也从 9% 升至 13%（p = .003）（[[raw/papers/2025-when-machines-mislead.md#L20-L21]]）。
2. **机制演绎 (Deduction)**：要求独立证据把审核员的任务从“确认模型输出”改成“调查证据是否支持指控”，直接针对 [[entity/automation-bias]]，属于 [[entity/discernment-oriented-interaction]] 的最小可行改造（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L88-L96]]）。
3. **备选解释排除 (Alternative Rejection)**：讲者明确说明未改模型和界面；变化来自指南文案与决策框架（[[raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L69-L71]]）。

### 证伪条件与失效边界 (Falsification Boundary)
若同时随机分组的前瞻实验显示，仅改变证据要求不能提升伪造警报拒绝率，或提升幅度统计上不显著，则本结论失效。该结论也不能保证真实警报不受影响——数据已显示真实警报拒绝率同时上升。

### 铁人反方论据 (Steel-man Counter-Argument)
两项研究使用不同批次场次、相隔数月，期间可能有其他未观测变化；因果不能完全归于指南修订。此外，更严格的要求会让审核员更容易拒绝真实警报，把假阳性问题转成假阴性问题。

### 采纳代价与代偿 (Cost & Trade-offs)
必须接受假阳性与假阴性之间的权衡，并持续监测真实警报的拒绝率；指南修订成本低，但需要培训与监督，否则可能只是把橡皮图章换成过度拒绝。
