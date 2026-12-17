# YuHang-Duolingo-AI-OpenLLMWiki

面向 PBL 对标研究的 **Duolingo AI 工程实践知识库**。本仓库使用 [YuHang-OpenLLMWiki](https://github.com/yhyu13/YuHang-OpenLLMWiki) 模板（Obsidian + 四层知识编译：raw → entity → synthesis → conclusion + wiki-lint 契约检查）。

目的：把 Duolingo 工程师公开分享的 AI 开发指南，沉淀成可核对、可引用、可指导我们 PBL 项目“标准 AI 工作”的原子知识卡；学习赛道上的最强对手，再超过他们。

## 当前来源

| 来源 | 链接 | 说明 |
| --- | --- | --- |
| B 站视频（只贴链接，不入库视频文件） | https://www.bilibili.com/video/BV1yaM36bEis （短链 https://b23.tv/vRotfj7） | UP 主「量子菠萝_」，2026-07-08；25:52；标题《人类审核竟被AI忽悠50%次？多邻国工程师揭秘如何设计高可靠AI系统 | AI Engineer》 |
| 原始 YouTube | https://www.youtube.com/watch?v=CDqzWpwkSls | Angel Ortmann Lee, Duolingo；AI Engineer World's Fair 2026；25:53 |
| AI Engineer 官方 talk 页 | https://ai.engineer/talks/CDqzWpwkSls-build-ai-systems-for-discernment-not-approval-angel-ortmann-lee-duolingo | 官方校正逐字稿、章节、要点与幻灯片笔记 |
| 论文（主） | https://aclanthology.org/2025.aimecon-wip.11.pdf | Belzak, Niu, Ortmann Lee (2025), *When Machines Mislead: Human Review of Erroneous AI Cheating Signals*, AIME-Con 2025 WIP, pp. 90–97 |
| 论文（配套） | https://aclanthology.org/2025.aimecon-wip.13.pdf | Niu et al. (2025), *Keystroke Analysis in Digital Test Security*, AIME-Con 2025 WIP, pp. 107–116 |
| B 站视频：多邻国 CEO 访谈（只贴链接） | https://www.bilibili.com/video/BV14wQuBeE9E （短链 https://b23.tv/Lfc0Hha） | UP 主 GoldenSpiderAI，2026-04-11；44:25；Luis von Ahn 访谈（原片 YouTube https://www.youtube.com/watch?v=GDeEATJcbJo ，Silicon Valley Girl，2026-04-10）；自动英文字幕存 raw/videos/2026-04-10-duolingo-ceo-ai-interview.md |
| B 站视频：多邻国 AI 转型案例（第三方解说） | https://www.bilibili.com/video/BV1E8oGB6EBU （短链 https://b23.tv/svN2IKs） | UP 主 hooooooolyGod，2026-04-24；7:15；第三方解说，非官方；转写存 raw/videos/2026-04-24-duolingo-ai-transformation-case.md |
| B 站视频：CGTN 报道（2023） | https://www.bilibili.com/video/BV1v84y1U7vq （短链 https://b23.tv/BMse6QN） | UP 主 CGTN，2023-09-28；3:23；Luis von Ahn 英文采访（中文字幕）；转写存 raw/videos/2023-09-28-cgtn-duolingo-ai-language-learning.md |

> 本仓库不保存视频文件，只记录视频链接、元数据、逐字稿与论文证据。原始证据在 raw/ 中；raw/ 初始化后按 AGENTS.md 视为只读、只追加。

## 知识地图

- **实体（entity/，15 张）**：human-in-the-loop、cognitive-surrender、automation-bias、rubber-stamp-review、copy-typing-detection、duolingo-english-test-proctoring、discernment-oriented-interaction、friction-and-review-gates、interaction-feedback-data、evaluation-first-design、vibe-coding-at-duolingo、duolingo-chess-ai-course、ai-productivity-in-pockets、duolingo-ai-first-transformation、birdbrain-adaptive-learning
- **综合（synthesis/，4 张）**：human-oversight-failure-loop、discernment-by-design、det-proctoring-case、duolingo-ai-operating-model
- **结论（conclusion/，14 张）**：human-review-is-not-discernment、require-independent-evidence、separate-detection-from-policy、capture-post-approval-diff、every-interaction-is-a-label、evaluation-before-interface、friction-matched-to-stakes、ai-first-role-redefinition、ai-first-narrative-trust-cost、ai-coding-gains-are-pocketed、vibe-coding-needs-basic-programming、ai-content-needs-human-checking、duolingo-ai-golden-rule、language-learning-demand-not-killed-by-ai
- **可读简报**：reports/discernment-not-approval-brief.md、reports/duolingo-ceo-ai-interview-brief.md、reports/duolingo-ai-transformation-brief.md

## 阅读顺序

1. AGENTS.md（本知识库操作宪法）
2. HANDOFF.md（当前交付与来源说明）
3. synthesis/（先看三张论题卡）
4. conclusion/（可直接行动的原子结论）
5. entity/（术语与概念定义）
6. raw/（逐字稿、官方笔记、论文摘录；只查证时读）

## 校验

```powershell
node bin/wiki-lint.mjs
```

零错误才算通过；检查 Frontmatter、synthesis 3–7 实体上限、conclusion 的证伪条件/铁人反方/证据文件存在性，以及 raw/ 的 Git 工作区只读约束。

## 关键口径提醒

- 50% → 71% 是 **模型隐含的伪造警报拒绝率**（Study 1 → Study 2，每项 N=170，不同场次、相隔数月，不是同时随机分组）；论文同时报告真实警报拒绝率 9% → 13%（p = .003）。讲者口述的“21% increase”按端点应为 **21 个百分点**。
- 讲者称 copy-typing 模型误报率约 1%；论文表述为无人工验证时非 copy-typing 场次的假阳性上界。它与“50% 伪造警报被接受”不是同一指标。
- Wharton 的 cognitive surrender 研究在讲中被转述为约 80% 接受错误 AI 答案；AI Engineer 官方笔记指出其分母是咨询了错误 AI 的试次，而非全部参与者。原始论文未在本次交付中独立抓取。

## License

MIT License（沿用模板）。
