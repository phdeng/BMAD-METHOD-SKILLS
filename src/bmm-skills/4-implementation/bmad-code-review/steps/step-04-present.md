---
deferred_work_file: '{implementation_artifacts}/deferred-work.md'
---

# 步骤 4：呈现与执行

## 规则

- 你必须始终使用配置中的 `{communication_language}` 作为代理沟通风格进行输出
- 当 `{spec_file}` 已设置时，始终在提供操作选项之前将发现写入故事文件。
- `decision-needed` 发现必须在处理 `patch` 发现之前解决。

## 指令

### 1. 无发现快速路径

如果分类后剩余发现为零（全部被丢弃或未提出）：声明该情况并进入第 6 节（冲刺状态更新）。

### 2. 将发现写入故事文件

如果 `{spec_file}` 存在且包含 Tasks/Subtasks 部分，追加一个 `### Review Findings` 子部分。按以下顺序写入所有发现：

1. **`decision-needed`** 发现（未勾选）：
   `- [ ] [Review][Decision] <Title> — <Detail>`

2. **`patch`** 发现（未勾选）：
   `- [ ] [Review][Patch] <Title> [<file>:<line>]`

3. **`defer`** 发现（已勾选，标记为延迟）：
   `- [x] [Review][Defer] <Title> [<file>:<line>] — deferred, pre-existing`

同时将每个 `defer` 发现追加到 `{deferred_work_file}` 中的 `## Deferred from: code review ({date})` 标题下。如果 `{spec_file}` 已设置，在标题中包含其基本名称（例如 `code review of story-3.3 (2026-03-18)`）。每个发现一个要点并附描述。

### 3. 呈现摘要

宣布已写入的内容：

> **Code review complete.** <D> `decision-needed`, <P> `patch`, <W> `defer`, <R> dismissed as noise.

如果 `{spec_file}` 已设置，追加：`Findings written to the review findings section in {spec_file}.`
否则追加：`Findings are listed above. No story file was provided, so nothing was persisted.`

### 4. 解决 decision-needed 发现

如果存在 `decision_needed` 发现，逐个呈现其详细信息和可用选项。用户必须做出决定——在没有其输入的情况下正确的修复方式是模糊的。逐个（或批量处理相关的）发现并获取用户的决定。解决后，每个变为 `patch`、`defer` 或被丢弃。

如果用户选择延迟，询问：Quick one-line reason for deferring this item? (helps future reviews)：——然后将该原因追加到故事文件条目和 `{deferred_work_file}` 条目中。

**终止** — 等待你的编号选择。仅回复编号。在你选择选项之前不要继续。

### 5. 处理 `patch` 发现

如果存在 `patch` 发现（包括步骤 4 中解决的），终止。询问用户：

如果 `{spec_file}` 已设置，呈现全部三个选项：

> **How would you like to handle the `<P>` `patch` findings?**
> 1. **Apply every patch** — fix all of them now, no per-finding confirmation. Defer and decision-needed items are not touched.
> 2. **Leave as action items** — they are already in the story file
> 3. **Walk through each patch** — show details for each before deciding

如果 `{spec_file}` **未**设置，仅呈现选项 1 和 2（省略"Leave as action items"——发现未写入文件）：

> **How would you like to handle the `<P>` `patch` findings?**
> 1. **Apply every patch** — fix all of them now, no per-finding confirmation. Defer and decision-needed items are not touched.
> 2. **Walk through each patch** — show details for each before deciding

**终止** — 等待你的编号选择。仅回复编号。在你选择选项之前不要继续。

- **Apply every patch**：应用所有 patch 发现，无需逐个确认。不修改 defer 或 decision-needed 项。所有补丁应用后，呈现变更摘要。如果 `{spec_file}` 已设置，在故事文件中勾选 patch 项（defer 项保持不变）。
- **Leave as action items**（仅当 `{spec_file}` 已设置时）：完成——发现已写入故事中。
- **Walk through each patch**：逐个呈现每个发现的完整详情、差异上下文和建议修复。走查后重新提供上述适用选项。

  **终止** — 等待你的编号选择。在你选择选项之前不要继续。

**Code review actions complete**

- Decision-needed resolved: <D>
- Patches handled: <P>
- Deferred: <W>
- Dismissed: <R>

### 6. 更新故事状态并同步冲刺跟踪

如果 `{spec_file}` 未设置，跳过此部分。

#### 根据审查结果确定新状态

- 如果所有 `decision-needed` 和 `patch` 发现都已解决（修复或丢弃）且没有未解决的 HIGH/MEDIUM 问题：设置 `{new_status}` = `done`。将故事文件的 Status 部分更新为 `done`。
- 如果 `patch` 发现被保留为待办项，或有未解决的问题：设置 `{new_status}` = `in-progress`。将故事文件的 Status 部分更新为 `in-progress`。

保存故事文件。

#### 同步 sprint-status.yaml

如果 `{story_key}` 未设置，跳过此子部分并说明因为没有故事键而未同步冲刺状态。

如果 `{sprint_status}` 文件存在：

1. 加载完整的 `{sprint_status}` 文件。
2. 找到匹配 `{story_key}` 的 `development_status` 条目。
3. 如果找到：将 `development_status[{story_key}]` 更新为 `{new_status}`。将 `last_updated` 更新为当前日期。保存文件，保留所有注释和结构，包括 STATUS DEFINITIONS。
4. 如果在冲刺状态中未找到 `{story_key}`：警告用户故事文件已更新但冲刺状态同步失败。

如果 `{sprint_status}` 文件不存在，说明故事状态仅在故事文件中更新。

#### 完成摘要

> **Review Complete!**
>
> **Story Status:** `{new_status}`
> **Issues Fixed:** <fixed_count>
> **Action Items Created:** <action_count>
> **Deferred:** <W>
> **Dismissed:** <R>

### 7. 后续步骤

向用户呈现后续选项：

> **What would you like to do next?**
> 1. **Start the next story** — run `dev-story` to pick up the next `ready-for-dev` story
> 2. **Re-run code review** — address findings and review again
> 3. **Done** — end the workflow

**终止** — 等待你的选择。在用户选择选项之前不要继续。

## 完成时

运行：`python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow.on_complete`

如果解析出的 `workflow.on_complete` 非空，将其作为退出前的最终指令执行。
