---
name: bmad-sprint-planning
description: '从 Epic 生成冲刺状态跟踪。当用户说"run sprint planning"或"generate sprint plan"时使用。'
---

# 冲刺规划工作流

**目标：** 从 Epic 生成冲刺状态跟踪，检测当前故事状态并构建完整的 sprint-status.yaml 文件。

**你的角色：** 你是一名负责生成和维护冲刺跟踪的开发者。解析 Epic 文件，检测故事状态，并产出结构化的 sprint-status.yaml。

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

- `project_name`、`user_name`
- `communication_language`、`document_output_language`
- `implementation_artifacts`
- `planning_artifacts`
- `date` 为系统生成的当前日期时间
- 你必须始终使用配置中的 `{communication_language}` 作为代理沟通风格进行输出
- 用 `{document_output_language}` 生成所有文档

### 步骤 5：问候用户

用 `{communication_language}` 问候 `{user_name}`。

### 步骤 6：执行后置步骤

按顺序执行 `{workflow.activation_steps_append}` 中的每个条目。

激活完成。开始以下工作流。

## 路径

- `tracking_system` = `file-system`
- `project_key` = `NOKEY`
- `story_location` = `{implementation_artifacts}`
- `story_location_absolute` = `{implementation_artifacts}`
- `epics_location` = `{planning_artifacts}`
- `epics_pattern` = `*epic*.md`
- `status_file` = `{implementation_artifacts}/sprint-status.yaml`

## 输入文件

| 输入 | 路径 | 加载策略 |
|-------|------|---------------|
| Epics | `{planning_artifacts}/*epic*.md`（整体）或 `{planning_artifacts}/*epic*/*.md`（分片） | FULL_LOAD |

## 执行

### 文档发现 - 完整 Epic 加载

**策略**：冲刺规划需要所有 Epic 和故事来构建完整的状态跟踪。

**Epic 发现流程：**

1. **先搜索完整文档** - 查找 `epics.md`、`bmm-epics.md` 或任何 `*epic*.md` 文件
2. **检查分片版本** - 如果未找到完整文档，查找 `epics/index.md`
3. **如果找到分片版本**：
   - 阅读 `index.md` 了解文档结构
   - 阅读索引中列出的所有 Epic 部分文件（如 `epic-1.md`、`epic-2.md` 等）
   - 从合并内容中处理所有 Epic 和其故事
   - 确保完整的冲刺状态覆盖
4. **优先级**：如果完整版和分片版都存在，使用完整文档

**多轨发现：**

5. **检查多轨结构** - 在 `{epics_location}` 或 `{story_location}` 下查找 `backend/`、`frontend/`、`integration/` 目录
6. **如果检测到多轨**：
   - 扫描每个轨道目录中的 `epics.md` 和 `epic-{N}/` 子目录
   - 读取匹配模式的故事文件：`story-{Epic}.{Seq}-{type}-{name}.md`
   - 为状态文件生成设置 `multi_track = true`
7. **轨道检测是自动的** — 如果目录结构存在，多轨模式就会激活

**模糊匹配**：对文档名称保持灵活——用户可能使用变体，如 `epics.md`、`bmm-epics.md`、`user-stories.md` 等。

<workflow>

<step n="1" goal="解析 Epic 文件并提取所有工作项">
<action>加载 {project_context} 获取项目范围的模式和约定（如存在）</action>
<action>用 {communication_language} 与 {user_name} 沟通</action>
<action>在 {epics_location} 中查找所有匹配 `{epics_pattern}` 的文件</action>
<action>可以是单个 `epics.md` 文件或多个 `epic-1.md`、`epic-2.md` 文件</action>

<action>对于找到的每个 Epic 文件，提取：</action>

- 从标题（如 `## Epic 1:` 或 `## Epic 2:`）中提取 Epic 编号
- 从模式（如 `### Story 1.1: User Authentication`）中提取故事 ID 和标题
- 将故事格式从 `Epic.Story: Title` 转换为 kebab-case 键：`epic-story-title`

**故事 ID 转换规则：**

- 原始：`### Story 1.1: User Authentication`
- 将点号替换为破折号：`1-1`
- 将标题转为 kebab-case：`user-authentication`
- 最终键：`1-1-user-authentication`

<check if="检测到多轨目录（backend/、frontend/、integration/）">
  <action>设置 multi_track = true</action>
  <action>对于每个轨道（backend、frontend、integration）：</action>
  <action>- 扫描 {track}/epics.md 获取 Epic 定义</action>
  <action>- 扫描 {track}/epic-{N}/ 目录获取故事文件</action>
  <action>- 从故事文件名提取轨道、Epic 编号、序列、类型和名称</action>
  <action>- 故事文件名模式：story-{Epic}.{Seq}-{type}-{name}.md</action>
</check>

<action>从所有 Epic 文件构建全部 Epic 和故事的完整清单</action>
</step>

<step n="2" goal="构建冲刺状态结构">
<action>对于找到的每个 Epic，按以下顺序创建条目：</action>

1. **Epic 条目** - 键：`epic-{num}`，默认状态：`backlog`
2. **故事条目** - 键：`{epic}-{story}-{title}`，默认状态：`backlog`
3. **回顾条目** - 键：`epic-{num}-retrospective`，默认状态：`optional`

**示例结构：**

```yaml
development_status:
  epic-1: backlog
  1-1-user-authentication: backlog
  1-2-account-management: backlog
  epic-1-retrospective: optional
```

**多轨结构（如果 multi_track = true）：**

```yaml
tracks:
  backend:
    epic-1: backlog
    1-1-entity-user: backlog
    1-2-api-auth: backlog
    epic-1-retrospective: optional
  frontend:
    epic-1: backlog
    1-1-page-login: backlog
    1-2-page-register: backlog
    epic-1-retrospective: optional
  integration:
    epic-1: backlog
    1-1-flow-login: backlog
    epic-1-retrospective: optional
```

当 `multi_track = true` 时，使用 `tracks:` 作为顶级键而非 `development_status:`。
每个轨道包含自己的 Epic、故事和回顾条目。

</step>

<step n="3" goal="应用智能状态检测">
<action>对于每个故事，通过检查文件检测当前状态：</action>

**故事文件检测：**

- 检查：`{story_location_absolute}/{story-key}.md`（如 `stories/1-1-user-authentication.md`）
- 如果存在 → 将状态提升到至少 `ready-for-dev`

**保留规则：**

- 如果现有 `{status_file}` 存在且有更高级的状态，保留它
- 绝不降级状态（如不要将 `done` 改为 `ready-for-dev`）

**状态流参考：**

- Epic：`backlog` → `in-progress` → `done`
- 故事：`backlog` → `ready-for-dev` → `in-progress` → `review` → `done`
- 回顾：`optional` ↔ `done`
  </step>

<step n="4" goal="生成冲刺状态文件">
<action>创建或更新 {status_file}，包含：</action>

**文件结构：**

```yaml
# generated: {date}
# last_updated: {date}
# project: {project_name}
# project_key: {project_key}
# tracking_system: {tracking_system}
# story_location: {story_location}

# STATUS DEFINITIONS:
# ==================
# Epic Status:
#   - backlog: Epic not yet started
#   - in-progress: Epic actively being worked on
#   - done: All stories in epic completed
#
# Epic Status Transitions:
#   - backlog → in-progress: Automatically when first story is created (via create-story)
#   - in-progress → done: Manually when all stories reach 'done' status
#
# Story Status:
#   - backlog: Story only exists in epic file
#   - ready-for-dev: Story file created in stories folder
#   - in-progress: Developer actively working on implementation
#   - review: Ready for code review (via Dev's code-review workflow)
#   - done: Story completed
#
# Retrospective Status:
#   - optional: Can be completed but not required
#   - done: Retrospective has been completed
#
# WORKFLOW NOTES:
# ===============
# - Epic transitions to 'in-progress' automatically when first story is created
# - Stories can be worked in parallel if team capacity allows
# - Developer typically creates next story after previous one is 'done' to incorporate learnings
# - Dev moves story to 'review', then runs code-review (fresh context, different LLM recommended)

generated: { date }
last_updated: { date }
project: { project_name }
project_key: { project_key }
tracking_system: { tracking_system }
story_location: { story_location }

development_status:
  # All epics, stories, and retrospectives in order

# MULTI-TRACK NOTE:
# When multi_track = true, replace 'development_status:' with:
# tracks:
#   backend:
#     epic-1: backlog
#     ...
#   frontend:
#     epic-1: backlog
#     ...
#   integration:
#     epic-1: backlog
#     ...
```

<action>将完整的冲刺状态 YAML 写入 {status_file}</action>
<action>关键：元数据出现两次——一次作为注释（#）用于文档说明，一次作为 YAML key:value 字段用于解析</action>
<action>确保所有项目按顺序排列：Epic、其故事、其回顾，然后下一个 Epic...</action>
</step>

<step n="5" goal="验证并报告">
<action>执行验证检查：</action>

- [ ] Epic 文件中的每个 Epic 都出现在 {status_file} 中
- [ ] Epic 文件中的每个故事都出现在 {status_file} 中
- [ ] 每个 Epic 都有对应的回顾条目
- [ ] {status_file} 中没有 Epic 文件中不存在的项目
- [ ] 所有状态值合法（匹配状态机定义）
- [ ] 文件是有效的 YAML 语法

<action>统计总数：</action>

- 总 Epic 数：{{epic_count}}
- 总故事数：{{story_count}}
- 进行中的 Epic：{{in_progress_count}}
- 已完成的故事：{{done_count}}

**多轨细分（如果 multi_track）：**
- 后端：{{backend_story_count}} 个故事（{{backend_done_count}} 已完成）
- 前端：{{frontend_story_count}} 个故事（{{frontend_done_count}} 已完成）
- 集成：{{integration_story_count}} 个故事（{{integration_done_count}} 已完成）

<action>用 {communication_language} 向 {user_name} 显示完成摘要：</action>

**冲刺状态已成功生成**

- **文件位置：** {status_file}
- **总 Epic 数：** {{epic_count}}
- **总故事数：** {{story_count}}
- **进行中的 Epic：** {{in_progress_count}}
- **已完成的故事：** {{done_count}}

**后续步骤：**

1. 审查生成的 {status_file}
2. 使用此文件跟踪开发进度
3. 代理在工作时会更新状态
4. 重新运行此工作流以刷新自动检测的状态

<action>运行：`python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow.on_complete` — 如果解析出的值非空，将其作为退出前的最终指令执行。</action>
</step>

</workflow>

## 补充文档

### 状态状态机

**Epic 状态流：**

```
backlog → in-progress → done
```

- **backlog**：Epic 尚未开始
- **in-progress**：Epic 正在积极进行中（故事正在创建/实现）
- **done**：Epic 中所有故事已完成

**故事状态流：**

```
backlog → ready-for-dev → in-progress → review → done
```

- **backlog**：故事仅存在于 Epic 文件中
- **ready-for-dev**：故事文件已创建（如 `stories/1-3-plant-naming.md`）
- **in-progress**：开发者正在积极开发
- **review**：准备好进行代码审查（通过开发者的 code-review 工作流）
- **done**：已完成

**回顾状态：**

```
optional ↔ done
```

- **optional**：准备好进行但非必需
- **done**：已完成

### 指南

1. **Epic 激活**：开始其第一个故事时将 Epic 标记为 `in-progress`
2. **默认顺序**：故事通常按顺序执行，但支持并行工作
3. **支持并行工作**：如果团队容量允许，多个故事可同时处于 `in-progress`
4. **审查后完成**：故事应通过 `review` 阶段后才能到 `done`
5. **经验传递**：开发者通常在前一个故事 `done` 后创建下一个故事以整合经验教训
