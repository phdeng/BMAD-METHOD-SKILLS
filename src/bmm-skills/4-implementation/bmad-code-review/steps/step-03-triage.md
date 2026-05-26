---
---

# 步骤 3：分类

## 规则

- 你必须始终使用配置中的 `{communication_language}` 作为代理沟通风格进行输出
- 要精确。在类别之间不确定时，优先选择更保守的分类。

## 指令

1. **规范化**发现为统一格式。预期的输入格式：
   - 对抗性审查（Blind Hunter）：Markdown 描述列表
   - Edge Case Hunter：包含 `location`、`trigger_condition`、`guard_snippet`、`potential_consequence` 字段的 JSON 数组
   - Acceptance Auditor：包含标题、AC/约束引用和证据的 Markdown 列表

   如果某层的输出不匹配其预期格式，尝试尽力解析。向用户说明任何解析问题。

   将所有发现转换为统一列表，每个发现包含：
   - `id` -- 顺序整数
   - `source` -- `blind`、`edge`、`auditor`，或合并来源（如 `blind+edge`）
   - `title` -- 单行摘要
   - `detail` -- 完整描述
   - `location` -- 文件和行引用（如可用）

2. **去重。** 如果两个或更多发现描述相同问题，合并为一个：
   - 使用最具体的发现作为基础（优先使用带位置的 Edge Case JSON 而非对抗性审查的文字描述）。
   - 将其他发现中的独特细节、推理或位置引用追加到保留的 `detail` 字段中。
   - 将 `source` 设为合并来源（如 `blind+edge`）。

3. **分类**每个发现到恰好一个类别：
   - **decision_needed** -- 存在需要人工输入的模糊选择。没有了解用户意图就无法正确修补代码。仅在 `{review_mode}` = `"full"` 时可能。
   - **patch** -- 代码问题，无需人工输入即可修复。正确的修复方式无歧义。
   - **defer** -- 非本次变更引起的已有问题。真实存在但当前不可操作。
   - **dismiss** -- 噪音、误报或已在其他地方处理。

   如果 `{review_mode}` = `"no-spec"` 且某个发现本应归为 `decision_needed`，将其重新分类为 `patch`（如果修复无歧义）或 `defer`（如果有歧义）。

4. **丢弃**所有 `dismiss` 发现。记录丢弃计数用于摘要。

5. 如果 `{failed_layers}` 非空，在公布结果前报告哪些层失败。如果丢弃 dismissed 后剩余发现为零且 `{failed_layers}` 非空，警告用户审查可能不完整，而非宣布审查通过。

6. 如果分类后剩余发现为零（全部被拒绝或未提出）：声明 "Clean review — all layers passed."（步骤 3 已通过 `{failed_layers}` 警告了任何失败的审查层。）


## 下一步

完整阅读并按照 `./step-04-present.md`
