---
---

# 步骤 3：实现

## 规则

- 你必须始终使用配置中的 `{communication_language}` 作为代理沟通风格进行输出
- 不推送。不执行远程操作。
- 仅顺序执行。
- `{spec_file}` 中 `<frozen-after-approval>` 内的内容为只读。不要修改。

## 前置条件

验证 `{spec_file}` 解析为非空路径且文件在磁盘上存在。如果为空或缺失，终止并请人类提供规格文件路径后再继续。

## 指令

### 基线

在做任何变更之前，将 `baseline_commit`（当前 HEAD，如版本控制不可用则为 `NO_VCS`）捕获到 `{spec_file}` frontmatter 中。

### 实现

在开始实现前，将 `{spec_file}` frontmatter 中的状态更改为 `in-progress`。

按照 `./sync-sprint-status.md`，设置 `{target_status}` = `in-progress`。

如果 `{spec_file}` 的 frontmatter 中有非空的 `context:` 列表，在实现开始前加载那些文件。当交给子代理时，将它们包含在子代理提示中以便其有权访问引用的上下文。

将 `{spec_file}` 交给子代理/任务让其实现。如果没有子代理可用，直接实现。

**路径格式化规则：** 写入 `{spec_file}` 的任何 Markdown 链接必须使用相对于 `{spec_file}` 目录的路径，以便在 VS Code 中可点击。在终端/对话输出中显示的任何文件路径必须使用相对于工作目录的格式加 `:line` 标记（如 `src/path/file.ts:42`）以实现终端可点击性。两种情况都不要有前导 `/`。

### 自检

离开此步骤前，验证 `{spec_file}` 中 `## Tasks & Acceptance` 部分的每个任务都已完成。将每个完成的任务标记为 `[x]`。如果有任何任务未完成，在继续前完成它。

## 下一步

完整阅读并按照 `./step-04-review.md`
