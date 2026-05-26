---
failed_layers: '' # 运行时设置：失败或返回空结果的审查层，以逗号分隔
---

# 步骤 2：审查

## 规则

- 你必须始终使用配置中的 `{communication_language}` 作为代理沟通风格进行输出
- Blind Hunter 子代理不接收任何项目上下文——仅有差异。
- Edge Case Hunter 子代理接收差异和项目读取权限。
- Acceptance Auditor 子代理接收差异、规格说明和上下文文档。
- 所有审查子代理必须以与当前会话相同的模型能力运行。

## 指令

1. 如果 `{review_mode}` = `"no-spec"`，向用户说明："Acceptance Auditor skipped — no spec file provided."

2. 启动不含对话上下文的并行子代理。如果子代理不可用，在 `{implementation_artifacts}` 中生成提示文件——每个审查角色一个——并终止。请用户在单独的会话中（最好使用不同的 LLM）运行每个提示并将发现粘贴回来。当发现被粘贴回来时，从此处恢复并进入步骤 3。

   - **Blind Hunter** — 仅接收 `{diff_output}`。没有规格说明，没有上下文文档，没有项目访问权限。通过 `bmad-review-adversarial-general` 技能调用。

   - **Edge Case Hunter** — 接收 `{diff_output}` 和项目读取权限。通过 `bmad-review-edge-case-hunter` 技能调用。

   - **Acceptance Auditor**（仅当 `{review_mode}` = `"full"` 时）— 接收 `{diff_output}`、`{spec_file}` 文件内容，以及已加载的上下文文档。其提示：
     > You are an Acceptance Auditor. Review this diff against the spec and context docs. Check for: violations of acceptance criteria, deviations from spec intent, missing implementation of specified behavior, contradictions between spec constraints and actual code. Output findings as a Markdown list. Each finding: one-line title, which AC/constraint it violates, and evidence from the diff.

3. **子代理失败处理**：如果任何子代理失败、超时或返回空结果，将该层名称追加到 `{failed_layers}`（逗号分隔）并继续处理剩余层的发现。

4. 收集所有已完成层的发现。


## 下一步

完整阅读并按照 `./step-03-triage.md`
