# 全项目扫描指令

<workflow>

<critical>此工作流执行完整的项目文档化（步骤 1-12）</critical>
<critical>处理：initial_scan 和 full_rescan 模式</critical>
<critical>你必须始终以你的 Agent 沟通风格和配置的 `{communication_language}` 输出</critical>
<critical>你必须始终以 `{document_output_language}` 编写所有制品和文档内容</critical>

<step n="0.5" goal="为全新开始加载文档要求数据（恢复时不需要）" if="resume_mode == false">
<critical>数据加载策略 - 理解文档要求系统：</critical>

<action>向用户显示说明：

**项目类型检测的工作原理：**

此工作流使用一个综合性 CSV 文件来智能地记录你的项目：

**documentation-requirements.csv**（../documentation-requirements.csv）

- 包含 12 种项目类型（web、mobile、backend、cli、library、desktop、game、data、extension、infra、embedded）
- 24 列 schema 组合了项目类型检测和文档要求
- **检测列**：project_type_id、key_file_patterns（用于从代码库中识别项目类型）
- **要求列**：requires_api_scan、requires_data_models、requires_ui_components 等
- **模式列**：critical_directories、test_file_patterns、config_patterns 等
- 作为"扫描指南"— 告诉工作流在哪里查找和记录什么
- 示例：对于 project_type_id="web"，key_file_patterns 包含 "package.json;tsconfig.json;\*.config.js" 且 requires_api_scan=true

**何时加载文档要求：**

- **全新开始（initial_scan）**：加载所有 12 行 → 使用 key_file_patterns 检测类型 → 使用该行的要求
- **恢复**：仅加载缓存的 project_type_id 对应的文档要求行
- **全量重新扫描**：与全新开始相同（可能重新检测项目类型）
- **深度潜入**：仅加载被深度潜入部分的文档要求
  </action>

<action>正在为全新开始加载文档要求数据...</action>

<action>从 ../documentation-requirements.csv 加载 documentation-requirements.csv</action>
<action>存储所有 12 行，按 project_type_id 索引，用于项目检测和要求查询</action>
<action>显示："已加载 12 种项目类型的文档要求（web、mobile、backend、cli、library、desktop、game、data、extension、infra、embedded）"</action>

<action>显示："✓ 文档要求加载成功。准备开始项目分析。"</action>
</step>

<step n="0.6" goal="检查现有文档并确定工作流模式">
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
    <action>继续到下方扫描级别选择</action>
  </check>

  <check if="用户选择 2">
    <action>设置 workflow_mode = "deep_dive"</action>
    <action>设置 scan_level = "exhaustive"</action>
    <action>以 mode=deep_dive、scan_level=exhaustive 初始化状态文件</action>
    <action>跳转到步骤 13</action>
  </check>

  <check if="用户选择 3">
    <action>显示："保持现有文档不变。退出工作流。"</action>
    <action>退出工作流</action>
  </check>
</check>

<check if="index.md 不存在">
  <action>设置 workflow_mode = "initial_scan"</action>
  <action>继续到下方扫描级别选择</action>
</check>

<action if="workflow_mode != deep_dive">选择扫描级别</action>

<check if="workflow_mode == initial_scan OR workflow_mode == full_rescan">
  <ask>选择扫描深度级别：

**1. 快速扫描**（2-5 分钟）[默认]

- 基于模式的分析，不读取源文件
- 扫描：配置文件、包清单、目录结构
- 适用于：快速项目概览、初步了解
- 文件读取：最少（配置文件、README、package.json 等）

**2. 深度扫描**（10-30 分钟）

- 根据项目类型读取关键目录中的文件
- 扫描：文档要求中的所有关键路径
- 适用于：全面文档化以支持存量项目 PRD
- 文件读取：选择性（关键目录中的关键文件）

**3. 穷尽扫描**（30-120 分钟）

- 读取项目中的所有源文件
- 扫描：每个源文件（排除 node_modules、dist、build）
- 适用于：完整分析、迁移规划、详细审计
- 文件读取：完整（所有源文件）

你的选择 [1/2/3]（默认：1）：
</ask>

  <action if="用户选择 1 或按回车">
    <action>设置 scan_level = "quick"</action>
    <action>显示："使用快速扫描（基于模式，不读取源文件）"</action>
  </action>

  <action if="用户选择 2">
    <action>设置 scan_level = "deep"</action>
    <action>显示："使用深度扫描（按项目类型读取关键文件）"</action>
  </action>

  <action if="用户选择 3">
    <action>设置 scan_level = "exhaustive"</action>
    <action>显示："使用穷尽扫描（读取所有源文件）"</action>
  </action>

<action>初始化状态文件：{project_knowledge}/project-scan-report.json</action>
<critical>每次更新状态文件时，记录：步骤 ID、可读摘要（你实际做了什么）、精确时间戳以及写入的输出。模糊措辞不可接受。</critical>
<action>写入初始状态：
{
"workflow_version": "1.2.0",
"timestamps": {"started": "{{current_timestamp}}", "last_updated": "{{current_timestamp}}"},
"mode": "{{workflow_mode}}",
"scan_level": "{{scan_level}}",
"project_root": "{{project_root_path}}",
"project_knowledge": "{{project_knowledge}}",
"completed_steps": [],
"current_step": "step_1",
"findings": {},
"outputs_generated": ["project-scan-report.json"],
"resume_instructions": "从步骤 1 开始"
}
</action>
<action>从步骤 1 继续标准工作流</action>
</check>
</step>

<step n="1" goal="检测项目结构并分类项目类型" if="workflow_mode != deep_dive">
<action>询问用户："要记录的项目根目录是什么？"（默认：当前工作目录）</action>
<action>存储为 {{project_root_path}}</action>

<action>扫描 {{project_root_path}} 中的关键指标：

- 目录结构（是否存在 client/、server/、api/、src/、app/ 等）
- 关键文件（package.json、go.mod、requirements.txt 等）
- 与 project-types.csv 中 detection_keywords 匹配的技术标记
  </action>

<action>检测项目是否为：

- **单体应用**：单一内聚的代码库
- **Monorepo**：一个仓库中包含多个部分
- **多部分**：分离的客户端/服务端或类似架构
  </action>

<check if="检测到多个不同部分（例如 client/ 和 server/ 文件夹）">
  <action>列出检测到的部分及其路径</action>
  <ask>我检测到此项目中有多个部分：
  {{detected_parts_list}}

这正确吗？是否应该分别记录每个部分？[y/n]
</ask>

<action if="用户确认">设置 repository_type = "monorepo" 或 "multi-part"</action>
<action if="用户确认">对每个检测到的部分：- 识别根路径 - 使用 documentation-requirements.csv 中的 key_file_patterns 运行项目类型检测 - 存储为 project_parts 数组中的部分
</action>

<action if="用户否认或修正">请用户指定正确的部分及其路径</action>
</check>

<check if="检测到单一内聚项目">
  <action>设置 repository_type = "monolith"</action>
  <action>在 project_parts 数组中创建单个部分，root_path = {{project_root_path}}</action>
  <action>使用 documentation-requirements.csv 中的 key_file_patterns 运行项目类型检测</action>
</check>

<action>对每个部分，将检测到的技术和文件模式与 documentation-requirements.csv 中的 key_file_patterns 列匹配</action>
<action>为每个部分分配 project_type_id</action>
<action>为每个部分加载对应的 documentation_requirements 行</action>

<ask>我已对此项目进行了分类：
{{project_classification_summary}}

看起来正确吗？[y/n/edit]
</ask>

<template-output>project_structure</template-output>
<template-output>project_parts_metadata</template-output>

<action>立即更新状态文件：

- 添加到 completed_steps：{"step": "step_1", "status": "completed", "timestamp": "{{now}}", "summary": "分类为 {{repository_type}}，包含 {{parts_count}} 个部分"}
- 更新 current_step = "step_2"
- 用高层摘要更新 findings.project_classification
- **缓存 project_type_id**：添加 project_types 数组：[{"part_id": "{{part_id}}", "project_type_id": "{{project_type_id}}", "display_name": "{{display_name}}"}]
- 此缓存数据可在恢复时避免重新加载所有 CSV 文件 — 只需加载所需的 documentation_requirements 行
- 更新 last_updated 时间戳
- 写入状态文件
  </action>

<action>从内存中清除详细扫描结果，仅保留摘要："{{repository_type}}，{{parts_count}} 个部分，{{primary_tech}}"</action>
</step>

<step n="2" goal="发现现有文档并收集用户上下文" if="workflow_mode != deep_dive">
<action>对每个部分，使用以下模式扫描现有文档：
- README.md、README.rst、README.txt
- CONTRIBUTING.md、CONTRIBUTING.rst
- ARCHITECTURE.md、ARCHITECTURE.txt、docs/architecture/
- DEPLOYMENT.md、DEPLOY.md、docs/deployment/
- API.md、docs/api/
- docs/、documentation/、.github/ 文件夹中的所有文件
</action>

<action>创建 existing_docs 清单：

- 文件路径
- 文件类型（readme、architecture、api 等）
- 属于哪个部分（多部分项目）
  </action>

<ask>我发现了以下现有文档文件：
{{existing_docs_list}}

在分析此项目时，是否有其他重要文档或需要重点关注的区域？[提供路径或说明，或输入 'none']
</ask>

<action>将用户指导存储为 {{user_context}}</action>

<template-output>existing_documentation_inventory</template-output>
<template-output>user_provided_context</template-output>

<action>更新状态文件：

- 添加到 completed_steps：{"step": "step_2", "status": "completed", "timestamp": "{{now}}", "summary": "发现 {{existing_docs_count}} 个现有文档"}
- 更新 current_step = "step_3"
- 更新 last_updated 时间戳
  </action>

<action>从内存中清除详细文档内容，仅保留："发现 {{existing_docs_count}} 个文档"</action>
</step>

<step n="3" goal="分析每个部分的技术栈" if="workflow_mode != deep_dive">
<action>对 project_parts 中的每个部分：
  - 从 documentation_requirements 加载 key_file_patterns
  - 扫描部分根目录中的这些模式
  - 解析技术清单文件（package.json、go.mod、requirements.txt 等）
  - 提取：框架、语言、版本、数据库、依赖
  - 构建 technology_table，列包含：类别、技术、版本、理由
</action>

<action>根据检测到的技术栈确定架构模式：

- 使用 project_type_id 作为主要指标（例如 "web" → 分层/组件化，"backend" → 服务/API 导向）
- 考虑框架模式（例如 React → 组件层次结构，Express → 中间件管道）
- 在技术表中注明架构风格
- 为每个部分存储为 {{architecture_pattern}}
  </action>

<template-output>technology_stack</template-output>
<template-output>architecture_patterns</template-output>

<action>更新状态文件：

- 添加到 completed_steps：{"step": "step_3", "status": "completed", "timestamp": "{{now}}", "summary": "技术栈：{{primary_framework}}"}
- 更新 current_step = "step_4"
- 用每个部分的摘要更新 findings.technology_stack
- 更新 last_updated 时间戳
  </action>

<action>从内存中清除详细技术分析，仅保留："{{framework}} on {{language}}"</action>
</step>

<step n="4" goal="根据项目类型要求执行条件分析" if="workflow_mode != deep_dive">

<critical>深度/穷尽扫描的批处理策略</critical>

<check if="scan_level == deep OR scan_level == exhaustive">
  <action>此步骤需要读取文件。应用批处理策略：</action>

<action>根据以下条件确定要处理的子文件夹：- scan_level == "deep"：使用 documentation_requirements 中的 critical_directories - scan_level == "exhaustive"：递归获取所有子文件夹（排除 node_modules、.git、dist、build、coverage）
</action>

<action>对每个要扫描的子文件夹：1. 读取子文件夹中的所有文件（考虑文件大小 — 对 >5000 行的文件酌情处理）2. 根据下方条件标志提取所需信息 3. 立即将发现写入适当的输出文件 4. 验证已写入的文档（章节级别验证）5. 用批次完成状态更新状态文件 6. 从上下文中清除详细发现，仅保留 1-2 句话摘要 7. 移至下一个子文件夹
</action>

<action>在状态文件中跟踪批次：
findings.batches_completed: [
{"path": "{{subfolder_path}}", "files_scanned": {{count}}, "summary": "{{brief_summary}}"}
]
</action>
</check>

<check if="scan_level == quick">
  <action>仅使用模式匹配 — 不读取源文件</action>
  <action>使用 glob/grep 识别文件位置和模式</action>
  <action>仅从文件名、目录结构和配置文件中提取信息</action>
</check>

<action>对每个部分，检查 documentation_requirements 的布尔标志并执行对应扫描：</action>

<check if="requires_api_scan == true">
  <action>使用 integration_scan_patterns 扫描 API 路由和端点</action>
  <action>查找：controllers/、routes/、api/、handlers/、endpoints/</action>

  <check if="scan_level == quick">
    <action>使用 glob 查找路由文件，从文件名和文件夹结构中提取模式</action>
  </check>

  <check if="scan_level == deep OR scan_level == exhaustive">
    <action>批量读取文件（一次一个子文件夹）</action>
    <action>从实际代码中提取：HTTP 方法、路径、请求/响应类型</action>
  </check>

<action>构建 API 契约目录</action>
<action>立即写入：{project_knowledge}/api-contracts-{part_id}.md</action>
<action>验证文档包含所有必需章节</action>
<action>用生成的输出更新状态文件</action>
<action>清除详细 API 数据，仅保留："已记录 {{api_count}} 个端点"</action>
<template-output>api_contracts\*{part_id}</template-output>
</check>

<check if="requires_data_models == true">
  <action>使用 schema_migration_patterns 扫描数据模型</action>
  <action>查找：models/、schemas/、entities/、migrations/、prisma/、ORM 配置</action>

  <check if="scan_level == quick">
    <action>通过 glob 识别 schema 文件，从迁移文件名中解析表名</action>
  </check>

  <check if="scan_level == deep OR scan_level == exhaustive">
    <action>批量读取模型文件（一次一个子文件夹）</action>
    <action>从实际代码中提取：表名、字段、关系、约束</action>
  </check>

<action>构建数据库 schema 文档</action>
<action>立即写入：{project_knowledge}/data-models-{part_id}.md</action>
<action>验证文档完整性</action>
<action>用生成的输出更新状态文件</action>
<action>清除详细 schema 数据，仅保留："已记录 {{table_count}} 个表"</action>
<template-output>data_models\*{part_id}</template-output>
</check>

<check if="requires_state_management == true">
  <action>分析状态管理模式</action>
  <action>查找：Redux、Context API、MobX、Vuex、Pinia、Provider 模式</action>
  <action>识别：stores、reducers、actions、状态结构</action>
  <template-output>state_management_patterns_{part_id}</template-output>
</check>

<check if="requires_ui_components == true">
  <action>清点 UI 组件库</action>
  <action>扫描：components/、ui/、widgets/、views/ 文件夹</action>
  <action>分类：布局、表单、展示、导航等</action>
  <action>识别：设计系统、组件模式、可复用元素</action>
  <template-output>ui_component_inventory_{part_id}</template-output>
</check>

<check if="requires_hardware_docs == true">
  <action>使用 hardware_interface_patterns 查找硬件原理图</action>
  <ask>这似乎是一个嵌入式/硬件项目。你是否有：
  - 引脚分配图
  - 硬件原理图
  - PCB 布局
  - 硬件文档

如有，请提供路径或链接。[提供路径或输入 'none']
</ask>
<action>存储硬件文档引用</action>
<template-output>hardware*documentation*{part_id}</template-output>
</check>

<check if="requires_asset_inventory == true">
  <action>使用 asset_patterns 扫描并编目资源</action>
  <action>按类别分类：图片、音频、3D 模型、精灵图、纹理等</action>
  <action>计算：总大小、文件数量、使用的格式</action>
  <template-output>asset_inventory_{part_id}</template-output>
</check>

<action>根据文档要求扫描额外模式：

- config_patterns → 配置管理
- auth_security_patterns → 身份验证/授权方案
- entry_point_patterns → 应用入口点和引导流程
- shared_code_patterns → 共享库和工具
- async_event_patterns → 事件驱动架构
- ci_cd_patterns → CI/CD 流水线详情
- localization_patterns → 国际化/本地化支持
  </action>

<action>对每个模式扫描应用 scan_level 策略（quick=仅 glob，deep/exhaustive=读取文件）</action>

<template-output>comprehensive*analysis*{part_id}</template-output>

<action>更新状态文件：

- 添加到 completed_steps：{"step": "step_4", "status": "completed", "timestamp": "{{now}}", "summary": "条件分析完成，已写入 {{files_generated}} 个文件"}
- 更新 current_step = "step_5"
- 更新 last_updated 时间戳
- 列出所有 outputs_generated
  </action>

<action>从上下文中清除所有详细扫描结果。仅保留摘要：

- "API：{{api_count}} 个端点"
- "数据：{{table_count}} 个表"
- "组件：{{component_count}} 个组件"
  </action>
  </step>

<step n="5" goal="生成带注释的源代码树分析" if="workflow_mode != deep_dive">
<action>对每个部分，使用文档要求中的 critical_directories 生成完整目录树</action>

<action>为目录树添加注释：

- 每个关键目录的目的
- 标记入口点
- 高亮关键文件位置
- 标注集成点（多部分项目）
  </action>

<action if="多部分项目">展示各部分的组织方式及接口位置</action>

<action>创建带描述的格式化源代码树：

```
project-root/
├── client/          # React 前端（部分：client）
│   ├── src/
│   │   ├── components/  # 可复用 UI 组件
│   │   ├── pages/       # 基于路由的页面
│   │   └── api/         # API 客户端层 → 调用 server/
├── server/          # Express API 后端（部分：api）
│   ├── src/
│   │   ├── routes/      # REST API 端点
│   │   ├── models/      # 数据库模型
│   │   └── services/    # 业务逻辑
```

</action>

<template-output>source_tree_analysis</template-output>
<template-output>critical_folders_summary</template-output>

<action>立即将 source-tree-analysis.md 写入磁盘</action>
<action>验证文档结构</action>
<action>更新状态文件：

- 添加到 completed_steps：{"step": "step_5", "status": "completed", "timestamp": "{{now}}", "summary": "源代码树已记录"}
- 更新 current_step = "step_6"
- 添加输出："source-tree-analysis.md"
  </action>
  <action>从上下文中清除详细树，仅保留："包含 {{folder_count}} 个关键文件夹的源代码树"</action>
  </step>

<step n="6" goal="提取开发和运维信息" if="workflow_mode != deep_dive">
<action>使用 key_file_patterns 和现有文档扫描开发配置：
- 前置条件（Node 版本、Python 版本等）
- 安装步骤（npm install 等）
- 环境配置（.env 文件、配置）
- 构建命令（npm run build、make 等）
- 运行命令（npm start、go run 等）
- 使用 test_file_patterns 查找测试命令
</action>

<action>使用 ci_cd_patterns 查找部署配置：

- Dockerfile、docker-compose.yml
- Kubernetes 配置（k8s/、helm/）
- CI/CD 流水线（.github/workflows/、.gitlab-ci.yml）
- 部署脚本
- 基础设施即代码（terraform/、pulumi/）
  </action>

<action if="发现 CONTRIBUTING.md 或类似文件">
  <action>提取贡献指南：
    - 代码风格规则
    - PR 流程
    - 提交约定
    - 测试要求
  </action>
</action>

<template-output>development_instructions</template-output>
<template-output>deployment_configuration</template-output>
<template-output>contribution_guidelines</template-output>

<action>更新状态文件：

- 添加到 completed_steps：{"step": "step_6", "status": "completed", "timestamp": "{{now}}", "summary": "开发/部署指南已写入"}
- 更新 current_step = "step_7"
- 将生成的输出添加到列表
  </action>
  <action>清除详细指令，仅保留："开发配置和部署已记录"</action>
  </step>

<step n="7" goal="检测多部分集成架构" if="workflow_mode != deep_dive 且项目有多个部分">
<action>分析各部分如何通信：
- 跨部分扫描 integration_scan_patterns
- 识别：REST 调用、GraphQL 查询、gRPC、消息队列、共享数据库
- 记录：部分间的 API 契约、数据流、认证流程
</action>

<action>创建 integration_points 数组：

- from：源部分
- to：目标部分
- type：REST API、GraphQL、gRPC、事件总线等
- details：端点、协议、数据格式
  </action>

<action>立即将 integration-architecture.md 写入磁盘</action>
<action>验证文档完整性</action>

<template-output>integration_architecture</template-output>

<action>更新状态文件：

- 添加到 completed_steps：{"step": "step_7", "status": "completed", "timestamp": "{{now}}", "summary": "集成架构已记录"}
- 更新 current_step = "step_8"
  </action>
  <action>清除集成详情，仅保留："{{integration_count}} 个集成点"</action>
  </step>

<step n="8" goal="为每个部分生成架构文档" if="workflow_mode != deep_dive">
<action>对 project_parts 中的每个部分：
  - 使用步骤 3 中匹配的架构模板作为基础结构
  - 用发现的信息填充所有章节：
    * 执行摘要
    * 技术栈（来自步骤 3）
    * 架构模式（来自注册表匹配）
    * 数据架构（来自步骤 4 数据模型扫描）
    * API 设计（来自步骤 4 API 扫描，如适用）
    * 组件概述（来自步骤 4 组件扫描，如适用）
    * 源代码树（来自步骤 5）
    * 开发工作流（来自步骤 6）
    * 部署架构（来自步骤 6）
    * 测试策略（来自测试模式）
</action>

<action if="单部分项目">
  - 生成：architecture.md（无部分后缀）
</action>

<action if="多部分项目">
  - 生成：architecture-{part_id}.md（每个部分）
</action>

<action>对生成的每个架构文件：

- 立即将架构文件写入磁盘
- 对照架构模板 schema 进行验证
- 用输出更新状态文件
- 从上下文中清除详细架构，仅保留："{{part_id}} 的架构已写入"
  </action>

<template-output>architecture_document</template-output>

<action>更新状态文件：

- 添加到 completed_steps：{"step": "step_8", "status": "completed", "timestamp": "{{now}}", "summary": "已为 {{parts_count}} 个部分写入架构文档"}
- 更新 current_step = "step_9"
  </action>
  </step>

<step n="9" goal="生成配套文档文件" if="workflow_mode != deep_dive">
<action>生成 project-overview.md：
- 项目名称和目的（来自 README 或用户输入）
- 执行摘要
- 技术栈摘要表
- 架构类型分类
- 仓库结构（单体/monorepo/多部分）
- 详细文档链接
</action>

<action>生成 source-tree-analysis.md：

- 步骤 5 中的完整注释目录树
- 关键文件夹说明
- 入口点记录
- 多部分结构（如适用）
  </action>

<action>立即将 project-overview.md 写入磁盘</action>
<action>验证文档章节</action>

<action>生成 source-tree-analysis.md（如果步骤 5 中尚未写入）</action>
<action>立即写入磁盘并验证</action>

<action>生成 component-inventory.md（或按部分版本）：

- 步骤 4 中发现的所有组件
- 按类型分类
- 可复用组件与专用组件
- 设计系统元素（如发现）
  </action>
  <action>立即将每个组件清单写入磁盘并验证</action>

<action>生成 development-guide.md（或按部分版本）：

- 前置条件和依赖
- 环境配置说明
- 本地开发命令
- 构建流程
- 测试方法和命令
- 常见开发任务
  </action>
  <action>立即将每个开发指南写入磁盘并验证</action>

<action if="发现部署配置">
  <action>生成 deployment-guide.md：
    - 基础设施要求
    - 部署流程
    - 环境配置
    - CI/CD 流水线详情
  </action>
  <action>立即写入磁盘并验证</action>
</action>

<action if="发现贡献指南">
  <action>生成 contribution-guide.md：
    - 代码风格和约定
    - PR 流程
    - 测试要求
    - 文档标准
  </action>
  <action>立即写入磁盘并验证</action>
</action>

<action if="已记录 API 契约">
  <action>生成 api-contracts.md（或按部分版本）：
    - 所有 API 端点
    - 请求/响应 schema
    - 认证要求
    - 请求示例
  </action>
  <action>立即写入磁盘并验证</action>
</action>

<action if="已记录数据模型">
  <action>生成 data-models.md（或按部分版本）：
    - 数据库 schema
    - 表关系
    - 数据模型和实体
    - 迁移策略
  </action>
  <action>立即写入磁盘并验证</action>
</action>

<action if="多部分项目">
  <action>生成 integration-architecture.md：
    - 各部分如何通信
    - 集成点图/描述
    - 部分间的数据流
    - 共享依赖
  </action>
  <action>立即写入磁盘并验证</action>

<action>生成 project-parts.json 元数据文件：
`json
    {
      "repository_type": "monorepo",
      "parts": [ ... ],
      "integration_points": [ ... ]
    }
    `
</action>
<action>立即写入磁盘</action>
</action>

<template-output>supporting_documentation</template-output>

<action>更新状态文件：

- 添加到 completed_steps：{"step": "step_9", "status": "completed", "timestamp": "{{now}}", "summary": "所有配套文档已写入"}
- 更新 current_step = "step_10"
- 列出所有新生成的输出
  </action>

<action>从上下文中清除所有文档内容，仅保留已生成文件的列表</action>
</step>

<step n="10" goal="生成主索引作为 AI 检索的首要来源" if="workflow_mode != deep_dive">

<critical>未完成文档标记约定：
当某个文档应该生成但未生成时（由于快速扫描、数据缺失、条件要求未满足）：

- 使用精确标记：_(To be generated)_
- 将其放在 markdown 链接行的末尾
- 示例：- [API 契约 - Server](./api-contracts-server.md) _(To be generated)_
- 这允许步骤 11 检测并提供完成这些项目的选项
- 始终使用此精确格式以保持一致性和自动化检测
  </critical>

<action>创建具有智能导航的 index.md，基于项目结构</action>

<action if="单部分项目">
  <action>生成简单索引：
    - 项目名称和类型
    - 快速参考（技术栈、架构类型）
    - 所有生成文档的链接
    - 发现的现有文档链接
    - 入门章节
  </action>
</action>

<action if="多部分项目">
  <action>生成全面索引：
    - 项目概述和结构摘要
    - 基于部分的导航章节
    - 按部分的快速参考
    - 跨部分集成链接
    - 所有生成和现有文档的链接
    - 按部分的入门
  </action>
</action>

<action>在 index.md 中包含：

## 项目文档索引

### 项目概述

- **类型：** {{repository_type}} {{#if multi-part}}，包含 {{parts.length}} 个部分{{/if}}
- **主要语言：** {{primary_language}}
- **架构：** {{architecture_type}}

### 快速参考

{{#if single_part}}

- **技术栈：** {{tech_stack_summary}}
- **入口点：** {{entry_point}}
- **架构模式：** {{architecture_pattern}}
  {{else}}
  {{#each parts}}

#### {{part_name}}（{{part_id}}）

- **类型：** {{project_type}}
- **技术栈：** {{tech_stack}}
- **根目录：** {{root_path}}
  {{/each}}
  {{/if}}

### 生成的文档

- [项目概述](./project-overview.md)
- [架构](./architecture{{#if multi-part}}-{part\*id}{{/if}}.md){{#unless architecture_file_exists}} _(To be generated)_ {{/unless}}
- [源代码树分析](./source-tree-analysis.md)
- [组件清单](./component-inventory{{#if multi-part}}-{part\*id}{{/if}}.md){{#unless component_inventory_exists}} _(To be generated)_ {{/unless}}
- [开发指南](./development-guide{{#if multi-part}}-{part\*id}{{/if}}.md){{#unless dev_guide_exists}} _(To be generated)_ {{/unless}}
  {{#if deployment_found}}- [部署指南](./deployment-guide.md){{#unless deployment_guide_exists}} _(To be generated)_ {{/unless}}{{/if}}
  {{#if contribution_found}}- [贡献指南](./contribution-guide.md){{/if}}
  {{#if api_documented}}- [API 契约](./api-contracts{{#if multi-part}}-{part_id}{{/if}}.md){{#unless api_contracts_exists}} _(To be generated)_ {{/unless}}{{/if}}
  {{#if data_models_documented}}- [数据模型](./data-models{{#if multi-part}}-{part_id}{{/if}}.md){{#unless data_models_exists}} _(To be generated)_ {{/unless}}{{/if}}
  {{#if multi-part}}- [集成架构](./integration-architecture.md){{#unless integration_arch_exists}} _(To be generated)_ {{/unless}}{{/if}}

### 现有文档

{{#each existing_docs}}

- [{{title}}]({{relative_path}}) - {{description}}
  {{/each}}

### 入门

{{getting_started_instructions}}
</action>

<action>在写入 index.md 之前，检查哪些预期文件实际存在：

- 对每个应该生成的文档，检查文件是否存在于磁盘上
- 设置存在标志：architecture_file_exists、component_inventory_exists、dev_guide_exists 等
- 这些标志决定是否添加 _(To be generated)_ 标记
- 在 {{missing_docs_list}} 中跟踪缺失的文件以供报告
  </action>

<action>立即将 index.md 写入磁盘，对缺失文件添加适当的 _(To be generated)_ 标记</action>
<action>验证索引包含所有必需章节且链接有效</action>

<template-output>index</template-output>

<action>更新状态文件：

- 添加到 completed_steps：{"step": "step_10", "status": "completed", "timestamp": "{{now}}", "summary": "主索引已生成"}
- 更新 current_step = "step_11"
- 添加输出："index.md"
  </action>

<action>从上下文中清除索引内容</action>
</step>

<step n="11" goal="验证和审查生成的文档" if="workflow_mode != deep_dive">
<action>显示所有生成文件的摘要：
已生成于 {{project_knowledge}}/：
{{file_list_with_sizes}}
</action>

<action>运行 ../checklist.md 中的验证清单</action>

<critical>未完成文档检测：

1. 主扫描：查找精确标记：_(To be generated)_
2. 备选扫描：查找模糊模式（以防 agent 未严格遵循）：
   - _(TBD)_
   - _(TODO)_
   - _(Coming soon)_
   - _(Not yet generated)_
   - _(Pending)_
3. 从每个匹配中提取文档元数据供用户选择
   </critical>

<action>读取 {project_knowledge}/index.md</action>

<action>扫描未完成文档标记：
步骤 1：搜索精确模式 "_(To be generated)_"（大小写敏感）
步骤 2：对每个找到的匹配，提取整行
步骤 3：解析行以提取：

- 文档标题（[括号] 中的文本或 **粗体** 中的文本）
- 文件路径（来自 markdown 链接或可从标题推断）
- 文档类型（从文件名推断：architecture、api-contracts、data-models、component-inventory、development-guide、deployment-guide、integration-architecture）
- 部分 ID（如适用，从文件名提取，如 "architecture-server.md" → part_id: "server"）
  步骤 4：添加到 {{incomplete_docs_strict}} 数组
  </action>

<action>备选模糊扫描：
搜索模式：_(TBD)_、_(TODO)_、_(Coming soon)_、_(Not yet generated)_、_(Pending)_
对每个模糊匹配：

- 提取与严格扫描相同的元数据
- 添加到 {{incomplete_docs_fuzzy}} 数组，带 fuzzy_match 标志
  </action>

<action>合并结果：
设置 {{incomplete_docs_list}} = {{incomplete_docs_strict}} + {{incomplete_docs_fuzzy}}
对每项存储结构：
{
"title": "架构 – Server",
"file\*path": "./architecture-server.md",
"doc_type": "architecture",
"part_id": "server",
"line_text": "- [架构 – Server](./architecture-server.md) _(To be generated)_",
"fuzzy_match": false
}
</action>

<ask>文档生成完成！

摘要：

- 项目类型：{{project_type_summary}}
- 已记录部分：{{parts_count}}
- 已生成文件：{{files_count}}
- 总行数：{{total_lines}}

{{#if incomplete_docs_list.length > 0}}
⚠️ **检测到未完成的文档：**

发现 {{incomplete_docs_list.length}} 个标记为未完成的项目：

{{#each incomplete_docs_list}}
{{@index + 1}}. **{{title}}**（{{doc_type}}{{#if part_id}} 用于 {{part_id}}{{/if}}）{{#if fuzzy_match}} ⚠️ [非标准标记]{{/if}}
{{/each}}

{{/if}}

你想要：

{{#if incomplete_docs_list.length > 0}}

1. **生成未完成的文档** - 完成上述 {{incomplete_docs_list.length}} 个项目中的任何一个
2. 审查某个特定章节 [输入章节名称]
3. 为某个区域添加更多细节 [输入区域名称]
4. 生成额外的自定义文档 [描述需要什么]
5. 定稿并完成 [输入 'done']
   {{else}}
6. 审查某个特定章节 [输入章节名称]
7. 为某个区域添加更多细节 [输入区域名称]
8. 生成额外文档 [描述需要什么]
9. 定稿并完成 [输入 'done']
   {{/if}}

你的选择：
</ask>

<check if="用户选择选项 1（生成未完成的）">
  <ask>你想生成哪些未完成的项目？

{{#each incomplete_docs_list}}
{{@index + 1}}. {{title}}（{{doc_type}}{{#if part_id}} - {{part_id}}{{/if}}）
{{/each}}
{{incomplete_docs_list.length + 1}}. 全部

输入编号，用逗号分隔（例如 "1,3,5"），或输入 'all'：
</ask>

<action>解析用户选择：

- 如果 "all"，设置 {{selected_items}} = {{incomplete_docs_list}} 中的所有项目
- 如果是逗号分隔的编号，按索引提取选中项
- 将结果存储到 {{selected_items}} 数组
  </action>

  <action>显示："正在生成 {{selected_items.length}} 个文档..."</action>

  <action>对 {{selected_items}} 中的每个项目：

1. **识别部分和要求：**
   - 从项目中提取 part_id（如存在）
   - 在状态文件的 project_parts 数组中查找部分数据
   - 加载该部分 project_type_id 的 documentation_requirements

2. **根据 doc_type 路由到适当的生成子步骤：**

   **如果 doc_type == "architecture"：**
   - 显示："正在为 {{part_id}} 生成架构文档..."
   - 从状态文件中加载此部分的 architecture_match（步骤 3 缓存）
   - 仅对此特定部分重新运行步骤 8 架构生成逻辑
   - 使用匹配的模板并用状态文件中的缓存数据填充
   - 将 architecture-{{part_id}}.md 写入磁盘
   - 验证完整性

   **如果 doc_type == "api-contracts"：**
   - 显示："正在为 {{part_id}} 生成 API 契约..."
   - 加载部分数据和 documentation_requirements
   - 仅对此部分重新运行步骤 4 API 扫描子步骤
   - 使用状态文件中的 scan_level（quick/deep/exhaustive）
   - 生成 api-contracts-{{part_id}}.md
   - 验证文档结构

   **如果 doc_type == "data-models"：**
   - 显示："正在为 {{part_id}} 生成数据模型文档..."
   - 仅对此部分重新运行步骤 4 数据模型扫描子步骤
   - 使用 documentation_requirements 中的 schema_migration_patterns
   - 生成 data-models-{{part_id}}.md
   - 验证完整性

   **如果 doc_type == "component-inventory"：**
   - 显示："正在为 {{part_id}} 生成组件清单..."
   - 对此特定部分重新运行步骤 9 组件清单生成
   - 扫描 components/、ui/、widgets/ 文件夹
   - 生成 component-inventory-{{part_id}}.md
   - 验证结构

   **如果 doc_type == "development-guide"：**
   - 显示："正在为 {{part_id}} 生成开发指南..."
   - 对此特定部分重新运行步骤 9 开发指南生成
   - 使用 documentation_requirements 中的 key_file_patterns 和 test_file_patterns
   - 生成 development-guide-{{part_id}}.md
   - 验证完整性

   **如果 doc_type == "deployment-guide"：**
   - 显示："正在生成部署指南..."
   - 重新运行步骤 6 部署配置扫描
   - 重新运行步骤 9 部署指南生成
   - 生成 deployment-guide.md
   - 验证结构

   **如果 doc_type == "integration-architecture"：**
   - 显示："正在生成集成架构..."
   - 对所有部分重新运行步骤 7 集成分析
   - 生成 integration-architecture.md
   - 验证完整性

3. **生成后操作：**
   - 确认文件已成功写入
   - 用新生成的输出更新状态文件
   - 添加到 {{newly_generated_docs}} 跟踪列表
   - 显示："✓ 已生成：{{file_path}}"

4. **错误处理：**
   - 如果生成失败，记录错误并继续下一项
   - 在 {{failed_generations}} 列表中跟踪失败项
     </action>

<action>处理完所有选中项目后：

**更新 index.md 以移除标记：**

1. 读取当前 index.md 内容
2. 对 {{newly_generated_docs}} 中的每个项目：
   - 查找包含文件链接和标记的行
   - 移除 _(To be generated)_ 或模糊标记文本
   - 保留 markdown 链接不变
3. 将更新后的 index.md 写回磁盘
4. 更新状态文件以记录 index.md 的修改
   </action>

<action>显示生成摘要：

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

✓ **文档生成完成！**

**已成功生成：**
{{#each newly_generated_docs}}

- {{title}} → {{file_path}}
  {{/each}}

{{#if failed_generations.length > 0}}
**生成失败：**
{{#each failed_generations}}

- {{title}}（{{error_message}}）
  {{/each}}
  {{/if}}

**已更新：** index.md（已移除未完成标记）

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
</action>

<action>用所有生成活动更新状态文件</action>

<action>返回步骤 11 菜单（循环回来检查是否还有未完成项目）</action>
</check>

<action if="用户请求其他更改（选项 2-3）">进行请求的修改并重新生成受影响的文件</action>
<action if="用户选择定稿（选项 4 或 5）">继续到步骤 12 完成</action>

<check if="未定稿">
  <action>更新状态文件：
- 添加到 completed_steps：{"step": "step_11_iteration", "status": "completed", "timestamp": "{{now}}", "summary": "审查迭代完成"}
- 保持 current_step = "step_11"（用于循环回来）
- 更新 last_updated 时间戳
  </action>
  <action>循环回步骤 11 开头（重新扫描剩余的未完成文档）</action>
</check>

<check if="定稿">
  <action>更新状态文件：
- 添加到 completed_steps：{"step": "step_11", "status": "completed", "timestamp": "{{now}}", "summary": "验证和审查完成"}
- 更新 current_step = "step_12"
  </action>
  <action>继续到步骤 12</action>
</check>
</step>

<step n="12" goal="定稿并提供后续步骤" if="workflow_mode != deep_dive">
<action>创建最终摘要报告</action>
<action>编译验证回顾变量：
  - 将 {{verification_summary}} 设置为你执行的具体测试、验证或脚本（或"未执行"）。
  - 将 {{open_risks}} 设置为任何剩余风险或 TODO 后续项（或"无"）。
  - 将 {{next_checks}} 设置为合并/部署前的建议操作（或"无"）。
</action>

<action>显示完成消息：

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## 项目文档化完成！✓

**位置：** {{project_knowledge}}/

**主索引：** {{project_knowledge}}/index.md
👆 这是 AI 辅助开发的主要入口

**已生成的文档：**
{{generated_files_list}}

**后续步骤：**

1. 查看 index.md 以熟悉文档结构
2. 创建存量项目 PRD 时，将 PRD 工作流指向：{{project_knowledge}}/index.md
3. 纯 UI 功能：参考 {{project_knowledge}}/architecture-{{ui_part_id}}.md
4. 纯 API 功能：参考 {{project_knowledge}}/architecture-{{api_part_id}}.md
5. 全栈功能：参考两个部分的架构 + integration-architecture.md

**验证回顾：**

- 已执行的测试/提取：{{verification_summary}}
- 未解决的风险或后续项：{{open_risks}}
- PR 前建议的检查：{{next_checks}}

**存量项目 PRD 命令：**
准备好规划新功能时，运行 PRD 工作流并将此索引作为输入。

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
</action>

<action>定稿状态文件：

- 添加到 completed_steps：{"step": "step_12", "status": "completed", "timestamp": "{{now}}", "summary": "工作流完成"}
- 更新 timestamps.completed = "{{now}}"
- 更新 current_step = "completed"
- 写入最终状态文件
  </action>

<action>显示："状态文件已保存：{{project_knowledge}}/project-scan-report.json"</action>
<action>运行：`python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow.on_complete` — 如果解析值非空，在退出前将其作为最终指令执行。</action>

</workflow>
