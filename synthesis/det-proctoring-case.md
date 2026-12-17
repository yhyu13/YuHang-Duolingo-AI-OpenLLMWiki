---
type: synthesis
topic: "DET 伪造警报实验：高风险监考中的人机判断与权衡"
entities:
  - "[[entity/duolingo-english-test-proctoring]]"
  - "[[entity/copy-typing-detection]]"
  - "[[entity/automation-bias]]"
  - "[[entity/discernment-oriented-interaction]]"
  - "[[entity/friction-and-review-gates]]"
status: solid
updated: 2026-12-17
---

# DET 伪造警报实验：案例综合

### 核心张力与权衡 (Core Tension & Trade-offs)
在 [[entity/duolingo-english-test-proctoring]] 这类高风险考试里，假阳性会冤枉考生，假阴性会放过作弊。[[entity/copy-typing-detection]] 被刻意设计得保守（讲者称约 1% 误报率），并把警报交给人类审核员；但实验显示，即使校准指标 >90% 的审核员也会受 [[entity/automation-bias]] 影响，接受 50% 的伪造警报。

### 交互动力学分析 (Interaction Dynamics)
- 实验在真实通过认证的场次中植入伪造 copy-typing 警报，审核员不知情，按日常流程复核（[[raw/papers/2025-when-machines-mislead.md#L15-L19]]）。
- 指南修订（AI 只是初报、必须找到独立证据）没有改模型和界面，却把伪造警报的模型隐含拒绝率从 50% 提高到 71%，同时真实警报拒绝率从 9% 升至 13%（[[raw/papers/2025-when-machines-mislead.md#L20-L21]]）。
- 这说明 [[entity/discernment-oriented-interaction]] 与 [[entity/friction-and-review-gates]] 能在模型不变时改变人的决策；但也暴露了假阳性与假阴性的权衡。

### 模式矩阵 / 方案对比 (Matrix & Comparative Analysis)
| 维度 | Study 1（原指南） | Study 2（修订指南） |
| --- | --- | --- |
| 时间 | 2025-01-30 至 02-13 | 2025-07-15 至 07-31 |
| 伪造警报拒绝率 | 50% | 71% |
| 真实警报拒绝率 | 9% | 13% |
| 审核员角色 | 验证 AI 信号 | 调查员：必须找独立证据 |

> 注意：两项研究使用不同场次且相隔数月，并非同时随机分组；每项 N=170。完整局限见 [[raw/papers/2025-when-machines-mislead.md#L23-L23]]。

### 衍生原子推论 (Derived Conclusions)
- 见推论: [[conclusion/require-independent-evidence]]
- 见推论: [[conclusion/separate-detection-from-policy]]
- 见推论: [[conclusion/human-review-is-not-discernment]]
