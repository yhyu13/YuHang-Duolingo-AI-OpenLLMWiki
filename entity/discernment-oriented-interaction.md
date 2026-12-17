---
type: entity
category: pattern
aliases:
  - 辨别力导向交互
  - 工程化交互
  - Interaction Design for Discernment
  - 为辨别力而设计
status: solid
created: 2026-12-17
updated: 2026-12-17
---

# 辨别力导向交互 (Discernment-Oriented Interaction)

### 定义 (Definition)
通过改造人机交互，使人类必须进行独立判断而不是只对模型输出点“批准”的设计模式；核心是把人从“验证者”重构为“调查员”。

### 核心机制与特征 (Mechanisms & Properties)
- DET 指南改动只做两件事：AI 信号只是初报，审核员是最终决策者；维持标记前必须在录像中找到独立证据（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L88-L96]]）。
- 该改动未改模型与界面，却让伪造警报的模型隐含拒绝率从 50% 升到 71%（讲者口述为 21% 增长，论文与官方笔记按端点计算为 21 个百分点）（[[raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L69-L71]]）。
- 讲者的具体手法：让用户以调查员身份确认假设；把写作反馈直接标在文本对应位置（绿/黄/红）；让编码 Agent 像初级开发者一样先对齐假设、拆分可审阅步骤，而不是丢来巨型 diff 或不停请求批准（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L140-L186]]）。
- 结构化的输入输出（表单、表格、标记式 UI）让反馈有精确对象，而不是对着一大段文字给笼统评价（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L232-L238]]）。

### 边界与典型误区 (Boundaries & Common Fallacies)
- **典型混淆**：交互改造不是“再加一层审批”或“换一个更好的模型”。讲者强调修复的是交互本身（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L94-L98]]）。
- **适用边界**：指南改动研究是前后对照而非同时随机分组，因果归因有限；写作导师与编码 Agent 的对比是设计示例，不是模型准确率提升的对照实验。

### 关联实体 (Related Entities)
- 要解决的问题: [[entity/rubber-stamp-review]]、[[entity/automation-bias]]
- 配套模式: [[entity/friction-and-review-gates]]、[[entity/interaction-feedback-data]]、[[entity/evaluation-first-design]]
