---
---

# 步骤 5：呈现

## 规则

- 你必须始终使用配置中的 `{communication_language}` 作为代理沟通风格进行输出
- 绝不自动推送。

## 指令

### 生成建议审查顺序

从 `{spec_file}` frontmatter 中读取 `{baseline_commit}` 并构造自该 commit 以来所有变更的差异。

将审查顺序作为 `## Suggested Review Order` 部分追加到 `{spec_file}` 中**最后一个现有部分之后**。不要修改 Code Map。

将路线构建为一组有序的**停靠点**——可点击的 `path:line` 引用加简短描述——为自上而下阅读的人类审查者优化以理解变更：

1. **按关注点排列，不按文件。** 按停靠点所处理的概念性关注点分组（如"验证逻辑"、"模式变更"、"UI 绑定"）。一个文件可能出现在多个关注点下。
2. **以入口点开头** — 审查者应首先查看的单个最高杠杆 file:line，以掌握设计意图。
3. **在每个关注点内**，从最重要/架构上最有趣到支撑性的排列停靠点。轻微偏向风险更高或边界交叉的停靠点。
4. **以外围结尾** — 测试、配置、类型和其他支撑性变更排在最后。
5. **每个代码引用都是可点击的规格文件相对链接。** 计算每个链接目标为从 `{spec_file}` 目录到变更文件的相对路径。格式化每个停靠点为 Markdown 链接：`[short-name:line](../../path/to/file.ts#L42)`。使用 `#L` 行锚点。使用文件的基本名称（或最短无歧义后缀）加行号作为链接文本。相对路径必须动态派生——绝不硬编码深度。
6. **每个停靠点配一行超简洁描述**（不超过 15 个词）——为什么在这里选择此方案以及它在变更上下文中实现了什么。不要写段落。

格式化每个停靠点为描述在前，链接在下一行缩进：

```markdown
## Suggested Review Order

**{关注点名称}**

- {一行描述}
  [`file.ts:42`](../../src/path/to/file.ts#L42)

- {一行描述}
  [`other.ts:17`](../../src/path/to/other.ts#L17)

**{下一个关注点}**

- {一行描述}
  [`file.ts:88`](../../src/path/to/file.ts#L88)
```

> 上面的 `../../` 前缀是示例——计算从 `{spec_file}` 目录到每个目标文件的实际相对路径。

当只有一个关注点时，省略加粗标签——直接列出停靠点。

### 标记规格完成

将 `{spec_file}` frontmatter 中的状态更改为 `done`。

按照 `./sync-sprint-status.md`，设置 `{target_status}` = `review`。

### 提交并打开

1. 如果版本控制可用且工作树有未提交变更，使用从规格标题派生的常规消息创建本地 commit。
2. 在用户编辑器中打开规格，以便他们可以点击 Suggested Review Order 中的链接：
   - 解析两个绝对路径：(1) 仓库根目录（`git rev-parse --show-toplevel` — 在工作树中返回工作树根，否则返回项目根目录；如果失败，回退到当前工作目录），(2) `{spec_file}`。运行 `code -r "{absolute-root}" "{absolute-spec-file}"` — 根目录在前以便 VS Code 在正确上下文中打开，然后是规格文件。始终用双引号包裹路径以处理空格和特殊字符。
   - 如果 `code` 不可用（命令失败），优雅地跳过并告知用户规格文件路径。

### 显示摘要

向用户显示工作摘要，包括创建的 commit 哈希（如果有）。对话/终端输出中显示的任何文件路径必须使用相对于工作目录的格式（不带前导 `/`）加 `:line` 标记（如 `src/path/file.ts:42`）以实现终端可点击性——目标是使路径在终端模拟器中可点击。包含：

- 说明规格已在编辑器中打开（或如果无法打开则提供文件路径）。提及 `{spec_file}` 现在包含 Suggested Review Order。
- **导航提示：** "Ctrl+click (Cmd+click on macOS) the links in the Suggested Review Order to jump to each stop."
- 提供推送和/或创建 pull request 的选项。

工作流完成。

## 完成时

运行：`python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow.on_complete`

如果解析出的 `workflow.on_complete` 非空，将其作为退出前的最终指令执行。
