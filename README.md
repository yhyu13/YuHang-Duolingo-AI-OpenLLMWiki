# YuHang-Duolingo-AI-OpenLLMWiki

面向 PBL 对标研究的 **Duolingo AI 工程实践知识库**（**OpenLLMWiki v2.1** 双区认识论本体与三席对抗辩论架构）。本仓库使用 [YuHang-OpenLLMWiki](https://github.com/yhyu13/YuHang-OpenLLMWiki) 模板（Obsidian + 四层知识编译：`raw → entity → synthesis → conclusion` + 三席物理隔离法庭 + 零 LLM 双目标本体编译）。

目的：把 Duolingo 工程师公开分享的 AI 开发指南，沉淀成可核对、可引用、带证伪边界与反例台账的原子知识卡；学习赛道上的最强对手，再超过他们。

---

## OpenLLMWiki v2.1 架构与裁决总览

本仓库在保持 `raw/` 原始证据 **100% 只读不可变** 的前提下，已通过 **3-Seat Physically Isolated Pro-Forum Tribunal**（`Counsel != Prosecutor != Judge`）对全部结论完成对抗式重审与拆分，并编译为确定性的 **`0`-LLM 双目标认识论本体**：

| 维度 | Ground-Truth 统计（源自 `ontology.json` & `trace-manifest.json`） |
| --- | --- |
| **本体图谱规模** | **`54` 节点**（`21` `entity`、`5` `synthesis`、**`28` 张 v2.1 裁决 `conclusion`**，由 v1 的 `20` 张结论卡经反例拆分与边界收窄升级而来）、**`122` 条有向类型边**、`16` 条信念链、`0` Lint 错误 |
| **Primary Truth Core**（可断言真值核，`assertable: true`） | **`15` 张结论** — `verified: 0`、`conditional: 5`、`guard: 10` |
| **Auxiliary Do-Not-Assert Ledger**（禁止直接断言台账，`do_not_assert: true`） | **`13` 张结论** — `refuted: 5`（经证据证伪的过宽断言反例）、`agnostic: 8`（尚待实证或对照检验的开放命题） |
| **三席物理隔离法庭 (`Counsel != Prosecutor != Judge`)** | **`28` 份密封辩论回执**（`debates/*.md`），强制通过机械引文行号与 SHA-256 哈希门禁（Mechanical Quote Gate）及一票反例否决（One-Counterexample Veto） |
| **Git 追踪会话轨迹归档** | `debates/traces/session-traces.zip`（`132,180` bytes，SHA-256 `22710c3c03dc...`）+ `debates/traces/trace-manifest.json`：**`6` 个物理隔离会话**（2 批次 × 3 席位，共 `4,446,003` tokens）；精确宿主模型：`counsel`（2 会话）= `gemini-4-hydrogen-tiered-high` (`flash`)，`prosecutor`（2 会话）= `gemini-4-carbon-high` (`pro`)，`judge`（2 会话）= `gemini-4-carbon-high` (`pro`) |
| **双目标 `0`-LLM 本体编译产物** | `reports/derived/ontology/ontology.json`、W3C RDF/SKOS/PROV-O `reports/derived/ontology/rdf/ontology.ttl` + W3C SHACL `reports/derived/ontology/rdf/shapes.ttl`（含 SPARQL `do-not-assert.rq` / `affected.rq`）、离线交互浏览器 `reports/derived/ontology/index.html` |

---

## 当前来源

| 来源 | 链接 | 说明 |
| --- | --- | --- |
| B 站视频（只贴链接，不入库视频文件） | https://www.bilibili.com/video/BV1yaM36bEis （短链 https://b23.tv/vRotfj7） | UP 主「量子菠萝_」，2026-07-08；25:52；标题《人类审核竟被AI忽悠50%次？多邻国工程师揭秘如何设计高可靠AI系统 \| AI Engineer》 |
| 原始 YouTube | https://www.youtube.com/watch?v=CDqzWpwkSls | Angel Ortmann Lee, Duolingo；AI Engineer World's Fair 2026；25:53 |
| AI Engineer 官方 talk 页 | https://ai.engineer/talks/CDqzWpwkSls-build-ai-systems-for-discernment-not-approval-angel-ortmann-lee-duolingo | 官方校正逐字稿、章节、要点与幻灯片笔记 |
| 论文（主） | https://aclanthology.org/2025.aimecon-wip.11.pdf | Belzak, Niu, Ortmann Lee (2025), *When Machines Mislead: Human Review of Erroneous AI Cheating Signals*, AIME-Con 2025 WIP, pp. 90–97 |
| 论文（配套） | https://aclanthology.org/2025.aimecon-wip.13.pdf | Niu et al. (2025), *Keystroke Analysis in Digital Test Security*, AIME-Con 2025 WIP, pp. 107–116 |
| B 站视频：多邻国 CEO 访谈（只贴链接） | https://www.bilibili.com/video/BV14wQuBeE9E （短链 https://b23.tv/Lfc0Hha） | UP 主 GoldenSpiderAI，2026-04-11；44:25；Luis von Ahn 访谈（原片 YouTube https://www.youtube.com/watch?v=GDeEATJcbJo ，Silicon Valley Girl，2026-04-10）；自动英文字幕存 `raw/videos/2026-04-10-duolingo-ceo-ai-interview.md` |
| B 站视频：多邻国 AI 转型案例（第三方解说） | https://www.bilibili.com/video/BV1E8oGB6EBU （短链 https://b23.tv/svN2IKs） | UP 主 hooooooolyGod，2026-04-24；7:15；第三方解说，非官方；转写存 `raw/videos/2026-04-24-duolingo-ai-transformation-case.md` |
| B 站视频：CGTN 报道（2023） | https://www.bilibili.com/video/BV1v84y1U7vq （短链 https://b23.tv/BMse6QN） | UP 主 CGTN，2023-09-28；3:23；Luis von Ahn 英文采访（中文字幕）；转写存 `raw/videos/2023-09-28-cgtn-duolingo-ai-language-learning.md` |
| Duolingo Blog：通知个性化（2020） | https://blog.duolingo.com/hi-its-duo-the-ai-behind-the-meme/ | Kevin Yancey / Burr Settles，2020-09-03；Duo 通知的 bandit 算法；`raw/documents/2020-09-03-duo-notifications-bandit.md` |
| Duolingo Blog：Video Call with Lily 的 AI（2025） | https://blog.duolingo.com/ai-and-video-call/ | Parker Henry，2025-04-22；List of Facts 记忆、Conversation Prep、Mid-Call Evaluation；`raw/documents/2025-04-22-video-call-lily-ai.md` |
| Duolingo Blog：第一个内部编码 agent（2025） | https://blog.duolingo.com/buildingaiagents/ | Jesse Welch，2025-12-04；Temporal + Codex CLI 的 feature flag remover；`raw/documents/2025-12-04-building-ai-agent-feature-flags.md` |
| Duolingo Blog：Agentic Workflows（2025） | https://blog.duolingo.com/agentic-workflows/ | Jesse Welch、Hunter Zhang，2025-12-11；JSON 表单建 workflow、CodingAgent 库；`raw/documents/2025-12-11-scaling-engineering-with-agentic-workflows.md` |
| Duolingo Blog：Video Call 效果研究（2026） | https://blog.duolingo.com/video-call-research-report/ | Audrey Kittredge、Xiangying Jiang，2026-03-30；`raw/documents/2026-03-30-video-call-research-report.md` |
| Duolingo Blog：生产级 Agent 平台（2026） | https://blog.duolingo.com/production-ready-ai-agent-platform/ | Guadalupe Aliseda-Canton，2026-08-04；AgentDefinition + AgentWorkflow + agent evals；`raw/documents/2026-08-04-production-ready-ai-agent-platform.md` |
| Duolingo Blog：AI STR Fix 修 Bug（2026） | https://blog.duolingo.com/ai-bug-fixing-agent/ | Shelby Wengreen，2026-11-04；Claude Agent SDK + AI context；`raw/documents/2026-11-04-ai-bug-fixing-agent.md` |
| B 站视频：Personal Agent Memory（非多邻国，对照用） | https://www.bilibili.com/video/BV1HWCtzkEki （短链 https://b23.tv/QflJby0） | UP 主「心晴九天」，2026-12-11；7:53；讲 Claude Code / Anthropic 的 Personal Agent 记忆架构，与多邻国无关；转写存 `raw/videos/2026-12-11-personal-agent-memory.md` |

> 本仓库不保存视频文件，只记录视频链接、元数据、逐字稿与论文证据。原始证据在 `raw/` 中；`raw/` 初始化后按 `AGENTS.md` 视为 100% 只读不可变。

---

## 知识地图

- **实体（`entity/`，21 张）**：`human-in-the-loop`、`cognitive-surrender`、`automation-bias`、`rubber-stamp-review`、`copy-typing-detection`、`duolingo-english-test-proctoring`、`discernment-oriented-interaction`、`friction-and-review-gates`、`interaction-feedback-data`、`evaluation-first-design`、`vibe-coding-at-duolingo`、`duolingo-chess-ai-course`、`ai-productivity-in-pockets`、`duolingo-ai-first-transformation`、`birdbrain-adaptive-learning`、`duolingo-video-call-lily`、`duolingo-agent-platform`、`duolingo-agentic-workflows`、`duolingo-ai-bug-fixing-agent`、`duo-notification-bandit`、`personal-agent-memory-architecture`
- **综合（`synthesis/`，5 张）**：`human-oversight-failure-loop`、`discernment-by-design`、`det-proctoring-case`、`duolingo-ai-operating-model`、`duolingo-duo-personal-agent`
- **裁决结论（`conclusion/`，28 张 v2.1 双区卡片）**：
  - **Primary Truth Core（`15` 张，`epistemic_zone: truth_core`，`assertable: true`）**：
    - `guard`（10 张）：`agent-context-belongs-in-files-not-prompts`、`agent-evals-must-inspect-diffs-not-prose`、`ai-content-needs-human-checking`、`capture-post-approval-diff`、`duolingo-ai-golden-rule`、`evaluation-before-interface`、`every-interaction-is-a-label`、`friction-matched-to-stakes`、`raw-records-are-the-ground-truth-for-memory-correction`、`separate-detection-from-policy`
    - `conditional`（5 张）：`agent-definition-should-separate-from-execution`、`agentic-workflows-are-accessible-to-non-engineers`、`character-memory-is-extracted-facts-list`、`human-review-is-not-discernment`、`require-independent-evidence`
  - **Auxiliary Do-Not-Assert Ledger（`13` 张，`epistemic_zone: auxiliary`，`do_not_assert: true`）**：
    - `refuted`（5 张过宽断言反例）：`ai-content-needs-human-checking--refuted`、`duolingo-ai-golden-rule--refuted`、`human-review-is-not-discernment--refuted`、`raw-records-are-the-ground-truth-for-memory-correction--refuted`、`require-independent-evidence--refuted`
    - `agnostic`（8 张待决命题）：`agent-definition-should-separate-from-execution--agnostic`、`agentic-workflows-are-accessible-to-non-engineers--agnostic`、`ai-coding-gains-are-pocketed`、`ai-first-narrative-trust-cost`、`ai-first-role-redefinition`、`every-interaction-is-a-label--agnostic`、`language-learning-demand-not-killed-by-ai`、`vibe-coding-needs-basic-programming`
- **法庭回执与派生本体**：`debates/*.md`（28 份密封回执）、`debates/traces/{session-traces.zip,trace-manifest.json}`、`reports/derived/ontology/{ontology.json,index.html,rdf/ontology.ttl,rdf/shapes.ttl}`
- **可读简报**：`reports/discernment-not-approval-brief.md`、`reports/duolingo-ceo-ai-interview-brief.md`、`reports/duolingo-ai-transformation-brief.md`、`reports/duolingo-duo-personal-agent-brief.md`

---

## 阅读顺序

1. `AGENTS.md`（本知识库操作宪法）
2. `HANDOFF.md`（交付历史与来源说明）
3. `reports/derived/ontology/index.html`（离线交互式双区本体与冲击半径浏览器）
4. `synthesis/`（先看五张论题综合卡）
5. `conclusion/` 与 `debates/`（区分 Primary Truth Core 可断言结论与 Auxiliary Do-Not-Assert 反例/待决台账）
6. `entity/`（术语与概念定义）
7. `raw/`（逐字稿、官方笔记、论文摘录；只读查证时读）

---

## 校验与本体查询（已验证 CLI）

```bash
# 1. 严格 v2.1 契约、CON-09 SHA-256 行号证据锚点与 raw/ 工作区只读校验
node bin/wiki-lint.mjs --root .

# 2. 查询双区本体（Truth Core 可断言结论 + Auxiliary Do-Not-Assert 台账）
node bin/query-ontology.mjs --root . ask ""

# 3. 查看 Auxiliary Do-Not-Assert 台账（refuted 反例 + agnostic 待决实验）
node bin/query-ontology.mjs --root . auxiliary

# 4. 证据撤回冲击半径推演（Source Withdrawal Closure）
node bin/query-ontology.mjs --root . withdraw raw/papers/2025-when-machines-mislead.md

# 5. W3C RDF / SHACL 形态一致性与 SPARQL M4 集合等价校验
node bin/query-ontology.mjs --root . verify-rdf

# 6. 三席法庭会话轨迹包 SHA-256 与精确宿主模型溯源校验
python skills/wiki-debate-tribunal/scripts/archive-debate-traces.py --verify --root .

# 7. 重新编译 0-LLM 双目标本体并运行回归测试
npm run visualize:ontology
npm test
```

---

## 关键口径提醒

- 50% → 71% 是 **模型隐含的伪造警报拒绝率**（Study 1 → Study 2，每项 N=170，不同场次、相隔数月，不是同时随机分组）；论文同时报告真实警报拒绝率 9% → 13%（p = .003）。讲者口述的“21% increase”按端点应为 **21 个百分点**。
- 讲者称 copy-typing 模型误报率约 1%；论文表述为无人工验证时非 copy-typing 场次的假阳性上界。它与“50% 伪造警报被接受”不是同一指标。
- Wharton 的 cognitive surrender 研究在讲中被转述为约 80% 接受错误 AI 答案；AI Engineer 官方笔记指出其分母是咨询了错误 AI 的试次，而非全部参与者。原始论文未在本次交付中独立抓取。
- B 站视频 BV1HWCtzkEki《拆开 Personal Agent Memory 给你看哦》讲的是 Claude Code / Anthropic 的记忆架构，**不是多邻国**（本地转写全文未出现“多邻国/Duolingo”）；多邻国公开的 AI 角色记忆是 Lily Video Call 的 List of Facts（`raw/documents/2025-04-22-video-call-lily-ai.md`）。

## License

MIT License（沿用模板）。
