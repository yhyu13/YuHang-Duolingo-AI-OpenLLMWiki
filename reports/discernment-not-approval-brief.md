# 《Build AI Systems for Discernment, Not Approval》简报

- **讲者**: Angel Ortmann Lee（Duolingo，Duolingo English Test 安全工程师）
- **场合**: AI Engineer World's Fair 2026，25:53
- **B 站链接（仅贴链接，不上传视频）**: https://www.bilibili.com/video/BV1yaM36bEis （短链 https://b23.tv/vRotfj7）
- **原片**: https://www.youtube.com/watch?v=CDqzWpwkSls
- **官方页面与逐字稿**: https://ai.engineer/talks/CDqzWpwkSls-build-ai-systems-for-discernment-not-approval-angel-ortmann-lee-duolingo
- **论文**: Belzak, Niu, Ortmann Lee (2025), *When Machines Mislead: Human Review of Erroneous AI Cheating Signals* — https://aclanthology.org/2025.aimecon-wip.11.pdf

## 一句话结论

有时问题不在模型，也不在缺少更多人类监督，而在**交互设计**：如果人只需要对 AI 输出点“批准”，人就会变成橡皮图章，系统还会把虚假的批准记成真值。要让人类真正调查、权衡并产出高质量反馈数据，必须为辨别力而设计。

## 核心案例：DET 伪造警报实验

- DET 是在线、远程监考的高风险英语考试；讲者称当时全球 6,000+ 项目认可。安全层包括身份验证、锁定环境、AI 辅助监控（如 copy-typing 检测）与人类审核员复核录像。
- 实验在已获认证分数的真实场次中植入伪造 copy-typing 警报，审核员按正常流程复核、不知情。
- Study 1（2025-01-30 至 02-13，原指南）与 Study 2（2025-07-15 至 07-31，修订指南；2025-03-28 修订），每项 N=170，不同场次。
- 结果：审核员校准指标 >90%，却接受 50% 伪造警报。修订指南要求“AI 只是初报、必须找独立视频证据”后，伪造警报的模型隐含拒绝率 50% → 71%（21 个百分点）；真实警报拒绝率 9% → 13%（p = .003）。
- 口径提醒：两项研究是前后对照而非同时随机分组；50% 是伪造警报接受率，不是生产误报率；1% 是讲者/论文对模型误报率的估计上界。

## 设计原则（工程化交互）

1. **工程化推理**：把用户从验证者变成调查员；提前暴露假设，展示备选方案与取舍理由。
2. **摩擦与风险匹配**：高风险处加入结构化复核闸门与有意的减速；低监督对话保持无缝。
3. **每个交互都是标签**：捕获批准后的修改/删除 diff；分开记录“检测是否正确”与“是否违规”（助听器例子）；把提问、解释请求与追问也当作信号。
4. **评估先行**：在界面完成前定义成功指标与所需数据，让交互结构直接采集证据。

## 相关卡片

- 实体: [[entity/human-in-the-loop]]、[[entity/cognitive-surrender]]、[[entity/automation-bias]]、[[entity/rubber-stamp-review]]、[[entity/copy-typing-detection]]、[[entity/duolingo-english-test-proctoring]]、[[entity/discernment-oriented-interaction]]、[[entity/friction-and-review-gates]]、[[entity/interaction-feedback-data]]、[[entity/evaluation-first-design]]
- 综合: [[synthesis/human-oversight-failure-loop]]、[[synthesis/discernment-by-design]]、[[synthesis/det-proctoring-case]]
- 结论: [[conclusion/human-review-is-not-discernment]]、[[conclusion/require-independent-evidence]]、[[conclusion/separate-detection-from-policy]]、[[conclusion/capture-post-approval-diff]]、[[conclusion/every-interaction-is-a-label]]、[[conclusion/evaluation-before-interface]]、[[conclusion/friction-matched-to-stakes]]
