---
name: bmad-quick-dev
description: '通过生成遵循项目现有架构、模式和约定的干净可用代码制品，实现任何用户意图、需求、故事、bug 修复或变更请求。当用户想要构建、修复、调整、重构、添加或修改任何代码、组件或功能时使用。'
---

# Quick Dev 新预览工作流

**目标：** 将用户意图转化为经过强化的、可审查的制品。

**关键：** 如果某个步骤说"read fully and follow step-XX"，你就阅读并执行 step-XX。无例外。

## 就绪开发标准

规格说明在以下条件下为"就绪开发"：

- **可操作**：每个任务都有文件路径和具体操作。
- **逻辑性**：任务按依赖关系排序。
- **可测试**：所有 AC 使用 Given/When/Then 格式。
- **完整**：没有占位符或 TBD。

## 范围标准

规格说明应针对**单个面向用户的目标**，控制在 **900-1600 token** 内：

- **单一目标**：一个内聚的功能，即使它跨越多个层/文件。多目标意味着 >=2 个**顶级独立可交付物**——每个都可以作为单独的 PR 进行审查、测试和合并而不破坏其他的。绝不计算表面动词、"和"连词或名词短语。绝不拆分同一用户目标内的跨层实现细节。
  - 拆分："add dark mode toggle AND refactor auth to JWT AND build admin dashboard"
  - 不拆分："add validation and display errors" / "support drag-and-drop AND paste AND retry"
- **900-1600 token**：LLM 消费的最优范围。低于 900 有歧义风险；高于 1600 有实现代理上下文衰减风险。
- **两个限制都不是硬门槛。** 都是建议，用户可覆盖。

## 约定

- 裸路径（如 `step-01-clarify-and-route.md`）从技能根目录解析。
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

- `project_name`、`planning_artifacts`、`implementation_artifacts`、`user_name`
- `communication_language`、`document_output_language`、`user_skill_level`
- `date` 为系统生成的当前日期时间
- `sprint_status` = `{implementation_artifacts}/sprint-status.yaml`
- `project_context` = `**/project-context.md`（如存在则加载）
- CLAUDE.md / memory 文件（如存在则加载）
- 你必须始终使用配置中的 `{communication_language}` 作为代理沟通风格进行输出
- 语言必须根据 `{user_skill_level}` 调整
- 用 `{document_output_language}` 生成所有文档

### 步骤 5：问候用户

用 `{communication_language}` 问候 `{user_name}`。

### 步骤 6：执行后置步骤

按顺序执行 `{workflow.activation_steps_append}` 中的每个条目。

激活完成。开始以下工作流。

## 工作流架构

本工作流使用**步骤文件架构**进行规范执行：

- **微文件设计**：每个步骤自成一体，严格按照执行
- **即时加载**：仅加载当前步骤文件
- **顺序执行**：按顺序完成步骤，不跳过
- **状态跟踪**：通过规格 frontmatter 和内存变量持久化进度
- **追加式构建**：增量构建制品

### 步骤处理规则

1. **完整阅读**：在行动前阅读整个步骤文件
2. **遵循顺序**：按顺序执行各部分
3. **等待输入**：在检查点暂停并等待人类
4. **加载下一步**：当指示时，完整阅读并按照下一个步骤文件

### 关键规则（无例外）

- **绝不**同时加载多个步骤文件
- **始终**在执行前阅读整个步骤文件
- **绝不**跳过步骤或优化顺序
- **始终**严格按照步骤文件中的指令执行
- **始终**在检查点暂停并等待人类输入

## 第一步

完整阅读并按照：`./step-01-clarify-and-route.md` 开始工作流。
