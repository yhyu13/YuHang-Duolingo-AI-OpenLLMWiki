---
type: entity
category: architecture
aliases:
  - DET 监考体系
  - Duolingo English Test Proctoring
  - DET AI 监考
status: solid
created: 2026-12-17
updated: 2026-12-17
---

# Duolingo English Test 监考体系 (DET Proctoring)

### 定义 (Definition)
Duolingo English Test（DET）的远程考试安全架构：把身份验证、锁定考试环境、AI 辅助监控与人类审核员对录像和 AI 信号的复核组合在一起。

### 核心机制与特征 (Mechanisms & Properties)
- DET 是在线、远程监考的高风险英语能力考试；讲者称当时全球有 6,000 多个项目认可 DET 成绩（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L58-L62]]）。
- 安全层包括身份验证、锁定测试环境、多种 AI 辅助监控（如 [[entity/copy-typing-detection]]、耳机检测），以及人类审核员复核录像与 AI 结果（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L60-L70]]）。
- 在伪造 copy-typing 警报实验中：审核员校准指标 >90%，却接受了 50% 的伪造警报；把指南改为“AI 只是初报、必须找独立证据”后，模型隐含拒绝率从 50% 升至 71%（[[raw/papers/2025-when-machines-mislead.md#L15-L21]]）。
- 代价与边界：同一指南修订也与真实警报拒绝率从 9% 升至 13% 相关（p = .003），存在减少假阳性与放过真阳性之间的权衡（[[raw/papers/2025-when-machines-mislead.md#L21-L21]]）。

### 边界与典型误区 (Boundaries & Common Fallacies)
- **典型混淆**：两项研究不是同时随机分组，而是相隔数月、不同场次的前后研究（Study 1：2025-01-30 至 02-13；Study 2：2025-07-15 至 07-31；每项 N=170），因此不能把全部变化单独归因于指南修订（[[raw/papers/2025-when-machines-mislead.md#L23-L23]]）。
- **适用边界**：结论属于 DET 的 copy-typing 场景；其他警报类型（异常动作、未授权设备、可疑声音）可能不同。

### 关联实体 (Related Entities)
- 组件: [[entity/copy-typing-detection]]
- 人的失效: [[entity/automation-bias]]、[[entity/rubber-stamp-review]]
- 设计教训: [[entity/discernment-oriented-interaction]]、[[entity/friction-and-review-gates]]
