# 无头模式

当 bmad-prd 以无头模式调用（无交互用户）时加载此文件。在整个运行中遵循此文件。

## 检测

当以下任何一项为真时，无头模式生效：

- 调用方设置了 `headless: true` 标志（或等效参数），
- 调用来自另一个技能或非交互运行器（无 TTY、无用户消息流），
- `{workflow.activation_steps_prepend}` 包含一个明确声明无头模式的条目，
- 第一条消息来自一个预先提供所有输入并请求返回产物路径的自动化上下文。

当模糊不清时，默认为交互模式。

## 调用方预期提供的输入

调用方在第一条消息中传递输入（自由格式的结构化负载；无固定模式，但以下每个字段在适用时都应存在）：

- `intent` — `"create"`、`"update"` 或 `"validate"`。如果缺失，从产物集推断。
- 对于 **Create**：LLM 工作的简报或产品规格（纯文本、文件路径或 URL），加上任何用户画像/范围注释；如果需要特定运行文件夹则提供 `doc_workspace`（否则工作流绑定默认值）。
- 对于 **Update**：现有 `prd.md` 路径（或包含该文件的工作区路径），以及变更信号（请求：更改什么以及为什么）。
- 对于 **Validate**：现有 `prd.md` 路径（或工作区路径），可选地提供检查清单覆盖路径。工作区默认为 PRD 所在目录。

调用方未提供的任何内容要么从输入/工作区推断，要么记录在 JSON 状态的 `assumptions[]` / `open_questions[]` 中。不要为了填补空白而发明用户画像细节、成功指标或范围决策——记录它们。

## 通用规则

不要询问。使用提供的内容、`{doc_workspace}` 中存在的内容或你自己能发现的内容来完成意图。如果推断后意图仍然模糊，以 `status: "blocked"` 和 `reason` 字段停止——不要提示。不要问候。

将你推断的每个值（未经调用方直接确认）填入 `assumptions[]`；将每个需要人工决策的空白填入 `open_questions[]`。当产物已生成但 `open_questions[]` 非空或关键输入是推断的（没有简报的 Create；对模糊信号尽力执行的 Update；无法加载检查清单的 Validate）时使用 `status: "partial"`。`complete` = 可以独立使用；`partial` = 调用方应在下游使用前审查；`blocked` = 未生成产物。

以 JSON 响应结束（完整模式和示例在 `assets/headless-schemas.md` 中）。`intent` 字段必须与检测到的意图匹配。未生成的产物省略对应键。

## 模式特定覆盖

**Update。** 应用变更，将理由记录到 `.decision-log.md`，并在 JSON 状态的 `conflicts_with_prior_decisions[]` 中展示任何与先前决策的冲突。如果意图模糊，以 `blocked` 停止。

**Validate。** 无论发现数量如何，始终将 `validation-report.html` 和 `validation-report.md` 写入 `{doc_workspace}`。始终在 JSON 状态中包含 `"offer_to_update": true`。跳过 `references/validate.md` 中的浏览器打开步骤——写入产物并返回。
