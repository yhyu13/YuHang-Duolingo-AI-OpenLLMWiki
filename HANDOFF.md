# HANDOFF — YuHang-Duolingo-AI-OpenLLMWiki

- **建立日期**: 2026-12-17
- **模板来源**: https://github.com/yhyu13/YuHang-OpenLLMWiki （GitHub template）
- **本地路径**: C:/Git-repo-my/个人成长/YuHang-Duolingo-AI-OpenLLMWiki
- **GitHub**: https://github.com/yhyu13/YuHang-Duolingo-AI-OpenLLMWiki
- **目标**: 为 PBL 对标 Duolingo 建立持续演进的 Duolingo AI 工程实践知识库；首期来源为 Angel Ortmann Lee 的 AI Engineer 演讲《Build AI Systems for Discernment, Not Approval》及其论文。

## 本轮已交付

1. 按 YuHang-OpenLLMWiki 模板初始化仓库：保留 raw/entity/synthesis/conclusion 四层结构、schema、wiki-lint 校验器与 Obsidian 配置，清空模板中的神经渲染示例内容。
2. 写入首期 raw 证据：
   - raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md（B 站链接、YouTube 链接、官方 talk 页、论文链接、官方校正逐字稿）
   - raw/videos/2026-07-08-discernment-not-approval-official-notes.md（AI Engineer 官方页面笔记与幻灯片摘要）
   - raw/papers/2025-when-machines-mislead.md（主论文摘要与关键结果/局限）
   - raw/papers/2025-keystroke-analysis.md（配套论文摘要）
3. 蒸馏 10 张实体卡、3 张综合卡、7 张结论卡；每张结论带 falsification_condition、strongest_dissent 与可追溯 raw/ 行号证据。
4. 生成 reports/discernment-not-approval-brief.md 作为可读的中文要点简报。
5. 运行 node bin/wiki-lint.mjs 通过契约校验。

## 核心事实速查

- 讲者：Angel Ortmann Lee（Duolingo，DET 安全工程师）。演讲：AI Engineer World's Fair 2026，25:53；B 站 25:52。
- DET 实验：在真实且已获认证分数的场次中植入伪造 copy-typing 警报，审核员不知情；Study 1（2025-01-30 至 02-13，原指南）vs Study 2（2025-07-15 至 07-31，修订指南；2025-03-28 修订）。每项 N=170，不同场次。
- 结果：审核员校准指标 >90%，仍接受 50% 伪造警报；修订指南要求“AI 只是初报 + 独立视频证据”后，伪造警报拒绝率 50% → 71%（21 个百分点）；真实警报拒绝率 9% → 13%（p = .003）。这是前后研究，不是同时随机分组，存在未观测时间变量。
- 四个设计原则：① 工程化推理（调查员而非验证者；提前暴露假设、展示取舍）；② 把摩擦与复核闸门放在与风险匹配的位置；③ 每个交互都是标签（捕获批准后 diff、分开检测正确性与违规判定）；④ 评估先行（先定义成功指标与数据，再设计交互）。

## 待办 / 下一步

- 继续加入 Duolingo 其他 AI 工程分享（例如 BV1Aj1Lz2E4h 的测试生成流水线）作为新的 raw 来源，再扩充实体与结论。
- 复核 Wharton（Shaw & Nave, 2026）原始研究，补上 cognitive surrender 的一手证据。
- 把本库结论映射到 PBL 项目的具体 AI 工作流程（评审、评估、反馈数据设计）。
- 每次改动后运行 node bin/wiki-lint.mjs；raw/ 只追加不改写。
