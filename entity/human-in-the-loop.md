---
type: entity
category: concept
aliases:
  - 人在回路
  - 人类在环
  - Human-in-the-Loop
  - HITL
status: solid
created: 2026-12-17
updated: 2026-12-17
---

# 人在回路 (Human-in-the-Loop)

### 定义 (Definition)
一种让人类参与自动化系统的运行、监督或决策的框架：在最简线性流程里，模型给出输出，人类查看后做出决定，以补足自动化在准确性、安全性或伦理判断上的不足。

### 核心机制与特征 (Mechanisms & Properties)
- 人类的职责是确保准确、安全或合乎伦理的决策（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L30-L34]]）。
- 最简流程图是“模型输出 → 人类 → 决策”；真实系统还应把人类决策产生的数据反馈给评估和下一轮模型（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L100-L104]]）。
- 人类在场不等于人类在思考：如果交互只要求点击批准，审核会退化为 [[entity/rubber-stamp-review]]，并与 [[entity/cognitive-surrender]]、[[entity/automation-bias]] 叠加。

### 边界与典型误区 (Boundaries & Common Fallacies)
- **典型混淆**：不要与“界面上有一个批准按钮”混为一谈。按钮只提供动作，不保证独立判断；真正的目标是 [[entity/discernment-oriented-interaction]]。
- **适用边界**：高风险决策需要明确人类必须独立确立什么证据；低风险、低监督的对话产品未必需要重闸门（见 [[entity/friction-and-review-gates]]）。

### 关联实体 (Related Entities)
- 失效机制: [[entity/cognitive-surrender]]、[[entity/automation-bias]]、[[entity/rubber-stamp-review]]
- 设计对策: [[entity/discernment-oriented-interaction]]、[[entity/interaction-feedback-data]]
- 案例: [[entity/duolingo-english-test-proctoring]]
