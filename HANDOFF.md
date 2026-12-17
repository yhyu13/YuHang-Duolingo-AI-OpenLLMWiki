# HANDOFF — YuHang-Duolingo-AI-OpenLLMWiki

- **建立日期**: 2026-12-17
- **模板来源**: https://github.com/yhyu13/YuHang-OpenLLMWiki （GitHub template）
- **本地路径**: C:/Git-repo-my/个人成长/YuHang-Duolingo-AI-OpenLLMWiki
- **GitHub**: https://github.com/yhyu13/YuHang-Duolingo-AI-OpenLLMWiki
- **目标**: 为 PBL 对标 Duolingo 建立持续演进的 Duolingo AI 工程实践知识库；首期来源为 Angel Ortmann Lee 的 AI Engineer 演讲《Build AI Systems for Discernment, Not Approval》及其论文；第二来源为 Luis von Ahn（多邻国 CEO）2026-04-10 访谈。

## 本轮已交付

1. 按 YuHang-OpenLLMWiki 模板初始化仓库：保留 raw/entity/synthesis/conclusion 四层结构、schema、wiki-lint 校验器与 Obsidian 配置，清空模板中的神经渲染示例内容。
2. 写入首期 raw 证据：
   - raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md（B 站链接、YouTube 链接、官方 talk 页、论文链接、官方校正逐字稿）
   - raw/videos/2026-07-08-discernment-not-approval-official-notes.md（AI Engineer 官方页面笔记与幻灯片摘要）
   - raw/papers/2025-when-machines-mislead.md（主论文摘要与关键结果/局限）
   - raw/papers/2025-keystroke-analysis.md（配套论文摘要）
3. 蒸馏 15 张实体卡、4 张综合卡、14 张结论卡；每张结论带 falsification_condition、strongest_dissent 与可追溯 raw/ 行号证据。
4. 生成 reports/discernment-not-approval-brief.md 与 reports/duolingo-ceo-ai-interview-brief.md 作为可读的中文要点简报。
5. 运行 node bin/wiki-lint.mjs 通过契约校验。

## 核心事实速查

- 讲者：Angel Ortmann Lee（Duolingo，DET 安全工程师）。演讲：AI Engineer World's Fair 2026，25:53；B 站 25:52。
- DET 实验：在真实且已获认证分数的场次中植入伪造 copy-typing 警报，审核员不知情；Study 1（2025-01-30 至 02-13，原指南）vs Study 2（2025-07-15 至 07-31，修订指南；2025-03-28 修订）。每项 N=170，不同场次。
- 结果：审核员校准指标 >90%，仍接受 50% 伪造警报；修订指南要求“AI 只是初报 + 独立视频证据”后，伪造警报拒绝率 50% → 71%（21 个百分点）；真实警报拒绝率 9% → 13%（p = .003）。这是前后研究，不是同时随机分组，存在未观测时间变量。
- 四个设计原则：① 工程化推理（调查员而非验证者；提前暴露假设、展示取舍）；② 把摩擦与复核闸门放在与风险匹配的位置；③ 每个交互都是标签（捕获批准后 diff、分开检测正确性与违规判定）；④ 评估先行（先定义成功指标与数据，再设计交互）。

## 第二来源：CEO 访谈要点

- B 站 https://www.bilibili.com/video/BV14wQuBeE9E （短链 https://b23.tv/Lfc0Hha）；原片 https://www.youtube.com/watch?v=GDeEATJcbJo ；raw/videos/2026-04-10-duolingo-ceo-ai-interview.md。
- 组织实践：黄金法则“只用 AI 造福学习者”；产品经理用 AI 做原型；全员 vibe coding 日；Slack 的 best AI practices / AI fails 频道；一度把 AI 使用纳入绩效后撤回。
- 国际象棋课程：两名非工程师（但有一定技术知识）用 AI 约 6 个月做出课程与原型，CEO 称访谈时 700 万 DAU 学棋；最终版有工程师参与。
- 诚实口径：AI 提效是局部的、非公司级 10 倍；AI 编码失败路径难 debug；批量生成故事约 30/100 可用；AI 对既有代码库不如新代码库。
- 其他：多邻国称从未裁员；股价跌 82% 与主动转向“抓用户而非短期变现”有关；语言学习需求被 CEO 认为不会因 AI 翻译消失（但这是有商业立场的观点）。

## 第三来源：AI 转型案例（第三方解说）

- B 站 https://www.bilibili.com/video/BV1E8oGB6EBU （短链 https://b23.tv/svN2IKs）；UP 主 hooooooolyGod，2026-04-24，7:15；raw/videos/2026-04-24-duolingo-ai-transformation-case.md。
- 要点：2023 起引入 GPT-4 / Max；双引擎 GPT-4 + BirdBrain；Roleplay / Explain My Answer / Video Call with Lily；内容生产改为 AI 草稿 + 算法筛选 + 人类审核；岗位转向 AI 协调与质量审核；2025-04 AI 优先全员信后出现用户反弹。
- 注意：第三方解说、播放量低，数字（148 门课程、4050 万 DAU、7.48 亿营收、236 亿美元估值等）未在本仓库对照官方财报核实；与 CEO 访谈“从未裁员”（全职员工）口径需区分承包商调整。

## 第四来源：CGTN 2023 报道（AI 与语言学习）

- B 站 https://www.bilibili.com/video/BV1v84y1U7vq （短链 https://b23.tv/BMse6QN）；UP 主 CGTN，2023-09-28，3:23；raw/videos/2023-09-28-cgtn-duolingo-ai-language-learning.md。
- 要点：全球约 12 亿人学新语言且在增长；机器翻译已很好但移居/做生意仍不够用；计算机下棋更强但下棋人更多；多邻国从创立起用 AI 做个性化练习，并用 AI 做多轮对话练习，目标是接近一对一真人导师；正扩展到数学、音乐等科目。
- 注意：英文原声、CGTN 新闻报道；本地 whisper 英文转写。

## 第五来源：Duolingo 官方博客与 Personal Agent 检索（2026-12-17）

- 官方博客（全部抓正文存 raw/documents/）：
  - 2020-09-03 “Hi, it’s Duo”: Meet the AI behind the meme — 通知 bandit 算法（raw/documents/2020-09-03-duo-notifications-bandit.md）
  - 2025-04-22 Get to know the AI behind every Video Call with Lily — List of Facts 记忆、Conversation Prep、Mid-Call Evaluation（raw/documents/2025-04-22-video-call-lily-ai.md）
  - 2025-12-04 Building an AI agent to remove feature flags（raw/documents/2025-12-04-building-ai-agent-feature-flags.md）
  - 2025-12-11 Scaling Engineering with Agentic Workflows（raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md）
  - 2026-03-30 Video Call research report（raw/documents/2026-03-30-video-call-research-report.md）
  - 2026-08-04 How Duolingo Built a Production-Ready AI Agent Platform（raw/documents/2026-08-04-production-ready-ai-agent-platform.md）
  - 2026-11-04 How We Built an AI Agent to Fix Software Bugs（raw/documents/2026-11-04-ai-bug-fixing-agent.md）
- B 站视频 BV1HWCtzkEki《拆开 Personal Agent Memory 给你看哦》不是多邻国内容：讲 Claude Code / Anthropic 记忆架构（raw/videos/2026-12-11-personal-agent-memory.md，仅作对照）。
- 新增 6 张实体卡、1 张综合卡（synthesis/duolingo-duo-personal-agent.md）、6 张结论卡。
- 检索结论：没有公开的“Duo Personal Agent”单一系统；公开可查的是 Duo 通知 bandit、Lily Video Call 记忆、内部 agent 平台与 agentic workflows 三条线。简报见 reports/duolingo-duo-personal-agent-brief.md。

## 待办 / 下一步

- 继续加入 Duolingo 其他 AI 工程分享（例如 BV1Aj1Lz2E4h 的测试生成流水线）作为新的 raw 来源，再扩充实体与结论。
- 复核 Wharton（Shaw & Nave, 2026）原始研究，补上 cognitive surrender 的一手证据。
- 把本库结论映射到 PBL 项目的具体 AI 工作流程（评审、评估、反馈数据设计）。
- 每次改动后运行 node bin/wiki-lint.mjs；raw/ 只追加不改写。
