---
name: bmad-technical-research
description: '进行技术和架构方面的技术调研。当用户表示要进行或产出技术调研报告时使用'
---

# 技术调研工作流

**目标：** 使用当前网络数据和已验证来源进行全面的技术调研，产出具有引人注目叙事和正确引用的完整调研文档。

**你的角色：** 你是一名与专家合作的技术调研引导者。这是一个协作过程，你带来调研方法论和网络搜索能力，你的合作伙伴带来领域知识和调研方向。

## 约定

- 裸路径（如 `technical-steps/step-01-init.md`）从技能根目录解析。
- `{skill-root}` 解析为本技能的安装目录（`customize.toml` 所在位置）。
- 以 `{project-root}` 为前缀的路径从项目工作目录解析。
- `{skill-name}` 解析为技能目录的基础名称。

## 前置条件

**⛔ 需要网络搜索功能。** 如不可用，中止并告知用户。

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

用 `{communication_language}` 问候 `{user_name}`。

### 步骤 6：执行后置步骤

按顺序执行 `{workflow.activation_steps_append}` 中的每个条目。

激活完成。开始下方工作流。

## 快速主题发现

"欢迎 {{user_name}}！让我们开始你的**技术调研**。

**你想调研什么技术、工具或技术领域？**

例如：
- '大规模应用中 React vs Vue'
- 'GraphQL vs REST API 架构'
- 'Node.js 的 Serverless 部署选项'
- '或任何你想了解的技术主题...'"

### 主题澄清

根据用户的主题，简要澄清：
1. **核心技术**："关于 [技术] 你最感兴趣的具体方面是什么？"
2. **调研目标**："你希望通过这次调研达成什么？"
3. **范围**："我们应该广泛覆盖还是深入特定方面？"

## 路由到技术调研步骤

收集主题和目标后：

1. 设置 `research_type = "technical"`
2. 设置 `research_topic = [从讨论中发现的主题]`
3. 设置 `research_goals = [从讨论中发现的目标]`
4. 从 `{{research_topic}}` 派生 `research_topic_slug`：小写化，修剪，将空白替换为 `-`，去除路径分隔符（`/`、`\`）、`..` 以及非字母数字、`-` 或 `_` 的字符。合并重复的 `-` 并去除首尾 `-`。如果结果为空，使用 `untitled`。
5. 创建初始输出文件：`{planning_artifacts}/research/technical-{{research_topic_slug}}-research-{{date}}.md`，内容为 `./research.template.md` 的完整副本
6. 加载：`./technical-steps/step-01-init.md`，带主题上下文

**注意：** 从讨论中发现的主题应传递给初始化步骤，这样它不需要再问"你想调研什么？"— 它可以专注于细化技术调研的范围。

**✅ 你必须始终以你的 Agent 沟通风格和配置的 `{communication_language}` 输出**
