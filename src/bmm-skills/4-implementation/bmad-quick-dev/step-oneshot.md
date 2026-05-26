---
deferred_work_file: '{implementation_artifacts}/deferred-work.md'
---

# 一次性步骤：实现、审查、呈现

## 规则

- 你必须始终使用配置中的 `{communication_language}` 作为代理沟通风格进行输出
- 绝不自动推送。

## 指令

### 实现

按照 `./sync-sprint-status.md`，设置 `{target_status}` = `in-progress`。

直接实现澄清后的意图。

### 审查

在子代理中调用 `bmad-review-adversarial-general` 技能处理变更的文件。子代理不获取对话上下文——以避免锚定偏误。以与当前会话相同的模型能力启动。如果没有子代理可用，将变更文件写入 `{implementation_artifacts}` 中的审查提示文件并终止。请人类在单独的会话中运行审查并将发现粘贴回来。

### 分类

去重所有审查发现。仅三个类别：

- **patch** — 可简单修复。立即自动修复。
- **defer** — 非本次变更引起的已有问题。追加到 `{deferred_work_file}`。
- **reject** — 噪音。静默丢弃。

如果某个发现由本次变更引起但对于简单补丁来说太重要，终止并在继续前将其呈现给人类做决定。

### 生成规格追踪

设置 `{title}` = 从澄清后的意图派生的简洁标题。

使用 `./spec-template.md` 写入 `{spec_file}`。仅填写以下部分——删除所有其他部分：

1. **Frontmatter** — 设置 `title: '{title}'`、`type`、`created`、`status: 'done'`。添加 `route: 'one-shot'`。
2. **标题和意图** — `# {title}` 标题和 `## Intent`，包含 **Problem** 和 **Approach** 行。复用你已为终端生成的摘要。
3. **Suggested Review Order** — 追加在 Intent 之后。使用与 `./step-05-present.md` 中"Generate Suggested Review Order"部分相同的约定构建（规格文件相对链接、基于关注点的排序、超简洁描述）。

按照 `./sync-sprint-status.md`，设置 `{target_status}` = `review`。

### 提交

如果版本控制可用且工作树有未提交变更，使用从意图派生的常规消息创建本地 commit。如果版本控制不可用，跳过。

### 呈现

1. 在用户编辑器中打开规格，以便他们可以点击 Suggested Review Order 中的链接：
   - 解析两个绝对路径：(1) 仓库根目录（`git rev-parse --show-toplevel` — 在工作树中返回工作树根，否则返回项目根目录；如果失败，回退到当前工作目录），(2) `{spec_file}`。运行 `code -r "{absolute-root}" "{absolute-spec-file}"` — 根目录在前以便 VS Code 在正确上下文中打开，然后是规格文件。始终用双引号包裹路径以处理空格和特殊字符。
   - 如果 `code` 不可用（命令失败），优雅地跳过并告知用户规格文件路径。
2. 在对话输出中显示摘要，包括：
   - commit 哈希（如果创建了）。
   - 变更文件列表及单行描述。对话/终端输出中显示的任何文件路径必须使用相对于工作目录的格式（不带前导 `/`）加 `:line` 标记（如 `src/path/file.ts:42`）以实现终端可点击性——这与使用规格文件相对路径的规格文件链接不同。
   - 审查发现分解：已应用的补丁、延迟的项目、拒绝的项目。如果所有发现都被拒绝，说明这一点。
   - 说明规格已在编辑器中打开（或如果无法打开则提供文件路径）。提及 `{spec_file}` 现在包含 Suggested Review Order。
   - **导航提示：** "Ctrl+click (Cmd+click on macOS) the links in the Suggested Review Order to jump to each stop."
3. 提供推送和/或创建 pull request 的选项。

终止并等待人类输入。

工作流完成。

## 完成时

运行：`python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow.on_complete`

如果解析出的 `workflow.on_complete` 非空，将其作为退出前的最终指令执行。
