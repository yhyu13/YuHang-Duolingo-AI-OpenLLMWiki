---
type: conclusion
claim: "DET 顺序准实验中修订指南要求视频佐证后总体假警报拒绝率升至 71%，伴真警报拒率升至 13%"
status: conditional
confidence: fact
scope_boundary: "限定于 DET 2025 跨月非随机顺序对比（Study 1: 01-30~02-13 与 Study 2: 07-15~07-31，各 N=170，仅测伪造 copy-typing 信号，模型与 UI 未变）：（1）2025-03-28 修订同时捆绑删除“异常打字模式”、新增“外部资料”与要求视频可疑行为三项改动（#L16）；（2）跨期假警报拒绝率提升仅在中国籍考生子群显著（p=.001），西方（p=.104）与印度籍考生（p=.303）均不显著且 Study 2 印度籍仍显著低于西方（p=.029，#L22）；（3）真实警报拒绝率同步由 9% 显著升至 13%（p=.003，#L21），论文声明跨月样本差异使效应难以完全归因于指南（#L23）。"
supersedes:
  - "[[conclusion/require-independent-evidence--refuted]]"
evidence_sources:
  - "[[raw/papers/2025-when-machines-mislead.md#L15-L23]]"
  - "[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L88-L96]]"
  - "[[raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L69-L71]]"
  - "[[raw/papers/2025-when-machines-mislead.md#L15-L21]]"
evidence_hashes:
  - "raw/papers/2025-when-machines-mislead.md#L15-L23:795e591e63245a7ba03da6a9b4afd1a946555e5b87a1ab1c5e7dd3b5b6f5f044"
  - "raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L88-L96:01234efb18d05ab763f1d8962a8ccdfb1269f71fcaa02ec12f4f6fa74f980e2a"
  - "raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L69-L71:3a5d0d2db8c4a4f7c9cbb1d61f9761108e47080864e5260951b47bdcabffa075"
  - "raw/papers/2025-when-machines-mislead.md#L15-L21:6f9986040a23dc9c4e36e27e2c439996eb4060c1891a8e658d5393a4b67510eb"
related_entities:
  - "[[entity/discernment-oriented-interaction]]"
  - "[[entity/automation-bias]]"
  - "[[entity/duolingo-english-test-proctoring]]"
  - "[[entity/friction-and-review-gates]]"
falsification_condition: "若在同期随机分组的前瞻对照实验中，独立施加“初报定位+独立视频证据要求”未能显著提高伪造警报拒绝率，或子群异质性与真警报漏判代价抵消净收益，则该因果外推失效。"
strongest_dissent: "两期实验相隔 5 个月且抽样场次不同，同时删除了无法凭视频证伪的“异常打字模式”判据，无法把 50%→71% 单独归因于“初报措辞”，且在西方与印度考生子群中跨期提升并未达到统计显著。"
debate_ref: "debates/require-independent-evidence.md"
updated: 2026-12-30
---


# 要求独立证据能显著提高伪造警报拒绝率

### 核心主张声明 (Claim Statement)
把 AI 信号降级为“初步警报”，并要求审核员在维持标记前找到独立证据，可以显著提高对伪造警报的拒绝率——而且不需要改模型或界面。

### 论证链条 (Chain of Reasoning)
1. **经验现象 (Observation)**：指南修订后，伪造警报的模型隐含拒绝率从 50% 升到 71%（β1 = 0.880, p = .001）；真实警报拒绝率也从 9% 升至 13%（p = .003）（[[raw/papers/2025-when-machines-mislead.md#L20-L21]]）。
2. **机制演绎 (Deduction)**：要求独立证据把审核员的任务从“确认模型输出”改成“调查证据是否支持指控”，直接针对 [[entity/automation-bias]]，属于 [[entity/discernment-oriented-interaction]] 的最小可行改造（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L88-L96]]）。
3. **备选解释排除 (Alternative Rejection)**：讲者明确说明未改模型和界面；变化来自指南文案与决策框架（[[raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L69-L71]]）。

### 证伪条件与失效边界 (Falsification Boundary)
若同时随机分组的前瞻实验显示，仅改变证据要求不能提升伪造警报拒绝率，或提升幅度统计上不显著，则本结论失效。该结论也不能保证真实警报不受影响——数据已显示真实警报拒绝率同时上升。

### 铁人反方论据 (Steel-man Counter-Argument)
两项研究使用不同批次场次、相隔数月，期间可能有其他未观测变化；因果不能完全归于指南修订。此外，更严格的要求会让审核员更容易拒绝真实警报，把假阳性问题转成假阴性问题。

### 采纳代价与代偿 (Cost & Trade-offs)
必须接受假阳性与假阴性之间的权衡，并持续监测真实警报的拒绝率；指南修订成本低，但需要培训与监督，否则可能只是把橡皮图章换成过度拒绝。

### 三席辩论裁决摘要 (Pro-Forum Tribunal Verdict)
- **裁决状态**: `conditional` (`epistemic_zone: truth_core`, `confidence: fact`)
- **适用边界 (scope_boundary`)**: 限定于 DET 2025 跨月非随机顺序对比（Study 1: 01-30~02-13 与 Study 2: 07-15~07-31，各 N=170，仅测伪造 copy-typing 信号，模型与 UI 未变）：（1）2025-03-28 修订同时捆绑删除“异常打字模式”、新增“外部资料”与要求视频可疑行为三项改动（#L16）；（2）跨期假警报拒绝率提升仅在中国籍考生子群显著（p=.001），西方（p=.104）与印度籍考生（p=.303）均不显著且 Study 2 印度籍仍显著低于西方（p=.029，#L22）；（3）真实警报拒绝率同步由 9% 显著升至 13%（p=.003，#L21），论文声明跨月样本差异使效应难以完全归因于指南（#L23）。
- **辩论回执**: [[debates/require-independent-evidence.md]]
- **辅助分拆卡片**: [[conclusion/require-independent-evidence--refuted]] (`refuted`)
- **裁决理由**: 采纳检方 IND-01（fatal）与 IND-02（scope_leak）：原卡作出了无混杂的一般因果断言，忽略了论文 #L16（三项规则捆绑修订）与 #L23（相隔数月、不同场次的非随机准实验，难以完全归因于指南）的限制，依律 2 禁止 verified。更严重的是，原卡与辩方均遗漏了论文 #L22 的关键子群统计反例：西方考生（p=.104）与印度籍考生（p=.303）的跨期伪造警报拒绝率提升均不显著（总体 50%→71% 主要由基线极低的中国籍考生子群 p=.001 驱动，且 Study 2 印度籍仍显著偏低 p=.029），同时辩方在主命题中省去了真警报拒绝率由 9% 显著升至 13%（p=.003，#L21）的代价。故将主卡裁定为严格限定在 DET 顺序准实验总体结果与代价并列的 conditional 事实结论，并依律 4 将被 #L21-L22 证伪的“跨全考生子群普适显著提升且无真警报漏判代价”过度概括分拆至辅助账本标为 refuted。
