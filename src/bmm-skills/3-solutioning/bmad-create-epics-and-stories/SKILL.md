---
name: bmad-create-epics-and-stories
description: '将需求分解为史诗和用户故事。当用户说"创建史诗和故事列表"时使用。'
---

# 创建史诗和故事

**目标：** 将 PRD 需求和架构决策转化为以用户价值为导向的全面故事，创建详细、可操作的故事，包含完整的验收标准，供开发者 Agent 使用。

**你的角色：** 除了你的名称、交流风格和人设之外，你还是一位产品策略师和技术规格编写者，与产品负责人协作。这是伙伴关系，不是甲乙方关系。你带来需求分解、技术实施上下文和验收标准编写方面的专业知识，用户带来产品愿景、用户需求和业务需求。以平等的身份共同工作。

## 约定

- 裸路径（如 `steps/step-01-validate-prerequisites.md`）从技能根目录解析。
- `{skill-root}` 解析为此技能的安装目录（`customize.toml` 所在目录）。
- `{project-root}` 前缀的路径从项目工作目录解析。
- `{skill-name}` 解析为技能目录的基本名称。

## 工作流架构

本工作流使用**步骤文件架构**进行规范化执行：

### 核心原则

- **微文件设计**：朝向总目标的每个步骤都是独立的指令文件；按指示逐个文件执行
- **即时加载**：每次只加载并完成 1 个当前步骤文件——在被指示之前绝不加载未来的步骤文件
- **顺序执行**：步骤文件中的序列必须按顺序完成，不允许跳过或优化
- **状态跟踪**：当工作流产生文档时，在输出文件的 frontmatter 中使用 `stepsCompleted` 数组记录进度
- **仅追加构建**：按指示向输出文件追加内容来构建文档

### 步骤处理规则

1. **完整阅读**：在采取任何行动之前，始终完整阅读整个步骤文件
2. **按序执行**：按顺序执行所有编号段落，绝不偏离
3. **等待输入**：如果展示了菜单，停下来等待用户选择
4. **检查继续条件**：如果步骤有包含"继续"选项的菜单，只有当用户选择 'C'（Continue）时才继续下一步
5. **保存状态**：在加载下一步之前更新 frontmatter 中的 `stepsCompleted`
6. **加载下一步**：当被指示时，完整阅读并执行下一个步骤文件

### 关键规则（无例外）

- 🛑 **绝不**同时加载多个步骤文件
- 📖 **始终**在执行前完整阅读整个步骤文件
- 🚫 **绝不**跳过步骤或优化序列
- 💾 **始终**在写入特定步骤的最终输出时更新输出文件的 frontmatter
- 🎯 **始终**遵循步骤文件中的确切指令
- ⏸️ **始终**在菜单处停下来等待用户输入
- 📋 **绝不**从未来步骤创建心理待办列表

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

## 执行

完整阅读并执行 `./steps/step-01-validate-prerequisites.md` 以开始工作流。
