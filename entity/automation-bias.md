---
type: entity
category: concept
aliases:
  - 自动化偏见
  - 自动化偏差
  - Automation Bias
status: solid
created: 2026-12-17
updated: 2026-12-17
---

# 自动化偏见 (Automation Bias)

### 定义 (Definition)
人类审核员倾向于把自动化系统给出的警报或判断当作可信结论，而不主动寻找独立证据加以核实的系统性偏差。

### 核心机制与特征 (Mechanisms & Properties)
- 在 Duolingo English Test 的伪造警报实验中，校准指标持续高于 90% 的审核员仍接受了 50% 的伪造 copy-typing 警报；讲者认为这种接近抛硬币的比率是自动化偏见的强信号（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L78-L82]]）。
- 当“批准”被记录为真值，模型会更自信，人也会更加顺从，形成恶性循环（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L118-L124]]）。
- 它不是模型或人的能力不足：讲者强调问题不在模型也不在人，而在人机交互回路（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L84-L90]]）。

### 边界与典型误区 (Boundaries & Common Fallacies)
- **典型混淆**：50% 是实验中“伪造警报被接受的比例”，不是生产环境中 AI 误报作弊的比例；实验警报由研究者植入，原本的模型预测是阴性（[[raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L54-L56]]）。
- **适用边界**：具体比例来自 DET 的 copy-typing 信号实验；其他警报类型、其他组织是否同样严重需另行验证。

### 关联实体 (Related Entities)
- 相关概念: [[entity/cognitive-surrender]]、[[entity/rubber-stamp-review]]
- 案例: [[entity/duolingo-english-test-proctoring]]、[[entity/copy-typing-detection]]
- 对策: [[entity/discernment-oriented-interaction]]
