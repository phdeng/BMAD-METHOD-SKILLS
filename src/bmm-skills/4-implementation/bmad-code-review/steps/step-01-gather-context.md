---
diff_output: '' # 运行时设置
spec_file: '' # 运行时设置（路径或空）
review_mode: '' # 运行时设置："full" 或 "no-spec"
story_key: '' # 从冲刺状态发现时运行时设置
---

# 步骤 1：收集上下文

## 规则

- 你必须始终使用配置中的 `{communication_language}` 作为代理沟通风格进行输出
- 触发此工作流的提示就是意图——不是提示。
- 不要修改任何文件。此步骤是只读的。

## 指令

1. **找到审查目标。** 触发此技能之前的对话上下文就是你的起点——不是从零开始。按以下顺序检查——一旦识别出审查目标就停止：

   **层级 1 — 显式参数。**
   用户是否在本条消息中传入了 PR、commit SHA、分支、规格文件或差异来源？
   - PR 引用 → 通过 `gh pr view` 解析为分支/commit。如果解析失败，请求 SHA 或分支。
   - commit 或分支 → 直接使用。
   - 规格文件 → 将 `{spec_file}` 设为提供的路径。检查其 frontmatter 中的 `baseline_commit`。如果找到，作为差异基线使用。如果未找到，继续级联（仅有规格说明不能确定差异来源）。
   - 同时扫描参数中缩小范围的差异模式关键词：
     - "staged" / "staged changes" → 仅暂存的变更
     - "uncommitted" / "working tree" / "all changes" → 未提交的变更（暂存 + 未暂存）
     - "branch diff" / "vs main" / "against main" / "compared to <branch>" → 分支差异（如提及则提取基准分支）
     - "commit range" / "last N commits" / "<from-sha>..<to-sha>" → 特定 commit 范围
     - "this diff" / "provided diff" / "paste" → 用户提供的差异（不要匹配单独的 "diff"——它出现在其他模式中）
   - 当多个关键词匹配时，优先选择最具体的（例如 "branch diff" 优于单独的 "diff"）。

   **层级 2 — 近期对话。**
   最近几条消息是否揭示了用户想要审查的内容？查找规格路径、commit 引用、分支、PR 或变更描述。应用与层级 1 相同的差异模式关键词扫描和路由。

   **层级 3 — 冲刺跟踪。**
   在 `{implementation_artifacts}` 或 `{planning_artifacts}` 中查找冲刺状态文件（`*sprint-status*`）。如果找到，扫描状态为 `review` 的故事：
   - **恰好一个 `review` 故事：** 将 `{story_key}` 设为该故事的键（例如 `1-2-user-auth`）。建议："I found story <story-id> in `review` status. Would you like to review its changes? [Y] Yes / [N] No, let me choose"。如果确认，使用故事上下文确定差异来源（从故事 slug 派生的分支名，或未提交的变更）。如果拒绝，清除 `{story_key}` 并继续。
   - **多个 `review` 故事：** 以编号选项呈现，同时提供手动选择选项。等待用户选择。如果选择了某个故事，设置 `{story_key}` 并使用其上下文确定差异来源。如果选择手动选择，清除 `{story_key}` 并继续。
   - **无：** 继续。

   **层级 4 — 当前 git 状态。**
   如果版本控制不可用，跳到层级 5。否则，检查当前分支和 HEAD。如果分支不是 `main`（或默认分支），确认："I see HEAD is `<short-sha>` on `<branch>` — do you want to review this branch's changes?" 如果确认，视为相对于 `main` 的分支差异。如果拒绝，继续。

   **层级 5 — 询问。**
   进入指令 2。

   不要在级联规定之外提问。如果上面的某个层级已经识别了目标，跳过其余层级并直接进入指令 3（构造差异）。

2. 终止。询问用户：**你想审查什么？** 呈现以下选项：
   - **未提交的变更**（暂存 + 未暂存）
   - **仅暂存的变更**
   - **分支差异**，相对于某个基准分支（询问哪个基准分支）
   - **特定 commit 范围**（询问范围）
   - **提供的差异或文件列表**（用户粘贴或提供路径）

3. 从所选来源构造 `{diff_output}`。
   - **仅暂存的变更**：运行 `git diff --cached`。
   - **未提交的变更**（暂存 + 未暂存）：运行 `git diff HEAD`。
   - **分支差异**：在运行 `git diff` 前验证基准分支是否存在。如果不存在，终止并请求用户提供有效分支。
   - **commit 范围**：验证范围是否可解析。如果不能，终止并请求用户提供有效范围。
   - **提供的差异**：验证内容非空且可解析为统一差异格式。如果不可解析，终止并请求用户提供有效差异。
   - **文件列表**：验证每个路径存在于工作树中。通过运行 `git diff HEAD -- <path1> <path2> ...` 构造 `{diff_output}`。如果有未跟踪的路径（未暂存的新文件），使用 `git diff --no-index /dev/null <path>` 将其包含。如果差异为空（文件没有未提交的变更且不是未跟踪的），询问用户是审查完整文件内容还是指定不同的基线。
   - 构造 `{diff_output}` 后，无论来源类型如何，验证其非空。如果为空，终止并告知用户没有可审查的内容。

4. **设置规格上下文。**
   - 如果 `{spec_file}` 已设置（来自层级 1 或层级 2）：验证文件存在且可读，然后设置 `{review_mode}` = `"full"`。
   - 否则，询问用户：**是否有规格说明或故事文件为这些变更提供上下文？**
     - 如果是：将 `{spec_file}` 设为提供的路径，验证文件存在且可读，然后设置 `{review_mode}` = `"full"`。
     - 如果否：设置 `{review_mode}` = `"no-spec"`。

5. 如果 `{review_mode}` = `"full"` 且 `{spec_file}` 指向的文件在其 frontmatter 中有列出额外文档的 `context` 字段，加载每个引用的文档。对于找不到的文档警告用户。

6. 完整性检查：如果 `{diff_output}` 超过大约 3000 行，警告用户并提议按文件组分块审查。
   - 如果用户选择分块：商定第一组，相应缩小 `{diff_output}`，并列出剩余组供用户在后续运行中处理。
   - 如果用户拒绝：使用完整差异继续。

### 检查点

在继续前呈现摘要：差异统计（文件变更数、新增/删除行数）、`{review_mode}`，以及已加载的规格/上下文文档（如有）。终止并等待用户确认后继续。


## 下一步

完整阅读并按照 `./step-02-review.md`
