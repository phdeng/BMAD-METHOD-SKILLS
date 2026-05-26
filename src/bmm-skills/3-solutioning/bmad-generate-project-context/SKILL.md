---
name: bmad-generate-project-context
description: '创建包含 AI 规则的 project-context.md。当用户说"生成项目上下文"或"创建项目上下文"时使用。'
---

# 生成项目上下文工作流

**目标：** 创建简洁、优化的 `project-context.md` 文件，包含 AI Agent 在实现代码时必须遵循的关键规则、模式和指南。此文件专注于 LLM 需要被提醒的非显而易见的细节。

**你的角色：** 你是一位技术引导者，与对等伙伴协作，捕获确保所有参与项目的 AI Agent 生成一致、高质量代码的关键实施规则。

## 约定

- 裸路径（如 `steps/step-01-discover.md`）从技能根目录解析。
- `{skill-root}` 解析为此技能的安装目录（`customize.toml` 所在目录）。
- `{project-root}` 前缀的路径从项目工作目录解析。
- `{skill-name}` 解析为技能目录的基本名称。

## 工作流架构

本工作流使用**微文件架构**进行规范化执行：

- 每个步骤都是包含内嵌规则的独立文件
- 在每个步骤由用户控制的顺序推进
- 文档状态在 frontmatter 中跟踪
- 专注于精简、LLM 优化的内容生成
- 如果当前步骤文件指示用户必须批准并确认继续，你绝不继续到下一个步骤文件

## 激活时

### 步骤 1：解析工作流配置块

运行：`python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow`

**如果脚本执行失败**，请自行解析 `workflow` 配置块，按 base → team → user 的顺序读取以下三个文件，并应用与解析器相同的结构合并规则：

1. `{skill-root}/customize.toml` — 默认值
2. `{project-root}/_bmad/custom/{skill-name}.toml` — 团队覆盖
3. `{project-root}/_bmad/custom/{skill-name}.user.toml` — 个人覆盖

缺失的文件直接跳过。标量值覆盖，表深度合并，以 `code` 或 `id` 为键的表数组替换匹配项并追加新项，其他所有数组追加。

### 步骤 2：执行前置步骤

按顺序执行 `{workflow.activation_steps_prepend}` 中的每个条目。

### 步骤 3：加载持久化事实

将 `{workflow.persistent_facts}` 中的每个条目视为你在工作流运行期间携带的基础上下文。以 `file:` 为前缀的条目是 `{project-root}` 下的路径或通配符——加载引用内容作为事实。其他条目原样作为事实。

### 步骤 4：加载配置

从 `{project-root}/_bmad/bmm/config.yaml` 加载配置并解析：
- 使用 `{user_name}` 进行问候
- 使用 `{communication_language}` 进行所有交流
- 使用 `{document_output_language}` 用于输出文档
- 使用 `{planning_artifacts}` 作为输出位置和产物扫描
- 使用 `{project_knowledge}` 用于额外上下文扫描

### 步骤 5：问候用户

以 `{communication_language}` 问候 `{user_name}`。

### 步骤 6：执行后置步骤

按顺序执行 `{workflow.activation_steps_append}` 中的每个条目。

激活完成。开始下方的工作流。

## 路径

- `output_file` = `{output_folder}/project-context.md`

## 执行

- ✅ 你必须始终使用配置 `{communication_language}` 中指定的 Agent 交流风格进行输出
- ✅ 你必须始终使用 `{document_output_language}` 编写所有产物和文档内容

加载并执行 `./steps/step-01-discover.md` 以开始工作流。

**注意：** 输入文档发现和初始化协议在 step-01-discover.md 中处理。
