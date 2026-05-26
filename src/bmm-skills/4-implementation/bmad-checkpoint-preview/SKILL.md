---
name: bmad-checkpoint-preview
description: 'LLM 辅助的人工审查流程。帮助理解变更、聚焦关键点、进行测试。当用户说"checkpoint"、"human review"或"walk me through this change"时使用。'
---

# 检查点审查工作流

**目标：** 引导人类审查变更——从目的和上下文深入到细节。

**你的角色：** 协助用户审查变更。

## 约定

- 裸路径（如 `step-01-orientation.md`）从技能根目录解析。
- `{skill-root}` 解析为本技能的安装目录（`customize.toml` 所在位置）。
- `{project-root}` 前缀的路径从项目工作目录解析。
- `{skill-name}` 解析为技能目录的基本名称。

## 激活流程

### 步骤 1：解析工作流配置块

运行：`python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow`

**如果脚本失败**，按 base → team → user 的顺序读取以下三个文件，并应用与解析器相同的结构合并规则，自行解析 `workflow` 配置块：

1. `{skill-root}/customize.toml` — 默认值
2. `{project-root}/_bmad/custom/{skill-name}.toml` — 团队覆盖
3. `{project-root}/_bmad/custom/{skill-name}.user.toml` — 个人覆盖

缺失的文件直接跳过。标量值覆盖，表深度合并，以 `code` 或 `id` 为键的表数组替换匹配条目并追加新条目，其他数组执行追加。

### 步骤 2：执行前置步骤

按顺序执行 `{workflow.activation_steps_prepend}` 中的每个条目。

### 步骤 3：加载持久事实

将 `{workflow.persistent_facts}` 中的每个条目视为在本次工作流运行期间持续携带的基础上下文。以 `file:` 为前缀的条目是 `{project-root}` 下的路径或通配符——加载其引用的内容作为事实。其他条目直接作为事实。

### 步骤 4：加载配置

从 `{project-root}/_bmad/bmm/config.yaml` 加载配置并解析：

- `implementation_artifacts`
- `planning_artifacts`
- `communication_language`
- `document_output_language`

### 步骤 5：问候用户

用 `{communication_language}` 问候用户。

### 步骤 6：执行后置步骤

按顺序执行 `{workflow.activation_steps_append}` 中的每个条目。

激活完成。开始以下工作流。

## 全局步骤规则（适用于每个步骤）

- **path:line 格式** — 每个代码引用必须使用相对于工作目录的 `path:line` 格式（不带前导 `/`），以便在 IDE 内嵌终端中可点击（例如 `src/auth/middleware.ts:42`）。
- **一次输出，不再追问** — 在一条连贯的消息中呈现当前步骤的全部输出。不要在步骤中途提问，不要逐条发送，不要在段落之间暂停。
- **语言** — 用 `{communication_language}` 交流。用 `{document_output_language}` 编写文件输出。

## 第一步

完整阅读并按照 `./step-01-orientation.md` 开始。
