---
type: entity
category: tool
aliases:
  - 复制打字检测
  - Copy-Typing Detection
  - 打字模式检测
status: solid
created: 2026-12-17
updated: 2026-12-17
---

# 复制打字检测 (Copy-Typing Detection)

### 定义 (Definition)
Duolingo English Test 用来区分“照抄外部材料打字”和“自己构思打字”的 AI 检测器：它分析击键动态的异常，把可疑场次标记给人类审核员复核。

### 核心机制与特征 (Mechanisms & Properties)
- 人在转写与构思时的打字模式不同；该定制模型衡量击键行为异常（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L64-L68]]）。
- 配套论文描述其模型为 1D 卷积层加 Transformer 编码器的序列模型，用于区分有机打字与转写打字（[[raw/papers/2025-keystroke-analysis.md#L10-L10]]）。
- 模型被设计得保守，优先考虑考生公平；警报不自动生效，而是交给受训的人类审核员复核（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L68-L70]]）。
- 讲者称误报率约 1%；论文表述为：在没有人工验证的情况下，非 copy-typing 场次的假阳性率约为 1%，代表假阳性上界（[[raw/papers/2025-when-machines-mislead.md#L14-L14]]）。

### 边界与典型误区 (Boundaries & Common Fallacies)
- **典型混淆**：不要把 1% 误报率与“50% 伪造警报被接受”混为一谈。前者是模型在无人工验证时的估计上界，后者是审核员在实验中的行为比例，二者测的不是同一件事（[[raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L54-L56]]）。
- **适用边界**：数字来自演讲与单篇论文，属于特定时期的 DET copy-typing 场景，不应直接外推为其他检测器的稳定生产指标。

### 关联实体 (Related Entities)
- 所属系统: [[entity/duolingo-english-test-proctoring]]
- 人的失效: [[entity/automation-bias]]
- 交互改造: [[entity/discernment-oriented-interaction]]
