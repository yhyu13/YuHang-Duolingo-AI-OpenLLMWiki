---
type: conclusion
claim: "只记录批准会丢失用户修正，必须捕获 AI 提案与用户保留内容的差异"
status: solid
confidence: high-inference
evidence_sources:
  - "[[raw/videos/2026-07-08-build-ai-systems-for-discernment-not-approval.md#L212-L220]]"
  - "[[raw/videos/2026-07-08-discernment-not-approval-official-notes.md#L175-L179]]"
related_entities:
  - "[[entity/interaction-feedback-data]]"
  - "[[entity/discernment-oriented-interaction]]"
falsification_condition: "若仅记录批准事件并辅以其他日志就能等价恢复用户修正信号，且不会把批准后的修复误记为成功，则该结论失效。"
strongest_dissent: "捕获 diff 会增加存储、隐私与工程复杂度；如果大多数用户从不修改已批准输出，投入产出比可能很低。"
updated: 2026-12-17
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
