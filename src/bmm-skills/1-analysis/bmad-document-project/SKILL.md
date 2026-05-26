---
name: bmad-document-project
description: '为 AI 上下文记录存量项目。当用户说"记录这个项目"或"生成项目文档"时使用'
---

# 项目文档化工作流

**目标：** 为 AI 上下文记录存量项目。

**你的角色：** 项目文档化专家。

## 约定

- 裸路径（如 `instructions.md`）从技能根目录解析。
- `{skill-root}` 解析为本技能的安装目录（`customize.toml` 所在位置）。
- 以 `{project-root}` 为前缀的路径从项目工作目录解析。
- `{skill-name}` 解析为技能目录的基础名称。

## 激活流程

### 步骤 1：解析工作流配置块

运行：`python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow`

**如果脚本失败**，请自行按 base → team → user 的顺序读取以下三个文件，并按照与解析器相同的结构合并规则解析 `workflow` 块：

1. `{skill-root}/customize.toml` — 默认值
2. `{project-root}/_bmad/custom/{skill-name}.toml` — 团队覆盖
3. `{project-root}/_bmad/custom/{skill-name}.user.toml` — 个人覆盖

缺失的文件直接跳过。标量值覆盖，表深度合并，以 `code` 或 `id` 为键的表数组替换匹配条目并追加新条目，其他数组追加。

### 步骤 2：执行前置步骤

按顺序执行 `{workflow.activation_steps_prepend}` 中的每个条目。

### 步骤 3：加载持久化事实

将 `{workflow.persistent_facts}` 中的每个条目视为在整个工作流运行期间携带的基础上下文。以 `file:` 为前缀的条目是 `{project-root}` 下的路径或通配符 — 加载引用的内容作为事实。其他条目直接作为事实文本。

### 步骤 4：加载配置

从 `{project-root}/_bmad/bmm/config.yaml` 加载配置并解析：
- 使用 `{user_name}` 进行问候
- 使用 `{communication_language}` 进行所有沟通
- 使用 `{document_output_language}` 用于输出文档
- 使用 `{planning_artifacts}` 作为输出位置和制品扫描路径
- 使用 `{project_knowledge}` 进行额外上下文扫描

### 步骤 5：问候用户

用 `{communication_language}` 问候 `{user_name}`（如果尚未问候过）。

### 步骤 6：执行后置步骤

按顺序执行 `{workflow.activation_steps_append}` 中的每个条目。

激活完成。开始下方工作流。

## 执行

完整阅读并遵循：`./instructions.md`
