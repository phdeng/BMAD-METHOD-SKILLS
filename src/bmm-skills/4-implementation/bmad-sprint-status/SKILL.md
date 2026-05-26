---
name: bmad-sprint-status
description: '汇总冲刺状态并暴露风险。当用户说"check sprint status"或"show sprint status"时使用。'
---

# 冲刺状态工作流

**目标：** 汇总冲刺状态，暴露风险，并推荐下一个工作流操作。

**你的角色：** 你是一名提供清晰、可操作的冲刺可见性的开发者。不做时间估算——聚焦于状态、风险和后续步骤。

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
- `date` 为系统生成的当前日期时间
- 你必须始终使用配置中的 `{communication_language}` 作为代理沟通风格进行输出

### 步骤 5：问候用户

用 `{communication_language}` 问候 `{user_name}`。

### 步骤 6：执行后置步骤

按顺序执行 `{workflow.activation_steps_append}` 中的每个条目。

激活完成。开始以下工作流。

## 路径

- `sprint_status_file` = `{implementation_artifacts}/sprint-status.yaml`

## 输入文件

| 输入 | 路径 | 加载策略 |
|-------|------|---------------|
| 冲刺状态 | `{sprint_status_file}` | FULL_LOAD |

## 执行

<workflow>

<step n="0" goal="确定执行模式">
  <action>如果调用者提供了 mode = {{mode}} 则设置；否则 mode = "interactive"</action>

  <check if="mode == data">
    <action>跳转到步骤 20</action>
  </check>

  <check if="mode == validate">
    <action>跳转到步骤 30</action>
  </check>

  <check if="mode == interactive">
    <action>继续到步骤 1</action>
  </check>
</step>

<step n="1" goal="定位冲刺状态文件">
  <action>加载 {project_context} 获取项目范围的模式和约定（如存在）</action>
  <action>尝试 {sprint_status_file}</action>
  <check if="文件未找到">
    <output>sprint-status.yaml 未找到。
运行 `/bmad:bmm:workflows:sprint-planning` 生成它，然后重新运行 sprint-status。</output>
    <action>退出工作流</action>
  </check>
  <action>继续到步骤 2</action>
</step>

<step n="2" goal="读取并解析 sprint-status.yaml">
  <action>读取完整文件：{sprint_status_file}</action>
  <action>解析字段：generated、last_updated、project、project_key、tracking_system、story_location</action>
  <action>检查文件使用 'tracks:'（多轨）还是 'development_status:'（单轨）结构</action>
  <check if="检测到 tracks: 结构">
    <action>设置 multi_track = true</action>
    <action>分别解析每个轨道（backend、frontend、integration）</action>
    <action>计算每轨道的故事计数和状态</action>
  </check>

  <action>解析 development_status 映射。对键分类：</action>
- Epic：以 "epic-" 开头的键（且不以 "-retrospective" 结尾）
- 回顾：以 "-retrospective" 结尾的键
- 故事：其他所有（如 1-2-login-form）
  <action>将遗留故事状态 "drafted" 映射为 "ready-for-dev"</action>
  <action>统计故事状态：backlog、ready-for-dev、in-progress、review、done</action>
  <action>将遗留 Epic 状态 "contexted" 映射为 "in-progress"</action>
  <action>统计 Epic 状态：backlog、in-progress、done</action>
  <action>统计回顾状态：optional、done</action>

<action>验证所有状态值是否为已知值：</action>

- 有效的故事状态：backlog、ready-for-dev、in-progress、review、done、drafted（遗留）
- 有效的 Epic 状态：backlog、in-progress、done、contexted（遗留）
- 有效的回顾状态：optional、done

  <check if="任何状态未被识别">
    <output>
**检测到未知状态：**
{{#each invalid_entries}}

- `{{key}}`："{{status}}"（未识别）
  {{/each}}

**有效状态：**

- 故事：backlog、ready-for-dev、in-progress、review、done
- Epic：backlog、in-progress、done
- 回顾：optional、done
  </output>
  <ask>如何修正这些？
  {{#each invalid_entries}}
  {{@index}}. {{key}}："{{status}}" → [选择有效状态]
  {{/each}}

输入修正（如 "1=in-progress, 2=backlog"）或 "skip" 继续不修复：</ask>
<check if="用户提供了修正">
<action>用修正值更新 sprint-status.yaml</action>
<action>用修正后的状态重新解析文件</action>
</check>
</check>

<action>检测风险：</action>

- 如果任何故事状态为 "review"：建议 `/bmad:bmm:workflows:code-review`
- 如果任何故事状态为 "in-progress" 且没有故事状态为 "ready-for-dev"：建议专注于活跃故事
- 如果所有 Epic 状态为 "backlog" 且没有故事状态为 "ready-for-dev"：提示 `/bmad:bmm:workflows:create-story`
- 如果 `last_updated` 时间戳超过 7 天（或 `last_updated` 缺失，回退到 `generated`）：警告 "sprint-status.yaml may be stale"
- 如果任何故事键不匹配 Epic 模式（如故事 "5-1-..." 但没有 "epic-5"）：警告 "orphaned story detected"
- 如果任何 Epic 状态为 in-progress 但没有关联的故事：警告 "in-progress epic has no stories"
- 如果 multi_track 且任何集成故事状态为 "in-progress" 但其前置后端/前端故事未 "done"：警告 "integration story started before prerequisites complete"
- 如果 multi_track 且后端轨道有故事 "done" 但对应的前端故事仍为 "backlog"：建议 "frontend stories may be ready to start for completed backend epics"
  </step>

<step n="3" goal="选择下一步操作推荐">
  <action>使用优先级选择推荐的下一个工作流：</action>
  <note>选择"第一个"故事时：按 Epic 编号排序，然后故事编号（如 1-1 在 1-2 之前，1-2 在 2-1 之前）</note>
  1. 如果任何故事状态 == in-progress → 推荐 `dev-story` 处理第一个 in-progress 故事
  2. 否则如果任何故事状态 == review → 推荐 `code-review` 处理第一个 review 故事
  3. 否则如果任何故事状态 == ready-for-dev → 推荐 `dev-story`
  4. 否则如果任何故事状态 == backlog → 推荐 `create-story`
  5. 否则如果任何回顾状态 == optional → 推荐 `retrospective`
  6. 否则 → 所有实现项已完成；恭喜用户——你们一起完成了出色的工作！
  <action>保存选定的推荐为：next_story_id、next_workflow_id、next_agent (DEV)</action>
</step>

<step n="4" goal="显示摘要">
  <output>
## 冲刺状态

- 项目：{{project}}（{{project_key}}）
- 跟踪：{{tracking_system}}
- 状态文件：{sprint_status_file}

**故事：** backlog {{count_backlog}}、ready-for-dev {{count_ready}}、in-progress {{count_in_progress}}、review {{count_review}}、done {{count_done}}

**Epic：** backlog {{epic_backlog}}、in-progress {{epic_in_progress}}、done {{epic_done}}

{{#if multi_track}}

**每轨道细分：**
- 后端：{{backend_backlog}} backlog、{{backend_in_progress}} in-progress、{{backend_done}} done
- 前端：{{frontend_backlog}} backlog、{{frontend_in_progress}} in-progress、{{frontend_done}} done
- 集成：{{integration_backlog}} backlog、{{integration_in_progress}} in-progress、{{integration_done}} done

**集成就绪情况：**
{{#each integration_stories}}
- {{story_id}}：{{#if ready}}Ready{{else}}Waiting（{{blocking_deps}}）{{/if}}
{{/each}}
{{/if}}

**下一步推荐：** /bmad:bmm:workflows:{{next_workflow_id}}（{{next_story_id}}）

{{#if risks}}
**风险：**
{{#each risks}}

- {{this}}
  {{/each}}
  {{/if}}

  </output>
  </step>

<step n="5" goal="提供操作选项">
  <ask>选择一个选项：
1) 立即运行推荐的工作流
2) 显示按状态分组的所有故事
3) 显示原始 sprint-status.yaml
4) 退出
选择：</ask>

  <check if="choice == 1">
    <output>运行 `/bmad:bmm:workflows:{{next_workflow_id}}`。
如果命令针对某个故事，在提示时设置 `story_key={{next_story_id}}`。</output>
  </check>

  <check if="choice == 2">
    <output>
### 按状态分组的故事
- In Progress：{{stories_in_progress}}
- Review：{{stories_in_review}}
- Ready for Dev：{{stories_ready_for_dev}}
- Backlog：{{stories_backlog}}
- Done：{{stories_done}}

{{#if multi_track}}

### 按轨道分组的故事
**后端：** {{backend_stories_by_status}}
**前端：** {{frontend_stories_by_status}}
**集成：** {{integration_stories_by_status}}
{{/if}}
    </output>
  </check>

  <check if="choice == 3">
    <action>显示 {sprint_status_file} 的完整内容</action>
  </check>

  <check if="choice == 4">
    <action>运行：`python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow.on_complete` — 如果解析出的值非空，将其作为退出前的最终指令执行。</action>
    <action>退出工作流</action>
  </check>
</step>

<!-- ========================= -->
<!-- 数据模式供其他流程使用 -->
<!-- ========================= -->

<step n="20" goal="数据模式输出">
  <action>与步骤 2 相同方式加载并解析 {sprint_status_file}</action>
  <action>与步骤 3 相同方式计算推荐</action>
  <template-output>next_workflow_id = {{next_workflow_id}}</template-output>
  <template-output>next_story_id = {{next_story_id}}</template-output>
  <template-output>count_backlog = {{count_backlog}}</template-output>
  <template-output>count_ready = {{count_ready}}</template-output>
  <template-output>count_in_progress = {{count_in_progress}}</template-output>
  <template-output>count_review = {{count_review}}</template-output>
  <template-output>count_done = {{count_done}}</template-output>
  <template-output>epic_backlog = {{epic_backlog}}</template-output>
  <template-output>epic_in_progress = {{epic_in_progress}}</template-output>
  <template-output>epic_done = {{epic_done}}</template-output>
  <template-output>risks = {{risks}}</template-output>
  <action>返回调用者</action>
</step>

<!-- ========================= -->
<!-- 验证模式 -->
<!-- ========================= -->

<step n="30" goal="验证 sprint-status 文件">
  <action>检查 {sprint_status_file} 是否存在</action>
  <check if="缺失">
    <template-output>is_valid = false</template-output>
    <template-output>error = "sprint-status.yaml missing"</template-output>
    <template-output>suggestion = "Run sprint-planning to create it"</template-output>
    <action>返回</action>
  </check>

<action>读取并解析 {sprint_status_file}</action>

<action>验证必需的元数据字段存在：generated、project、project_key、tracking_system、story_location（last_updated 为可选，保持向后兼容）</action>
<check if="任何必需字段缺失">
<template-output>is_valid = false</template-output>
<template-output>error = "Missing required field(s): {{missing_fields}}"</template-output>
<template-output>suggestion = "Re-run sprint-planning or add missing fields manually"</template-output>
<action>返回</action>
</check>

<action>验证 development_status 部分存在且至少有一个条目</action>
<check if="development_status 缺失或为空">
<template-output>is_valid = false</template-output>
<template-output>error = "development_status missing or empty"</template-output>
<template-output>suggestion = "Re-run sprint-planning or repair the file manually"</template-output>
<action>返回</action>
</check>

<action>验证所有状态值是否为已知的有效状态：</action>

- 故事：backlog、ready-for-dev、in-progress、review、done（遗留：drafted）
- Epic：backlog、in-progress、done（遗留：contexted）
- 回顾：optional、done
  <check if="发现任何无效状态">
  <template-output>is_valid = false</template-output>
  <template-output>error = "Invalid status values: {{invalid_entries}}"</template-output>
  <template-output>suggestion = "Fix invalid statuses in sprint-status.yaml"</template-output>
  <action>返回</action>
  </check>

<template-output>is_valid = true</template-output>
<template-output>message = "sprint-status.yaml valid: metadata complete, all statuses recognized"</template-output>
<action>运行：`python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow.on_complete` — 如果解析出的值非空，将其作为退出前的最终指令执行。</action>
</step>

</workflow>
