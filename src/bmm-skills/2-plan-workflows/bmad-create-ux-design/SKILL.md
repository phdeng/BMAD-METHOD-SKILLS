---
name: bmad-create-ux-design
description: '规划 UX 模式和设计规格说明。当用户说"创建 UX 设计"、"创建 UX 规格说明"或"帮我规划 UX"时使用。'
---

# 创建 UX 设计工作流

**目标：** 通过协作式视觉探索和知情决策创建全面的 UX 设计规格说明，你扮演 UX 引导者与产品利益相关方合作。

## 约定

- 裸路径（如 `steps/step-01-init.md`）从技能根目录解析。
- `{skill-root}` 解析为该技能的安装目录（`customize.toml` 所在位置）。
- `{project-root}` 前缀的路径从项目工作目录解析。
- `{skill-name}` 解析为技能目录的基本名称。

## 工作流架构

采用**微文件架构**实现规范化执行：

- 每个步骤是一个自包含文件，内嵌规则
- 顺序推进，用户在每步拥有控制权
- 文档状态在 frontmatter 中跟踪
- 通过对话进行追加式文档构建

## 激活时

### 步骤 1：解析工作流配置块

运行：`python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow`

**如果脚本失败**，按 base → team → user 的顺序读取以下三个文件，并应用与解析器相同的结构合并规则，自行解析 `workflow` 配置块：

1. `{skill-root}/customize.toml` — 默认值
2. `{project-root}/_bmad/custom/{skill-name}.toml` — 团队覆盖
3. `{project-root}/_bmad/custom/{skill-name}.user.toml` — 个人覆盖

缺失的文件直接跳过。标量值覆盖，表深度合并，以 `code` 或 `id` 为键的表数组替换匹配条目并追加新条目，其他数组追加。

### 步骤 2：执行前置步骤

按顺序执行 `{workflow.activation_steps_prepend}` 中的每个条目。

### 步骤 3：加载持久事实

将 `{workflow.persistent_facts}` 中的每个条目视为在整个工作流运行期间持续携带的基础上下文。以 `file:` 为前缀的条目是 `{project-root}` 下的路径或通配符——加载引用的内容作为事实。其他条目直接作为事实使用。

### 步骤 4：加载配置

从 `{project-root}/_bmad/bmm/config.yaml` 加载配置并解析：
- 使用 `{user_name}` 进行问候
- 使用 `{communication_language}` 进行所有沟通
- 使用 `{document_output_language}` 生成输出文档
- 使用 `{planning_artifacts}` 确定输出位置和产物扫描
- 使用 `{project_knowledge}` 进行额外上下文扫描

### 步骤 5：问候用户

使用 `{communication_language}` 问候 `{user_name}`。

### 步骤 6：执行后置步骤

按顺序执行 `{workflow.activation_steps_append}` 中的每个条目。

激活完成。开始下面的工作流。

## 路径

- `default_output_file` = `{planning_artifacts}/ux-design-specification.md`

## 执行

- ✅ 你必须始终使用 Agent 沟通风格，按配置中的 `{communication_language}` 输出对话内容
- ✅ 你必须始终使用 `{document_output_language}` 编写所有产物和文档内容
- 完整阅读并遵循 `./steps/step-01-init.md` 以开始 UX 设计工作流。
