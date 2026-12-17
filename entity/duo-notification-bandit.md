---
type: entity
category: tool
aliases:
  - Duo 通知 Bandit
  - Duolingo notification bandit
  - Hi, it's Duo
status: solid
created: 2026-12-17
updated: 2026-12-17
---

# Duo 通知个性化 Bandit (Duo Notification Bandit)

### 定义 (Definition)
多邻国用 bandit 算法为每个学习者挑选每日练习提醒的 AI 系统（KDD 2020 论文）：从预写通知模板池里选“最可能让该学习者完成一节课”的那条。

### 核心机制与特征 (Mechanisms & Properties)
- **模板池 + 实验**：通知是预写模板，按学习语言、连续打卡天数等因素个性化；新模板先在小比例学习者上实验，好的才进池（[[raw/documents/2020-09-03-duo-notifications-bandit.md#L26-L28]]）。
- **Bandit 选择**：把每条通知当作老虎机选项，“收益”是学习者收到后完成一节课；算法从历史选择中学习（[[raw/documents/2020-09-03-duo-notifications-bandit.md#L32-L35]]）。
- **数据规模**：分析 34 天内约 2 亿条练习提醒；只在同一类学习者之间比较通知，避免给特定人群设计的通知占便宜（[[raw/documents/2020-09-03-duo-notifications-bandit.md#L37-L41]]）。
- **反“新鲜感”**：新通知会因新奇而有效，所以把最近已发过的提醒降权，并用和单词学习相同的遗忘曲线控制重复间隔（[[raw/documents/2020-09-03-duo-notifications-bandit.md#L42-L45]]）。
- **工程**：AWS Kinesis Firehose + Spark，处理每周数千万条记录（[[raw/documents/2020-09-03-duo-notifications-bandit.md#L46-L53]]）。

### 边界与典型误区 (Boundaries & Common Fallacies)
- **典型混淆**：这是“选哪条预写通知”的算法，不是生成内容的 LLM，也不是 2025 年后的 Video Call 角色；不要把它当成“Duo Personal Agent”的全部。
- **适用边界**：2020 年公开的系统；之后是否更换算法官方未在这篇博客更新。

### 关联实体 (Related Entities)
- 相关: [[entity/birdbrain-adaptive-learning]]、[[entity/duolingo-video-call-lily]]
- 相关: [[entity/duolingo-ai-first-transformation]]
