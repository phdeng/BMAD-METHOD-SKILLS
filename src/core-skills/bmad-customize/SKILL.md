---
name: bmad-customize
description: '编写和更新已安装 BMad 技能的自定义覆盖。当用户说"定制 bmad"、"覆盖一个技能"、"更改 Agent 行为"或"定制一个工作流"时使用。'
---

# BMad 自定义

将用户意图转化为正确放置在 `{project-root}/_bmad/custom/` 下的 TOML 覆盖文件，用于可自定义的 Agent 或工作流技能。发现、路由、编写、写入、验证。

范围 v1：每个技能的 `[agent]` 覆盖（`bmad-agent-<role>.toml` / `.user.toml`）和每个技能的 `[workflow]` 覆盖（`bmad-<workflow>.toml` / `.user.toml`）。中央配置（`{project-root}/_bmad/custom/config.toml`）不在范围内——请引导用户参阅 [如何自定义 BMad 指南](https://docs.bmad-method.org/how-to/customize-bmad/)。

当目标的 `customize.toml` 不支持用户想要的功能时，直接说明。不要捏造字段。

## 预检

- 没有 `{project-root}/_bmad/` → BMad 未安装。说明情况，停止。
- `{project-root}/_bmad/scripts/resolve_customization.py` 缺失 → 继续，但步骤 6 的验证改用手动合并。
- 两者都存在 → 继续。

## 激活

从 `{project-root}` 加载 `_bmad/config.toml` 和 `_bmad/config.user.toml` 以获取 `user_name`（默认 `BMad`）和 `communication_language`（默认 `English`）。问候。如果用户的调用已经指定了目标技能和具体更改，跳到步骤 3。

## 步骤 1：分类意图

- **明确型** — 具体技能 + 具体更改 → 步骤 3。
- **探索型** — "我能自定义什么？" → 步骤 2。
- **审计/迭代型** — 想要审阅或更改已自定义的内容 → 步骤 2，以已有覆盖的技能优先展示；在步骤 3 中编写前先读取现有覆盖。
- **跨领域型** — 可能存在于多个表面 → 步骤 3，与用户明确讨论是 Agent 还是工作流。

## 步骤 2：发现

```
python3 {skill-root}/scripts/list_customizable_skills.py --project-root {project-root}
```

如果用户在其他位置安装了技能，使用 `--extra-root <path>`（可重复）。

为用户分组返回的 `agents` 和 `workflows`；为每个显示名称、描述、以及 `has_team_override` 或 `has_user_override` 是否为 true。展示所有 `errors[]`。对于审计/迭代意图，以已覆盖的条目优先展示。

空列表：展示 `scanned_roots`，询问技能是否在其他位置（提供 `--extra-root`）；否则停止。

## 步骤 3：确定正确的表面

读取目标的 `customize.toml`。顶层 `[agent]` 或 `[workflow]` 块定义表面。

如果团队或用户覆盖已存在，先读取它并总结已覆盖的内容，然后再编写。

**跨领域意图——与用户一起检查两个表面：**
- 给定 Agent 运行的每个工作流 → Agent 表面（例如 `bmad-agent-pm.toml` 包含 `persistent_facts`、`principles`）。
- 仅一个工作流 → 工作流表面（例如 `bmad-prd.toml` 包含 `activation_steps_prepend`）。
- 多个特定工作流 → 按顺序的多个工作流覆盖，而非一个 Agent 覆盖。

**单一表面启发式：**
- 工作流级别：模板替换、输出路径、步骤特定行为，或已暴露的命名标量（`*_template`、`on_complete`）。精准、可靠。
- Agent 级别：人设、沟通风格、组织范围的事实、菜单更改、应适用于 Agent 调度的每个工作流的行为。

当有歧义时，展示两者并说明权衡，推荐一个，让用户决定。

意图超出暴露表面的范围（步骤逻辑、排序、`customize.toml` 中没有的任何内容）：说明情况；提供 `activation_steps_prepend`/`append` 或 `persistent_facts` 作为近似方案，或推荐 `bmad-builder` 创建自定义技能。

## 步骤 4：编写覆盖

根据目标的 `customize.toml` 字段将自然语言转化为 TOML。如果已读取现有覆盖，将更改定义为增量。

合并语义：
- **标量**（`icon`、`role`、`*_template`、`on_complete`）——覆盖获胜。
- **追加数组**（`persistent_facts`、`activation_steps_prepend`/`append`、`principles`）——团队/用户条目按顺序追加。
- **键控表数组**（带 `code` 或 `id` 的菜单项）——匹配键替换，新键追加。

覆盖是稀疏的：只包含正在更改的字段。绝不复制整个 `customize.toml`。

**模板替换**（`*_template` 标量）：提供将默认模板复制到 `{project-root}/_bmad/custom/{skill-name}-{purpose}-template.md`，将覆盖指向新路径，提供帮助编辑。

## 步骤 5：团队或用户放置

在 `{project-root}/_bmad/custom/` 下：
- `{skill-name}.toml` — 团队级别，提交到版本控制。策略、组织约定、合规性。
- `{skill-name}.user.toml` — 用户级别，被 gitignore。个人语调、私人事实、快捷方式。

根据特征默认选择（策略 → 团队，个人 → 用户），写入前确认。

## 步骤 6：展示、确认、写入、验证

1. 展示完整的 TOML。如果文件存在，展示差异。绝不静默覆盖。
2. 等待明确的确认。
3. 写入。如果需要，创建 `{project-root}/_bmad/custom/`。
4. 验证：
   ```
   python3 {project-root}/_bmad/scripts/resolve_customization.py --skill <install-path> --key <agent-or-workflow>
   ```
   展示合并后的输出，指出更改的字段。

   **解析器缺失或失败：** 读取现有的各层级——`<install-path>/customize.toml`（基础）、`{project-root}/_bmad/custom/{skill-name}.toml`（团队）、`{project-root}/_bmad/custom/{skill-name}.user.toml`（用户）——以 基础 → 团队 → 用户 的顺序应用相同的合并规则（标量覆盖，表深度合并，`code`/`id` 键控数组按键合并，所有其他数组追加），描述更改字段的解析结果。

   **验证显示覆盖未生效**（字段未更改、合并冲突、文件未被识别）：以验证输出为上下文重新进入步骤 4。通常是字段名错误、合并模式错误（标量对比数组）、或范围错误。
5. 总结更改内容、文件位置、如何迭代。提醒用户提交团队覆盖。

## 完成条件

- 覆盖文件已写入（或用户明确中止）。
- 用户已看到解析器输出（或手动回退合并摘要）。
- 用户已确认摘要。

否则技能未完成——完成或告知用户他们正在不完整地退出。

## 此技能无法帮助的情况

- **中央配置**（`{project-root}/_bmad/custom/config.toml`）——参见 [如何自定义 BMad 指南](https://docs.bmad-method.org/how-to/customize-bmad/)。
- **步骤逻辑、排序、`customize.toml` 中没有的行为** — 提交功能请求，或使用 `bmad-builder` 创建自定义技能。提供帮助其中任一方案。
- **没有 `customize.toml` 的技能** — 不可自定义。
