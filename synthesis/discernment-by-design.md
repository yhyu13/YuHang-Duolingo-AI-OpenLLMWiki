---
type: synthesis
topic: "为辨别力而设计：推理、摩擦、评估与反馈数据的协同"
entities:
  - "[[entity/discernment-oriented-interaction]]"
  - "[[entity/friction-and-review-gates]]"
  - "[[entity/evaluation-first-design]]"
  - "[[entity/interaction-feedback-data]]"
  - "[[entity/cognitive-surrender]]"
status: solid
updated: 2026-12-17
---

# 为辨别力而设计：四项原则如何咬合

### 核心张力与权衡 (Core Tension & Trade-offs)
AI 产品追求吞吐与低摩擦，但 [[entity/cognitive-surrender]] 说明人类在顺畅交互中容易放弃思辨。讲者提出的核心张力是：有时问题不在模型，也不在缺少“更多人类监督”，而在于交互没有诱发所需推理。解法是工程化交互，而不是单纯加审批。

### 交互动力学分析 (Interaction Dynamics)
1. **工程化推理**：先问任务需要人类做出什么判断，再让 [[entity/discernment-oriented-interaction]] 把用户放到调查员位置；提前暴露假设，展示备选方案与取舍理由。
2. **把摩擦放对位置**：[[entity/friction-and-review-gates]] 要求摩擦与风险匹配——高风险处刻意减速，低监督对话保持无缝。
3. **交互即标签**：[[entity/interaction-feedback-data]] 把批准后的修改、删除、追问都视为信号，尤其要捕获 AI 提案与用户最终保留内容的 diff。
4. **评估先行**：[[entity/evaluation-first-design]] 要求在界面完成前定义成功指标与所需证据，反向约束交互设计。

### 模式矩阵 / 方案对比 (Matrix & Comparative Analysis)
| 维度 | 弱交互设计 | 辨别力导向设计 |
| --- | --- | --- |
| 推理 | 用户只验证结果 | 用户先建立证据、权衡取舍 |
| 摩擦 | 没有或到处都有 | 按风险与所需推理匹配 |
| 数据 | 只有批准/拒绝二元信号 | 修改 diff、分项判断、追问等结构化信号 |
| 评估 | 上线后再想怎么评 | 设计界面之前先定指标与数据 |

### 衍生原子推论 (Derived Conclusions)
- 见推论: [[conclusion/friction-matched-to-stakes]]
- 见推论: [[conclusion/capture-post-approval-diff]]
- 见推论: [[conclusion/evaluation-before-interface]]
