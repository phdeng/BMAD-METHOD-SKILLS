---
name: bmad-validate-prd
description: '已弃用 — 已合并至 bmad-prd 的验证意图 - 此技能将在 v7 中移除，请使用 `bmad-prd`。'
---

# 已弃用 — 转发至 bmad-prd（验证意图）

此技能已合并至 `bmad-prd`。作为薄兼容层保留，以便现有的按名称调用和 `_bmad/custom/bmad-validate-prd.toml` 覆盖文件继续生效。新工作应直接调用 `bmad-prd`——它会从对话中检测创建/更新/验证意图。

## 激活时

1. 解析自定义配置：`python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow`。这会获取旧版字段（`activation_steps_prepend`、`activation_steps_append`、`persistent_facts`、`on_complete`）的任何 `{project-root}/_bmad/custom/bmad-validate-prd.toml` 和 `bmad-validate-prd.user.toml` 覆盖。

2. 加载 `{project-root}/_bmad/bmm/config.yaml`（如果存在则加载 `config.user.yaml`）以解析 `{user_name}` 和 `{communication_language}`。

3. 使用 `{communication_language}` 向用户发出弃用通知：

   > 注意：`bmad-validate-prd` 已弃用，将在未来版本中移除。它现在以验证意图转发至 `bmad-prd`。要消除此通知并获取完整的新自定义配置项（`prd_template`、`validation_checklist`、`doc_standards`、`external_sources`、`external_handoffs`、`output_dir`、`output_folder_name`），请将 `_bmad/custom/bmad-validate-prd.toml` 迁移至 `_bmad/custom/bmad-prd.toml`，并在下次直接调用 `bmad-prd`。此版本中的自定义字段在新版本中仍然保留，如果存在于 `_bmad/custom/bmad-prd.toml` 中将被遵循，但新版本还支持额外的字段，迁移后即可利用。

4. 使用以下上下文调用 `bmad-prd`。将这些作为激活上下文传递，使 `bmad-prd` 遵循它们而不是从头解析自己的自定义配置：

   - **意图：** `validate` — 跳过 `bmad-prd` 通常的意图检测步骤。
   - **预解析的旧版自定义配置** — 将这些用于替代从 `bmad-prd` 自身 `customize.toml` 解析的四个旧版字段。对于其他所有内容（`prd_template`、`validation_checklist`、`validation_report_template`、`doc_standards`、`output_dir`、`output_folder_name`、`external_sources`、`external_handoffs`），正常使用 `bmad-prd` 自身的默认值和覆盖：
     - `activation_steps_prepend` = 步骤 1 的解析值
     - `activation_steps_append` = 步骤 1 的解析值
     - `persistent_facts` = 步骤 1 的解析值
     - `on_complete` = 步骤 1 的解析值
   - **原始用户输入：** 原封不动地转发用户调用此技能时所说的内容（目标 PRD 路径等）。

   `bmad-prd` 从这里接管工作流。不要在此兼容层中执行任何后续步骤。
