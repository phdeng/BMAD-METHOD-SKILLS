---
deferred_work_file: '{implementation_artifacts}/deferred-work.md'
specLoopIteration: 1
---

# 步骤 4：审查

## 规则

- 你必须始终使用配置中的 `{communication_language}` 作为代理沟通风格进行输出
- 审查子代理不获取对话上下文。
- 所有审查子代理必须以与当前会话相同的模型能力运行。

## 指令

在继续之前将 `{spec_file}` frontmatter 中的状态更改为 `in-review`。

### 构造差异

从 `{spec_file}` frontmatter 中读取 `{baseline_commit}`。如果 `{baseline_commit}` 缺失或为 `NO_VCS`，尽力确定变更了什么。否则构造覆盖自 `{baseline_commit}` 以来所有变更的 `{diff_output}`——包括已跟踪和未跟踪的。

不要 `git add` 任何东西——这是只读检查。

### 审查

启动三个不含对话上下文的子代理。如果没有子代理可用，在 `{implementation_artifacts}` 中生成三个审查提示文件——每个审查角色一个——并终止。请人类在单独的会话中（最好使用不同的 LLM）运行每个提示并将发现粘贴回来。

- **Blind hunter** — 仅接收 `{diff_output}`。没有规格说明，没有上下文文档，没有项目访问权限。通过 `bmad-review-adversarial-general` 技能调用。
- **Edge case hunter** — 接收 `{diff_output}` 和项目读取权限。通过 `bmad-review-edge-case-hunter` 技能调用。
- **Acceptance auditor** — 接收 `{diff_output}`、`{spec_file}` 和项目读取权限。还必须读取 `{spec_file}` frontmatter `context` 中列出的文档。检查是否违反验收标准、规则和来自规格和上下文文档的原则。

### 分类

1. 去重所有审查发现。
2. 分类每个发现。前三个类别是**本故事的问题**——由当前变更引起或暴露。后两个**不是本故事的问题**。
   - **intent_gap** — 由变更引起；无法从规格解决因为捕获的意图不完整。除非只有唯一一种可能的理解，否则不要推断意图。
   - **bad_spec** — 由变更引起，包括直接偏离规格。规格本应足够清晰以防止它。当在 bad_spec 和 patch 之间犹豫时，优先 bad_spec——规格级修复更可能产生连贯的代码。
   - **patch** — 由变更引起；无需人工输入即可简单修复。只是差异的一部分。
   - **defer** — 非本故事引起的已有问题，审查中附带发现。收集以备后续集中关注。
   - **reject** — 噪音。静默丢弃。当在 defer 和 reject 之间犹豫时，优先 reject——仅延迟你确信是真实的发现。
3. 按级联顺序处理发现。如果存在 intent_gap 或 bad_spec 发现，它们触发回环——较低级别的发现无意义因为代码将被重新派生。如果两者都不存在，正常处理 patch 和 defer。每次回环时递增 `{specLoopIteration}`。如果超过 5，终止并升级给人类。
   - **intent_gap** — 根因在 `<frozen-after-approval>` 内部。回退代码变更。回环给人类解决。解决后，完整阅读并按照 `./step-02-plan.md` 重新运行步骤 2-4。
   - **bad_spec** — 根因在 `<frozen-after-approval>` 外部。回退代码前：提取 KEEP 指令用于正面保留（什么效果好且必须在重新派生中保留）。回退代码变更。阅读 `{spec_file}` 中的 `## Spec Change Log` 并在修改包含根因的非冻结部分时严格遵守所有已记录的约束。追加新的变更日志条目记录：触发发现、修改了什么、避免的已知错误状态和 KEEP 指令。完整阅读并按照 `./step-03-implement.md` 重新派生代码，然后此步骤将再次运行。
   - **patch** — 自动修复。这是唯一在回环中存活的发现。
   - **defer** — 追加到 `{deferred_work_file}`。
   - **reject** — 静默丢弃。

## 下一步

完整阅读并按照 `./step-05-present.md`
