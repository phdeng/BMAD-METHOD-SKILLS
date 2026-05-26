# 项目文档化工作流路由器

<critical>所有响应使用 {communication_language} 进行沟通</critical>

<workflow>

<critical>此路由器确定工作流模式并委派给专门的子工作流</critical>

<step n="1" goal="检查是否可恢复并确定工作流模式">
<action>检查是否存在状态文件：{project_knowledge}/project-scan-report.json</action>

<check if="project-scan-report.json 存在">
  <action>读取状态文件并提取：时间戳、模式、扫描级别、当前步骤、已完成步骤、项目分类</action>
  <action>从状态文件中提取缓存的 project_type_id（如存在）</action>
  <action>计算状态文件的时间（当前时间 - last_updated）</action>

<ask>我发现了一个正在进行的工作流状态，来自 {{last_updated}}。

    **当前进度：**

    - 模式：{{mode}}
    - 扫描级别：{{scan_level}}
    - 已完成步骤：{{completed_steps_count}}/{{total_steps}}
    - 最后步骤：{{current_step}}
    - 项目类型：{{cached_project_types}}

    你想要：

    1. **从上次中断处恢复** - 从步骤 {{current_step}} 继续
    2. **重新开始** - 归档旧状态并开始新扫描
    3. **取消** - 不做任何更改退出

    你的选择 [1/2/3]：
</ask>

  <check if="用户选择 1">
    <action>设置 resume_mode = true</action>
    <action>设置 workflow_mode = {{mode}}</action>
    <action>从状态文件加载发现摘要</action>
    <action>从状态文件加载缓存的 project_type_id</action>

    <critical>恢复时的条件性 CSV 加载：</critical>
    <action>对每个缓存的 project_type_id，仅从 ./documentation-requirements.csv 加载对应行</action>
    <action>跳过加载 project-types.csv 和 architecture_registry.csv（恢复时不需要）</action>
    <action>存储加载的文档要求供后续步骤使用</action>

    <action>显示："正在从 {{current_step}} 恢复 {{workflow_mode}}，使用缓存的项目类型：{{cached_project_types}}"</action>

    <check if="workflow_mode == deep_dive">
      <action>完整阅读并遵循：./workflows/deep-dive-workflow.md（带恢复上下文）</action>
    </check>

    <check if="workflow_mode == initial_scan OR workflow_mode == full_rescan">
      <action>完整阅读并遵循：./workflows/full-scan-workflow.md（带恢复上下文）</action>
    </check>

  </check>

  <check if="用户选择 2">
    <action>创建归档目录：{project_knowledge}/.archive/</action>
    <action>将旧状态文件移动到：{project_knowledge}/.archive/project-scan-report-{{timestamp}}.json</action>
    <action>设置 resume_mode = false</action>
    <action>继续到步骤 0.5</action>
  </check>

  <check if="用户选择 3">
    <action>显示："退出工作流，不做任何更改。"</action>
    <action>退出工作流</action>
  </check>

  <check if="状态文件年龄 >= 24 小时">
    <action>显示："发现旧状态文件（>24 小时）。开始全新扫描。"</action>
    <action>将旧状态文件归档到：{project_knowledge}/.archive/project-scan-report-{{timestamp}}.json</action>
    <action>设置 resume_mode = false</action>
    <action>继续到步骤 0.5</action>
  </check>

</step>

<step n="3" goal="检查现有文档并确定工作流模式" if="resume_mode == false">
<action>检查 {project_knowledge}/index.md 是否存在</action>

<check if="index.md 存在">
  <action>读取现有 index.md 以提取元数据（日期、项目结构、部分数量）</action>
  <action>存储为 {{existing_doc_date}}、{{existing_structure}}</action>

<ask>我发现了现有文档，生成于 {{existing_doc_date}}。

你想要做什么？

1. **重新扫描整个项目** - 用最新变更更新所有文档
2. **深度潜入特定区域** - 为特定功能/模块/文件夹生成详细文档
3. **取消** - 保持现有文档不变

你的选择 [1/2/3]：
</ask>

  <check if="用户选择 1">
    <action>设置 workflow_mode = "full_rescan"</action>
    <action>显示："开始全项目重新扫描..."</action>
    <action>完整阅读并遵循：./workflows/full-scan-workflow.md</action>
    <action>子工作流完成后，继续到步骤 4</action>
  </check>

  <check if="用户选择 2">
    <action>设置 workflow_mode = "deep_dive"</action>
    <action>设置 scan_level = "exhaustive"</action>
    <action>显示："开始深度潜入文档化模式..."</action>
    <action>完整阅读并遵循：./workflows/deep-dive-workflow.md</action>
    <action>子工作流完成后，继续到步骤 4</action>
  </check>

  <check if="用户选择 3">
    <action>显示："保持现有文档不变。退出工作流。"</action>
    <action>退出工作流</action>
  </check>
</check>

<check if="index.md 不存在">
  <action>设置 workflow_mode = "initial_scan"</action>
  <action>显示："未发现现有文档。开始初始项目扫描..."</action>
  <action>完整阅读并遵循：./workflows/full-scan-workflow.md</action>
  <action>子工作流完成后，继续到步骤 4</action>
</check>

</step>

</workflow>
