# 步骤 1：定位

显示：`[Orientation] → Walkthrough → Detail Pass → Testing`

## 遵循 SKILL.md 中的全局步骤规则

## 找到变更

触发此技能之前的对话上下文就是你的起点——不是从零开始。按以下顺序检查——一旦识别出变更就停止：

1. **显式参数**
   用户是否在本条消息中传入了 PR、commit SHA、分支或规格文件？
   - PR 引用 → 通过 `gh pr view` 解析为分支/commit。如果解析失败，请求 SHA 或分支。
   - 规格文件、commit 或分支 → 直接使用。

2. **近期对话**
   最近几条消息是否揭示了用户想要审查的变更？查找规格路径、commit 引用、分支、PR 或变更描述。使用与上述相同的路由。

3. **冲刺跟踪**
   检查 `{implementation_artifacts}` 或 `{planning_artifacts}` 中是否有冲刺状态文件（`*sprint-status*`）。如果找到，扫描状态为 `review` 的故事：
   - 恰好一个 → 建议该故事并与用户确认。
   - 多个 → 以编号选项呈现。
   - 无 → 继续下一步。

4. **当前 git 状态**
   检查当前分支和 HEAD。确认："I see HEAD is `<short-sha>` on `<branch>` — is this the change you want to review?"

5. **询问**
   如果以上步骤均未识别出变更，询问：
   - 什么发生了变更，为什么？
   - 我应该查看哪个 commit、分支或 PR？
   - 你有规格说明、bug 报告或其他能解释此变更用途的资料吗？

   如果经过 3 轮交流仍无法识别变更，终止。

不要在级联规定之外提问。如果上面的某个步骤已经识别了变更，跳过其余步骤。

## 补充

一旦从上述任何来源识别出变更，补充互补的制品：

- 如果你有规格说明，在其 frontmatter 中查找 `baseline_commit` 以确定差异基线。
- 如果你有 commit 或分支，检查 `{implementation_artifacts}` 中是否有规格说明的 `baseline_commit` 是该 commit/分支的祖先（即规格说明描述的是基于该基线之上的工作）。
- 如果同时找到了规格说明和 commit/分支，两者都使用。

## 确定手头的信息

将 `change_type` 设为用户引用变更时的称呼——`PR`、`commit`、`branch`，或用户自己的说法（如 `auth refactor`）。如果含糊不清，默认为 `change`。

设置 `review_mode` — 选择第一个匹配项：

1. **`full-trail`** — 补充步骤找到了包含 `## Suggested Review Order` 部分的规格说明。意图来源：规格说明的 Intent 部分。
2. **`spec-only`** — 补充步骤找到了规格说明但没有 Suggested Review Order。意图来源：规格说明的 Intent 部分。
3. **`bare-commit`** — 未找到规格说明。意图来源：commit 消息。如果 commit 消息简短（少于 10 个词），扫描差异找到主要变更模式并撰写一句话意图。在输出中标记为 `[inferred]`，以便用户纠正。

## 生成定位信息

### 意图摘要

- 如果意图来自规格说明的 Intent 部分，无论长度如何都原文显示——它已经被写得很简洁了。
- 对于其他来源（commit 消息、bug 报告、用户描述）：如果不超过 200 token，原文显示。如果更长，精炼到 200 token 以内。在有完整来源时提供链接（如文件路径或 URL）。
- 格式：`> **Intent:** {summary}`

### 影响面统计

基于差异的尽力统计。按顺序尝试以下基线：

1. 规格说明 frontmatter 中的 `baseline_commit`。
2. 相对于 `main`（或默认分支）的分支合并基点。
3. `HEAD~1..HEAD`（仅最近一次 commit——告知用户）。
4. 如果 git 不可用或以上全部失败，跳过统计并注明："Could not compute stats."

使用 `git diff --stat` 和 `git diff --numstat` 获取文件级计数，并扫描完整差异内容获取更丰富的指标。

显示为：

```
N files changed · M modules touched · ~L lines of logic · B boundary crossings · P new public interfaces
```

- **Files changed**：来自 `git diff --stat` 的计数。
- **Modules touched**：有变更的不同顶级目录（来自 `--stat` 文件路径）。
- **Lines of logic**：排除空行、导入和格式化的新增/修改行。扫描差异内容；`~` 表示近似值。
- **Boundary crossings**：跨越多个顶级模块的变更。如果只涉及单个模块则为 `0`。
- **New public interfaces**：差异中发现的新导出、端点、公共方法。如果没有则为 `0`。

无法计算的指标直接省略，不要猜测。

### 呈现

```
[Orientation] → Walkthrough → Detail Pass → Testing

> **Intent:** {intent_summary}

{stats line}
```

## 后备路线生成

如果审查模式不是 `full-trail`，完整阅读并按照 `./generate-trail.md` 从差异构建路线。然后返回此处继续到"下一步"。如果路线生成失败（例如 git 不可用），保留原始审查模式——step-02 通过其非路线路径处理此情况。

## 下一步

完整阅读并按照 `./step-02-walkthrough.md`
