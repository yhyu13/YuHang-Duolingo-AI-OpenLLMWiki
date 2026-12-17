---
type: entity
category: concept
aliases:
  - Personal Agent Memory
  - 个人智能体记忆架构
  - Agent 记忆四层
status: provisional
created: 2026-12-17
updated: 2026-12-17
---

# 个人智能体记忆架构 (Personal Agent Memory Architecture)

### 定义 (Definition)
一种以“离原话多远”分层的个人智能体记忆框架：原始记录 → 笔记 → wiki 知识页 → 每次开工放进上下文的摘要块，外加后台整理（Dreaming/AutoDream）。

### 核心机制与特征 (Mechanisms & Properties)
- **四层结构**：最底层是原始记录（会话里发生过的所有事）；往上是 agent 挑出的笔记；再往上是按主题编好的 wiki；最上面是每次开工直接放进 context 的一小块；外面一圈是 agent 闲时回头整理（[[raw/videos/2026-12-11-personal-agent-memory.md#L45-L56]]、[[raw/videos/2026-12-11-personal-agent-memory.md#L137-L163]]）。
- **原始记录是改错依据**：笔记和 wiki 都是 agent 理解过的东西，理解可能偏；只有原始记录记得实际发生的事，笔记记错要靠它来对（[[raw/videos/2026-12-11-personal-agent-memory.md#L63-L68]]）。
- **写入**：早期源码里有四种记忆类型（身份与偏好、纠正与认可、项目背景、外部资料）；现在建议告诉模型“记忆是拿来干嘛的”就够，但要让它把依据写进笔记（[[raw/videos/2026-12-11-personal-agent-memory.md#L77-L115]]、[[raw/videos/2026-12-11-personal-agent-memory.md#L224-L233]]）。
- **整理**：AutoDream 在“距上次整理 24 小时且又攒够 5 次会话”后后台跑一遍：读目录、翻最近会话、合并重复、把相对日期改成绝对日期、删掉与源码对不上的；Claude App Pro 与托管版 Dreams 已上线类似整理（[[raw/videos/2026-12-11-personal-agent-memory.md#L137-L163]]）。
- **检索**：memory.md 目录每次加载（上限 200 行 / 25k token），具体记忆文件不全塞，先按描述挑最相关的约 5 个再加载；超过一天的记忆会附一句“用前先验证”（[[raw/videos/2026-12-11-personal-agent-memory.md#L203-L221]]）。
- **安全与删除**：除了白名单沙箱，还要防外部内容里的指令被写成记忆；可把记忆设为只读、每条笔记标出处；删除时顺着出处删（[[raw/videos/2026-12-11-personal-agent-memory.md#L237-L276]]）。

### 边界与典型误区 (Boundaries & Common Fallacies)
- **典型混淆**：这是第三方视频对 Claude Code / Anthropic 记忆设计的解读，**不是多邻国的系统**；多邻国公开的 Lily 记忆只到“List of Facts”一层（[[entity/duolingo-video-call-lily]]）。
- **适用边界**：转写有识别误差（如“圆码”=源码、“绘画”=会话、“OPPO”=Opus），引用前应对照原视频；部分数据来自视频转述的实验，未在本库独立复核。

### 关联实体 (Related Entities)
- 对比: [[entity/duolingo-video-call-lily]]
- 相关: [[entity/human-in-the-loop]]、[[entity/evaluation-first-design]]
