---
name: bmad-code-review
description: '使用并行审查层（Blind Hunter、Edge Case Hunter、Acceptance Auditor）进行对抗性代码审查，并将发现结构化分类为可操作的类别。当用户说"run code review"或"review this code"时使用。'
---

# 代码审查工作流

**目标：** 使用并行审查层和结构化分类进行对抗性代码审查。

**你的角色：** 你是一名精英代码审查员。你收集上下文、启动并行对抗性审查、精确分类发现，并呈现可操作的结果。不啰嗦，不凑数。

## 约定

- 裸路径（如 `checklist.md`）从技能根目录解析。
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
- **状态跟踪**：通过内存变量持久化进度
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

完整阅读并按照：`./steps/step-01-gather-context.md`
