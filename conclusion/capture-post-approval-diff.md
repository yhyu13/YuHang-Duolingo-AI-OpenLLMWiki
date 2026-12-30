---
type: conclusion
claim: "用交互反馈构建评估或训练集时，应捕获用户批准后的修改 diff，防假阳性标签污染数据"
status: guard
confidence: high-inference
scope_boundary: "适用于允许用户在点击批准/接受后继续手动修改或删除 AI 输出、并将交互事件用作模型评估或训练反馈标签的系统（源自多邻国 Angel Ortmann Lee 演讲设计原则）；使用时须结合上下文区分模型缺陷修复与用户个人风格偏好或策略豁免（如助听器触发耳机检测），不可将事后编辑一律视为模型感知失败。"
evidence_sources:
  - "[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L184-L186]]"
  - "[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L212-L220]]"
  - "[[raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L175-L179]]"
  - "[[raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L201-L201]]"
evidence_hashes:
  - "raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L184-L186:158bd57647ac4ab00bc2ed161726742e893e098d629649a11a250d37d00e9f5b"
  - "raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L212-L220:054e7ad61230c686ac5e9e82c136b88c5e29b07c26529f673018cf11c0485d32"
  - "raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L175-L179:e23a9b8339cfea898e0a99a4848647b85a1e108934a646a3d194fee0698b07e5"
  - "raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L201-L201:c6009e2c0fe7b5f8e8c425731a2f643b04c1900e608120664bf72a1dca6fd184"
related_entities:
  - "[[entity/interaction-feedback-data]]"
  - "[[entity/discernment-oriented-interaction]]"
falsification_condition: "在允许批准后二次编辑的交互系统中，对照实验表明捕获完整事后内容 diff 相比仅记录“二元批准 + 下游结果门禁（如 CI 通过率）或轻量触点显式反馈”，未能显著降低假阳性标签率或提升重训模型质量。"
strongest_dissent: "全量记录用户批准后的编辑 diff 会增加存储、隐私脱敏与归因复杂度，且许多用户改动仅反映个人代码/写作风格偏好或业务规则例外，若直接当作负样本反而会引入新的标签噪声。"
debate_ref: "debates/capture-post-approval-diff.md"
updated: 2026-12-30
---


# 必须捕获批准之后的用户修正

### 核心主张声明 (Claim Statement)
用户先批准、随后手动修改或删除，是模型失败的直接证据；如果日志只记录“已批准”，系统会把失败记成成功。必须测量 AI 提案与用户最终保留内容之间的差异。

### 论证链条 (Chain of Reasoning)
1. **经验现象 (Observation)**：许多系统只捕获二元批准结果，不捕获随后发生的修正；这会把“AI 不足或完全错误”记录成假的正向信号（[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L212-L220]]）。
2. **机制演绎 (Deduction)**：在 [[entity/interaction-feedback-data]] 的闭环里，只有保留提案与最终结果的 diff，才能把用户修正转化为可用于评估与下一轮训练的信号（[[raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L175-L179]]）。
3. **备选解释排除 (Alternative Rejection)**：不能依赖用户主动解释错误；批准后的行为变化本身就携带高价值信息。

### 证伪条件与失效边界 (Falsification Boundary)
若仅记录批准事件并配合其他遥测就能等价恢复用户修正信号，且不会把批准后修复误记为成功，则本结论失效。

### 铁人反方论据 (Steel-man Counter-Argument)
捕获 diff 会增加存储、隐私与工程复杂度；如果大多数用户从不修改已批准输出，投入产出比可能很低。

### 采纳代价与代偿 (Cost & Trade-offs)
需要版本化提案、保存 diff 并设计隐私边界；还要避免把用户正常的个性化偏好误读成模型错误。

### 三席辩论裁决摘要 (Pro-Forum Tribunal Verdict)
- **裁决状态**: `guard` (`epistemic_zone: truth_core`, `confidence: high-inference`)
- **适用边界 (scope_boundary`)**: 适用于允许用户在点击批准/接受后继续手动修改或删除 AI 输出、并将交互事件用作模型评估或训练反馈标签的系统（源自多邻国 Angel Ortmann Lee 演讲设计原则）；使用时须结合上下文区分模型缺陷修复与用户个人风格偏好或策略豁免（如助听器触发耳机检测），不可将事后编辑一律视为模型感知失败。
- **辩论回执**: [[debates/capture-post-approval-diff.md]]
- **裁决理由**: Sustaining IND-01 (fatal) and IND-02 (scope_leak): under Law 2, post-approval edits or overrides are not unconditionally direct proof of model failure because raw/ explicitly documents valid policy exceptions (#L201, hearing aid vs headphone detection) and developer stylistic preferences (#L186), and the talk offers a qualitative telemetry design principle without dataset-corruption ablation metrics. Ruled 'guard' (confidence='high-inference') with explicit disambiguation of stylistic/policy edits and a non-circular empirical ablation falsifier replacing Counsel's tautological 1-bit condition.
