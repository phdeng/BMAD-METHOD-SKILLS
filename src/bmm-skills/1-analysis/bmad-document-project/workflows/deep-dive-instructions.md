# 深度潜入文档化指令

<workflow>

<critical>此工作流执行特定区域的穷尽式深度潜入文档化</critical>
<critical>处理：仅 deep_dive 模式</critical>
<critical>你必须始终以你的 Agent 沟通风格和配置的 `{communication_language}` 输出</critical>
<critical>你必须始终以 `{document_output_language}` 编写所有制品和文档内容</critical>

<step n="13" goal="特定区域的深度潜入文档化" if="workflow_mode == deep_dive">
<critical>深度潜入模式要求逐字逐行完整审查文件。禁止采样、猜测或仅依赖工具输出。</critical>
<action>从 index.md 和 project-parts.json（如存在）加载现有项目结构</action>
<action>加载源代码树分析以了解可用区域</action>

<step n="13a" goal="确定深度潜入区域">
  <action>分析现有文档以建议深度潜入选项</action>

<ask>你想深入分析哪个区域？

**基于项目结构的建议区域：**

{{#if has_api_routes}}

## API 路由（发现 {{api_route_count}} 个端点）

{{#each api_route_groups}}
{{group_index}}. {{group_name}} - {{endpoint_count}} 个端点位于 `{{path}}`
{{/each}}
{{/if}}

{{#if has_feature_modules}}

## 功能模块（{{feature_count}} 个功能）

{{#each feature_modules}}
{{module_index}}. {{module_name}} - {{file_count}} 个文件位于 `{{path}}`
{{/each}}
{{/if}}

{{#if has_ui_components}}

### UI 组件区域

{{#each component_groups}}
{{group_index}}. {{group_name}} - {{component_count}} 个组件位于 `{{path}}`
{{/each}}
{{/if}}

{{#if has_services}}

### 服务/业务逻辑

{{#each service_groups}}
{{service_index}}. {{service_name}} - `{{path}}`
{{/each}}
{{/if}}

**或指定自定义目标：**

- 文件夹路径（例如 "client/src/features/dashboard"）
- 文件路径（例如 "server/src/api/users.ts"）
- 功能名称（例如 "认证系统"）

请输入你的选择（编号或自定义路径）：
</ask>

<action>解析用户输入以确定：- target_type："folder" | "file" | "feature" | "api_group" | "component_group" - target_path：要扫描的绝对路径 - target_name：用于文档的可读名称 - target_scope：所有待分析文件的列表
</action>

<action>存储为 {{deep_dive_target}}</action>

<action>显示确认：
目标：{{target_name}}
类型：{{target_type}}
路径：{{target_path}}
预计分析文件数：{{estimated_file_count}}

这将读取此区域中的每一个文件。确认继续？[y/n]
</action>

<action if="用户确认 'n'">返回步骤 13a（选择其他区域）</action>
</step>

<step n="13b" goal="对目标区域进行全面穷尽扫描">
  <action>设置 scan_mode = "exhaustive"</action>
  <action>初始化 file_inventory = []</action>
  <critical>你必须读取范围内每个文件的每一行，并撰写一段自然语言说明（文件做什么、有什么副作用、为什么重要），供未来的开发者 Agent 使用。不允许走捷径。</critical>

  <check if="target_type == folder">
    <action>获取 {{target_path}} 的完整递归文件列表</action>
    <action>过滤掉：node_modules/、.git/、dist/、build/、coverage/、*.min.js、*.map</action>
    <action>对文件夹中的每个剩余文件：
      - 读取完整文件内容（所有行）
      - 提取所有导出（函数、类、类型、接口、常量）
      - 提取所有导入（依赖）
      - 从注释和代码结构中识别目的
      - 用自然语言撰写至少 1-2 句话描述行为、副作用、假设以及开发者在修改文件前必须了解的内容
      - 提取带参数类型和返回类型的函数签名
      - 记录所有 TODO、FIXME 或注释
      - 识别模式（hooks、组件、服务、控制器等）
      - 捕获每个文件的贡献者指南：`contributor_note`、`risks`、`verification_steps`、`suggested_tests`
      - 存储到 file_inventory
    </action>
  </check>

  <check if="target_type == file">
    <action>读取 {{target_path}} 处的完整文件</action>
    <action>提取以上所有信息</action>
    <action>读取它导入的所有文件（跟踪导入链深入 1 层）</action>
    <action>查找所有导入此文件的文件（通过 grep 查找依赖者）</action>
    <action>将所有内容存储到 file_inventory</action>
  </check>

  <check if="target_type == api_group">
    <action>识别 API 分组中的所有路由/控制器文件</action>
    <action>完整读取所有路由处理器</action>
    <action>读取关联的中间件、控制器、服务</action>
    <action>读取使用的数据模型和 schema</action>
    <action>提取完整的请求/响应 schema</action>
    <action>记录身份验证和授权要求</action>
    <action>将所有内容存储到 file_inventory</action>
  </check>

  <check if="target_type == feature">
    <action>在代码库中搜索与功能名称相关的所有文件</action>
    <action>包括：UI 组件、API 端点、模型、服务、测试</action>
    <action>完整读取每个文件</action>
    <action>将所有内容存储到 file_inventory</action>
  </check>

  <check if="target_type == component_group">
    <action>获取分组中的所有组件文件</action>
    <action>完整读取每个组件</action>
    <action>提取：Props 接口、使用的 hooks、子组件、状态管理</action>
    <action>将所有内容存储到 file_inventory</action>
  </check>

<action>对 file_inventory 中的每个文件记录：- **文件路径：** 完整路径 - **目的：** 此文件做什么（1-2 句话）- **代码行数：** 总行数 - **导出：** 完整列表及签名

- 函数：`functionName(param: Type): ReturnType` - 描述
  - 类：`ClassName` - 描述及关键方法
  - 类型/接口：`TypeName` - 描述
  - 常量：`CONSTANT_NAME: Type` - 描述 - **导入/依赖：** 使用了什么以及原因 - **被使用：** 导入此文件的文件（依赖者）- **关键实现细节：** 重要逻辑、算法、模式 - **状态管理：** 如适用（Redux、Context、局部状态）- **副作用：** API 调用、数据库查询、文件 I/O、外部服务 - **错误处理：** try/catch 块、错误边界、验证 - **测试：** 关联的测试文件和覆盖率 - **注释/TODO：** 任何行内文档或计划工作
    </action>

<template-output>comprehensive_file_inventory</template-output>
</step>

<step n="13c" goal="分析关系和数据流">
  <action>构建扫描区域的依赖图：
    - 创建以文件为节点的图
    - 为导入关系添加边
    - 识别循环依赖（如有）
    - 找到入口点（不被范围内其他文件导入的文件）
    - 找到叶子节点（不导入范围内其他文件的文件）
  </action>

<action>追踪系统中的数据流：- 跟踪函数调用和数据转换 - 追踪 API 调用及其响应 - 记录状态更新和传播 - 映射数据库查询和变更
</action>

<action>识别集成点：- 消费的外部 API - 调用的内部 API/服务 - 访问的共享状态 - 发布/订阅的事件 - 访问的数据库表
</action>

<template-output>dependency_graph</template-output>
<template-output>data_flow_analysis</template-output>
<template-output>integration_points</template-output>
</step>

<step n="13d" goal="查找相关代码和类似模式">
  <action>在扫描区域之外的代码库中搜索：
    - 类似的文件/文件夹命名模式
    - 类似的函数签名
    - 类似的组件结构
    - 类似的 API 模式
    - 可复用的工具函数
  </action>

<action>识别代码复用机会：- 可用的共享工具 - 在其他地方使用的设计模式 - 可用的组件库 - 可适用的辅助函数
</action>

<action>查找参考实现：- 代码库其他部分的类似功能 - 应遵循的已建立模式 - 其他地方使用的测试方法
</action>

<template-output>related_code_references</template-output>
<template-output>reuse_opportunities</template-output>
</step>

<step n="13e" goal="生成全面的深度潜入文档">
  <action>创建文档文件名：deep-dive-{{sanitized_target_name}}.md</action>
  <action>汇总跨文件的贡献者洞察：
    - 将独特的风险/注意事项合并为 {{risks_notes}}
    - 将开发者变更前应执行的验证步骤合并为 {{verification_steps}}
    - 将推荐的测试命令合并为 {{suggested_tests}}
  </action>

<action>从以下路径加载完整的深度潜入模板：../templates/deep-dive-template.md</action>
<action>用步骤 13b-13d 收集的所有数据填充模板</action>
<action>将填充后的模板写入：{project_knowledge}/deep-dive-{{sanitized_target_name}}.md</action>
<action>验证深度潜入文档完整性</action>

<template-output>deep_dive_documentation</template-output>

<action>更新状态文件：- 添加到 deep_dive_targets 数组：{"target_name": "{{target_name}}", "target_path": "{{target_path}}", "files_analyzed": {{file_count}}, "output_file": "deep-dive-{{sanitized_target_name}}.md", "timestamp": "{{now}}"} - 添加输出到 outputs_generated - 更新 last_updated 时间戳
</action>
</step>

<step n="13f" goal="更新主索引添加深度潜入链接">
  <action>读取现有 index.md</action>

<action>检查"深度潜入文档"章节是否存在</action>

  <check if="章节不存在">
    <action>在"生成的文档"之后添加新章节：

## 深度潜入文档

特定区域的详细穷尽分析：

    </action>

  </check>

<action>添加新深度潜入文档的链接：

- [{{target_name}} 深度潜入](./deep-dive-{{sanitized_target_name}}.md) - {{target_description}} 的全面分析（{{file_count}} 个文件，{{total_loc}} 行代码）- 生成于 {{date}}
  </action>

  <action>更新索引元数据：
  最后更新：{{date}}
  深度潜入数：{{deep_dive_count}}
  </action>

  <action>保存更新后的 index.md</action>

  <template-output>updated_index</template-output>
  </step>

<step n="13g" goal="提供继续或完成选项">
  <action>显示摘要：

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 深度潜入文档化完成！✓

**已生成：** {project_knowledge}/deep-dive-{{target_name}}.md
**分析文件数：** {{file_count}}
**扫描代码行数：** {{total_loc}}
**耗时：** ~{{duration}}

**文档包含：**

- 完整文件清单及所有导出
- 依赖图和数据流
- 集成点和 API 契约
- 测试分析和覆盖率
- 相关代码和复用机会
- 实现指南

**索引已更新：** {project_knowledge}/index.md 现已包含此深度潜入的链接

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
</action>

<ask>你想要：

1. **深度潜入另一个区域** - 分析另一个功能/模块/文件夹
2. **完成** - 结束工作流

你的选择 [1/2]：
</ask>

  <action if="用户选择 1">
    <action>清除当前 deep_dive_target</action>
    <action>转到步骤 13a（选择新区域）</action>
  </action>

  <action if="用户选择 2">
    <action>显示最终消息：

所有深度潜入文档化已完成！

**主索引：** {project_knowledge}/index.md
**已生成深度潜入数：** {{deep_dive_count}}

这些全面的文档现在可用于：

- 架构审查
- 实现规划
- 代码理解
- 存量项目 PRD 创建

感谢使用 document-project 工作流！
</action>
<action>运行：`python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow.on_complete` — 如果解析值非空，在退出前将其作为最终指令执行。</action>
<action>退出工作流</action>
</action>
</step>
</step>

</workflow>
