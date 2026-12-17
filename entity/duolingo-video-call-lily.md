---
type: entity
category: architecture
aliases:
  - Video Call with Lily
  - Lily 视频通话
  - 多邻国 AI 角色记忆
status: solid
created: 2026-12-17
updated: 2026-12-17
---

# Video Call with Lily（多邻国 AI 口语角色与记忆）

### 定义 (Definition)
多邻国 Video Call 功能里的 AI 口语对话角色 Lily：由 System 指令驱动、按四段式脚本推进对话，并用“List of Facts”事实清单在多次通话之间记住学习者。

### 核心机制与特征 (Mechanisms & Properties)
- **三角色 prompt 结构**：Assistant（Lily）按 System（学习设计师写的教练指令）与 User（学习者）互动；System 里包含 Lily 的人格与背景、卡住时怎么帮、CEFR 难度等（[[raw/documents/2025-04-22-video-call-lily-ai.md#L54-L56]]）。
- **四段式对话蓝图**：Opener（按 CEFR 轮换问候）→ First Question（定下本次话题）→ Conversation（自由来回）→ Closer（来回一定次数后 System 提醒“该走了”，防止通话无限拖长）（[[raw/documents/2025-04-22-video-call-lily-ai.md#L57-L71]]）。
- **记忆 = 事实清单**：通话结束后把 transcript 给 LLM，问“What important information have we learned about the User?”，抽出的信息加入 List of Facts；下次通话时这份清单作为 System 指令的一部分交给 Lily（[[raw/documents/2025-04-22-video-call-lily-ai.md#L74-L83]]）。
- **首问单独生成（Conversation Prep）**：电话铃响时先让 LLM 单独写第一问（受 CEFR 与指定词汇约束），再喂给 Main Conversation；官方说把首问和整通电话的指令混在一起会“overload the LLM”（[[raw/documents/2025-04-22-video-call-lily-ai.md#L90-L108]]、[[raw/documents/2025-04-22-video-call-lily-ai.md#L128-L132]]）。
- **通话中评估（Mid-Call Evaluation）**：System 根据学习者刚说的话判断——聊到 Lily 喜欢的东西要兴奋、出现不当内容直接挂断、学习者困惑就换说法；还加了“学习者是否想主导话题，如果是就忽略原计划”（[[raw/documents/2025-04-22-video-call-lily-ai.md#L136-L152]]）。
- **效果证据**：2026-03-30 官方研究摘要称，中级英语学习者用 Lily 练一个月后标准化口语测试进步更多，且报告更高信心；初学者用 Falstaff 版本也更好（[[raw/documents/2026-03-30-video-call-research-report.md#L22-L40]]）。

### 边界与典型误区 (Boundaries & Common Fallacies)
- **典型混淆**：不要把 Lily 的 List of Facts 记忆与通用 Personal Agent 的四层记忆架构（原始记录/笔记/wiki/上下文）混为一谈——多邻国公开的只是“抽取事实清单再注入指令”这一层（对照见 [[entity/personal-agent-memory-architecture]]）。
- **适用边界**：以上来自 2025-04-22 官方博客，是简化后的公开说明；List of Facts 如何存储、检索、编辑、删除，官方没有公开细节。视频通话本身是受控 prompt 结构，不是自主 agent。

### 关联实体 (Related Entities)
- 对比: [[entity/personal-agent-memory-architecture]]
- 相关: [[entity/evaluation-first-design]]、[[entity/duolingo-ai-first-transformation]]
- 相关: [[entity/duolingo-agent-platform]]
