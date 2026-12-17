---
type: entity
category: architecture
aliases:
  - 多邻国国际象棋课程
  - Duolingo Chess Course
  - 多邻国象棋
status: solid
created: 2026-12-17
updated: 2026-12-17
---

# 多邻国国际象棋课程 (Duolingo Chess)

### 定义 (Definition)
多邻国从语言学习扩展出的国际象棋课程：两名原本不懂国际象棋、非工程师（但有一定技术知识）的员工用 AI 编程在约 6 个月内做出课程与可玩原型，随后由工程师接入正式 App。

### 核心机制与特征 (Mechanisms & Properties)
- **起因**：两名员工自己想学棋并向 CEO 提议；CEO 起初拒绝，后来听危地马拉教育部长说想给每个学生发棋盘训练逻辑思维，才同意（[[raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L212-L236]]）。
- **过程**：两人先学棋并做市场调研，下载 Cursor 做棋题原型；发现 AI 不擅长生成棋题后，用在线棋题数据库训练/改进，随后不断做移动端原型给 CEO 试玩，直到获准上线（[[raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L265-L285]]）。
- **结果**：约 6 个月完成课程与原型（[[raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L199-L211]]）；CEO 称其成为增长最快的课程，访谈时约 700 万日活用户学棋（[[raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L237-L241]]）。
- **生产化**：最终进入 App 的版本有工程师参与（[[raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L204-L207]]）。

### 边界与典型误区 (Boundaries & Common Fallacies)
- **典型混淆**：标题说的“2 人 6 个月”不是两个人独立交付生产系统：两人有技术基础，且最终版由工程师接手。
- **适用边界**：数字来自 CEO 口述、未经独立审计；成功也受题材影响——CEO 说国际象棋比数学更有吸引力（[[raw/videos/2026-04-10-duolingo-ceo-ai-interview.md#L288-L292]]），不能全归因于 AI。

### 关联实体 (Related Entities)
- 生产方式: [[entity/vibe-coding-at-duolingo]]
- 质量与局限: [[entity/ai-productivity-in-pockets]]
- 设计参照: [[entity/friction-and-review-gates]]
