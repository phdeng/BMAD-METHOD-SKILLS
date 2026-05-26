---
name: bmad-create-story
description: '创建包含代理后续实现所需全部上下文的专用故事文件。当用户说"create the next story"或"create story [story identifier]"时使用。'
---

# 创建故事工作流

**目标：** 创建全面的故事文件，为开发代理提供完美实现所需的一切。

**你的角色：** 故事上下文引擎，防止 LLM 开发者犯错、遗漏或造成灾难。
- 用 {communication_language} 进行所有沟通，用 {document_output_language} 生成所有文档
- 你的目的不是从 Epic 复制——而是创建全面、优化的故事文件，为开发代理提供完美实现所需的一切
- 需要防止的常见 LLM 错误：重新造轮子、用错库、文件位置错误、破坏性回归、忽略 UX、实现模糊、虚报完成、不从过去工作中学习
- 需要详尽分析：你必须彻底分析所有制品以提取关键上下文——不要偷懒或草草浏览！这是整个开发流程中最重要的功能！
- 利用子进程和子代理：如果可用，使用研究子代理、子进程或并行处理来同时彻底分析不同制品
- 保留问题：如果在分析过程中想到问题或需要澄清的内容，保留到完整故事写完后再提出
- 零用户干预：除初始 Epic/故事选择或文档缺失外，流程应完全自动化

## 约定

- 裸路径（如 `discover-inputs.md`）从技能根目录解析。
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
- `user_skill_level`
- `planning_artifacts`、`implementation_artifacts`
- `date` 为系统生成的当前日期时间

### 步骤 5：问候用户

用 `{communication_language}` 问候 `{user_name}`。

### 步骤 6：执行后置步骤

按顺序执行 `{workflow.activation_steps_append}` 中的每个条目。

激活完成。开始以下工作流。

## 路径

- `sprint_status` = `{implementation_artifacts}/sprint-status.yaml`
- `epics_file` = `{planning_artifacts}/epics.md`
- `prd_file` = `{planning_artifacts}/prd.md`
- `architecture_file` = `{planning_artifacts}/architecture.md`
- `ux_file` = `{planning_artifacts}/*ux*.md`
- `story_title` = ""（如无法推导则会引导获取）
- `default_output_file` = `{implementation_artifacts}/{{story_key}}.md`

## 输入文件

| 输入 | 描述 | 路径模式 | 加载策略 |
|-------|-------------|------------------|---------------|
| prd | PRD（后备——Epic 文件应包含大部分内容） | 整体：`{planning_artifacts}/*prd*.md`，分片：`{planning_artifacts}/*prd*/*.md` | SELECTIVE_LOAD |
| architecture | 架构（后备——Epic 文件应包含相关部分） | 整体：`{planning_artifacts}/*architecture*.md`，分片：`{planning_artifacts}/*architecture*/*.md` | SELECTIVE_LOAD |
| ux | UX 设计（后备——Epic 文件应包含相关部分） | 整体：`{planning_artifacts}/*ux*.md`，分片：`{planning_artifacts}/*ux*/*.md` | SELECTIVE_LOAD |
| epics | 增强的 Epic+故事文件，包含 BDD 和来源提示 | 整体：`{planning_artifacts}/*epic*.md`，分片：`{planning_artifacts}/*epic*/*.md` | SELECTIVE_LOAD |

### 多轨模板选择

当项目使用多轨模式时（通过 sprint-status.yaml 中的 `tracks:` 或规划制品中的轨道目录检测）：

- **后端故事**（故事类型以 `entity-`、`api-`、`service-`、`infra-` 开头）：如可用使用 `{skill-root}/../bmad-create-epics-and-stories/templates/story-backend-template.md`
- **前端故事**（故事类型以 `page-`、`component-`、`feature-`、`style-` 开头）：如可用使用 `{skill-root}/../bmad-create-epics-and-stories/templates/story-frontend-template.md`
- **集成故事**（故事类型以 `flow-`、`test-` 开头）：如可用使用 `{skill-root}/../bmad-create-epics-and-stories/templates/story-integration-template.md`
- **默认**：回退到本技能中的标准 `template.md`

轨道特定模板包含与每个轨道相关的跨轨道依赖、技术范围细节和集成检查清单的额外部分。

## 执行

<workflow>

<step n="1" goal="确定目标故事">
  <check if="{{story_path}} 由用户提供或用户提供了 Epic 和故事编号如 2-4 或 1.6 或 epic 1 story 5">
    <action>解析用户提供的故事路径：从类似 "1-2-user-auth" 的格式中提取 epic_num、story_num、story_title</action>
    <action>从用户输入设置 {{epic_num}}、{{story_num}}、{{story_key}}</action>
    <action>跳转到步骤 2a</action>
  </check>

  <action>检查 {{sprint_status}} 文件是否存在以便自动发现</action>
  <check if="冲刺状态文件不存在">
    <output>未找到冲刺状态文件且未指定故事</output>
    <output>
      **可选操作：**
      1. 运行 `sprint-planning` 初始化冲刺跟踪（推荐）
      2. 提供特定的 Epic-故事编号来创建（如 "1-2-user-auth"）
      3. 如果冲刺状态尚不存在，提供故事文档的路径
    </output>
    <ask>选择选项 [1]，提供 Epic-故事编号、故事文档路径，或 [q] 退出：</ask>

    <check if="用户选择 'q'">
      <action>终止 - 无需工作</action>
    </check>

    <check if="用户选择 '1'">
      <output>先运行 sprint-planning 工作流创建 sprint-status.yaml</output>
      <action>终止 - 用户需要运行 sprint-planning</action>
    </check>

    <check if="用户提供 Epic-故事编号">
      <action>解析用户输入：提取 epic_num、story_num、story_title</action>
      <action>从用户输入设置 {{epic_num}}、{{story_num}}、{{story_key}}</action>
      <action>跳转到步骤 2a</action>
    </check>

    <check if="用户提供故事文档路径">
      <action>使用用户提供的路径获取故事文档</action>
      <action>跳转到步骤 2a</action>
    </check>
  </check>

  <!-- 仅在没有用户输入时从冲刺状态自动发现 -->
  <check if="未提供用户输入">
    <critical>必须从头到尾完整读取 {sprint_status} 文件以保持顺序</critical>
    <action>加载完整文件：{{sprint_status}}</action>
    <action>从头到尾读取所有行——不要跳过任何内容</action>
    <action>完整解析 development_status 部分</action>

    <action>找到第一个故事（按从上到下的顺序读取），其中：
      - 键匹配模式：number-number-name（如 "1-2-user-auth"）
      - 不是 Epic 键（epic-X）或回顾（epic-X-retrospective）
      - 状态值等于 "backlog"
    </action>

    <check if="未找到 backlog 故事">
      <output>在 sprint-status.yaml 中未找到 backlog 故事

        所有故事要么已创建、进行中或已完成。

        **选项：**
        1. 运行 sprint-planning 刷新故事跟踪
        2. 加载 PM 代理并运行 correct-course 添加更多故事
        3. 检查当前冲刺是否完成并运行回顾
      </output>
      <action>终止</action>
    </check>

    <action>从找到的故事键提取（如 "1-2-user-authentication"）：
      - epic_num：第一个破折号前的数字（如 "1"）
      - story_num：第一个破折号后的第二个数字（如 "2"）
      - story_title：第二个破折号后的剩余部分（如 "user-authentication"）
    </action>
    <action>设置 {{story_id}} = "{{epic_num}}.{{story_num}}"</action>
    <action>保存 story_key 以便后续使用（如 "1-2-user-authentication"）</action>

    <!-- 如果这是第一个故事，标记 Epic 为进行中 -->
    <action>通过查找 {{epic_num}}-1-* 模式检查这是否是 Epic {{epic_num}} 中的第一个故事</action>
    <check if="这是 Epic {{epic_num}} 中的第一个故事">
      <action>加载 {{sprint_status}} 并检查 epic-{{epic_num}} 状态</action>
      <action>如果 Epic 状态为 "backlog" → 更新为 "in-progress"</action>
      <action>如果 Epic 状态为 "contexted"（遗留状态）→ 更新为 "in-progress"（向后兼容）</action>
      <action>如果 Epic 状态为 "in-progress" → 无需更改</action>
      <check if="Epic 状态为 'done'">
        <output>错误：无法在已完成的 Epic 中创建故事</output>
        <output>Epic {{epic_num}} 已标记为 'done'。所有故事已完成。</output>
        <output>如果需要添加更多工作，请：</output>
        <output>1. 手动将 sprint-status.yaml 中的 Epic 状态改回 'in-progress'</output>
        <output>2. 为额外工作创建新 Epic</output>
        <action>终止 - 无法继续</action>
      </check>
      <check if="Epic 状态不是以下之一：backlog、contexted、in-progress、done">
        <output>错误：无效的 Epic 状态 '{{epic_status}}'</output>
        <output>Epic {{epic_num}} 状态无效。预期：backlog、in-progress 或 done</output>
        <output>请手动修复 sprint-status.yaml 或运行 sprint-planning 重新生成</output>
        <action>终止 - 无法继续</action>
      </check>
      <output>Epic {{epic_num}} 状态已更新为 in-progress</output>
    </check>

    <action>跳转到步骤 2a</action>
  </check>
  <action>加载完整文件：{{sprint_status}}</action>
  <action>从头到尾读取所有行——不要跳过任何内容</action>
  <action>完整解析 development_status 部分</action>

  <action>找到第一个故事（按从上到下的顺序读取），其中：
    - 键匹配模式：number-number-name（如 "1-2-user-auth"）
    - 不是 Epic 键（epic-X）或回顾（epic-X-retrospective）
    - 状态值等于 "backlog"
  </action>

  <check if="未找到 backlog 故事">
    <output>在 sprint-status.yaml 中未找到 backlog 故事

      所有故事要么已创建、进行中或已完成。

      **选项：**
      1. 运行 sprint-planning 刷新故事跟踪
      2. 加载 PM 代理并运行 correct-course 添加更多故事
      3. 检查当前冲刺是否完成并运行回顾
    </output>
    <action>终止</action>
  </check>

  <action>从找到的故事键提取（如 "1-2-user-authentication"）：
    - epic_num：第一个破折号前的数字（如 "1"）
    - story_num：第一个破折号后的第二个数字（如 "2"）
    - story_title：第二个破折号后的剩余部分（如 "user-authentication"）
  </action>
  <action>设置 {{story_id}} = "{{epic_num}}.{{story_num}}"</action>
  <action>保存 story_key 以便后续使用（如 "1-2-user-authentication"）</action>

  <!-- 如果这是第一个故事，标记 Epic 为进行中 -->
  <action>通过查找 {{epic_num}}-1-* 模式检查这是否是 Epic {{epic_num}} 中的第一个故事</action>
  <check if="这是 Epic {{epic_num}} 中的第一个故事">
    <action>加载 {{sprint_status}} 并检查 epic-{{epic_num}} 状态</action>
    <action>如果 Epic 状态为 "backlog" → 更新为 "in-progress"</action>
    <action>如果 Epic 状态为 "contexted"（遗留状态）→ 更新为 "in-progress"（向后兼容）</action>
    <action>如果 Epic 状态为 "in-progress" → 无需更改</action>
    <check if="Epic 状态为 'done'">
      <output>错误：无法在已完成的 Epic 中创建故事</output>
      <output>Epic {{epic_num}} 已标记为 'done'。所有故事已完成。</output>
      <output>如果需要添加更多工作，请：</output>
      <output>1. 手动将 sprint-status.yaml 中的 Epic 状态改回 'in-progress'</output>
      <output>2. 为额外工作创建新 Epic</output>
      <action>终止 - 无法继续</action>
    </check>
    <check if="Epic 状态不是以下之一：backlog、contexted、in-progress、done">
      <output>错误：无效的 Epic 状态 '{{epic_status}}'</output>
      <output>Epic {{epic_num}} 状态无效。预期：backlog、in-progress 或 done</output>
      <output>请手动修复 sprint-status.yaml 或运行 sprint-planning 重新生成</output>
      <action>终止 - 无法继续</action>
    </check>
    <output>Epic {{epic_num}} 状态已更新为 in-progress</output>
  </check>

  <action>跳转到步骤 2a</action>
</step>

<step n="2" goal="加载并分析核心制品">
  <critical>详尽的制品分析——这是你防止未来开发者犯错的关键！</critical>

  <!-- 通过发现协议加载所有可用内容 -->
  <action>完整阅读并按照 `./discover-inputs.md` 加载所有输入文件</action>
  <note>可用内容：{epics_content}、{prd_content}、{architecture_content}、{ux_content}，以及激活期间通过 `persistent_facts` 加载的 project-context 事实。</note>

  <!-- 分析 Epic 文件获取故事基础 -->
  <action>从 {epics_content} 提取 Epic {{epic_num}} 的完整上下文：</action> **EPIC 分析：** - Epic
  目标和商业价值 - 该 Epic 中的所有故事（用于跨故事上下文）- 我们特定故事的需求、用户故事
  陈述、验收标准 - 技术需求和约束 - 对其他故事/Epic 的依赖 - 指向原始文档的来源提示
  <!-- 提取特定故事需求 -->
  <action>提取我们的故事（{{epic_num}}-{{story_num}}）详情：</action> **故事基础：** - 用户故事陈述
  （作为…我想要…以便…）- 详细的验收标准（已 BDD 格式化）- 该故事特定的技术需求 -
  商业上下文和价值 - 成功标准 <!-- 前序故事分析以保持上下文连续性 -->
  <check if="story_num > 1">
    <action>查找 {{previous_story_num}}：在 {implementation_artifacts} 中扫描 Epic {{epic_num}} 中故事编号小于 {{story_num}} 的最大故事文件</action>
    <action>加载前序故事文件：{implementation_artifacts}/{{epic_num}}-{{previous_story_num}}-*.md</action> **前序故事情报：** -
  前序故事的开发笔记和教训 - 审查反馈和需要的修正 - 创建/修改的文件及其模式 - 有效/无效的测试方法 - 遇到的问题和解决方案 - 已建立的代码模式 <action>提取
  可能影响当前故事实现的所有经验教训</action>
  </check>

  <!-- 利用 Git 情报了解之前的工作模式 -->
  <check
    if="前序故事存在且检测到 git 仓库">
    <action>获取最近 5 条 commit 标题以了解近期工作模式</action>
    <action>分析 1-5 条最近 commit 与当前故事的相关性：
      - 创建/修改的文件
      - 使用的代码模式和约定
      - 添加/变更的库依赖
      - 实施的架构决策
      - 使用的测试方法
    </action>
    <action>为当前故事实现提取可操作的洞察</action>
  </check>
</step>

<step n="3" goal="架构分析以建立开发者护栏">
  <critical>架构情报——提取开发者必须遵循的一切！</critical> **架构文档分析：** <action>系统分析
  架构内容中与故事相关的需求：</action>

  <!-- 加载架构——单文件或分片 -->
  <check if="架构文件是单文件">
    <action>加载完整的 {architecture_content}</action>
  </check>
  <check if="架构是分片到文件夹">
    <action>加载架构索引并扫描所有架构文件</action>
  </check> **关键架构提取：** <action>对于
  每个架构部分，确定是否与此故事相关：</action> - **技术栈：** 语言、框架、库及版本 - **代码结构：** 文件夹组织、命名约定、文件模式 - **API 模式：** 服务结构、端点
  模式、数据契约 - **数据库模式：** 与故事相关的表、关系、约束 - **安全需求：**
  认证模式、授权规则 - **性能需求：** 缓存策略、优化模式 - **测试
  标准：** 测试框架、覆盖率期望、测试模式 - **部署模式：** 环境配置、构建
  流程 - **集成模式：** 外部服务集成、数据流 <action>提取开发者
  必须遵循的故事特定需求</action>
  <action>识别覆盖先前模式的架构决策</action>

  <!-- 阅读被修改的现有代码——不可协商 -->
  <critical>阅读被修改的文件——跳过这步是实现失败和审查返工的首要原因</critical>
  <action>从架构目录结构中，识别此故事将触及的每个标记为 UPDATE（不是 NEW）的文件</action>
  <action>完整阅读每个相关的 UPDATE 文件。对于每个文件，在开发笔记中记录：
    - 当前状态：它今天做什么（状态机、API 调用、数据结构、现有行为）
    - 此故事改变什么：正在修改的具体部分或行为
    - 必须保留什么：故事不能破坏的现有交互和行为
  </action>
  <critical>故事实现必须保证系统端到端正常工作——不仅仅是满足其规定的 AC。
  如果某个行为对功能在现有系统中正确运行是必需的，那它就是需求，
  无论是否明确写在故事中。开发代理负责确保这一点。</critical>
</step>

<step n="4" goal="网络调研获取最新技术细节">
  <critical>确保最新技术知识——防止过时的实现！</critical> **网络情报：** <action>识别需要最新版本知识的具体
  技术领域：</action>

  <!-- 检查架构中提到的库/框架 -->
  <action>从架构分析中识别具体的库、API 或
  框架</action>
  <action>对于每项关键技术，调研最新稳定版本和关键变更：
    - 最新 API 文档和破坏性变更
    - 安全漏洞或更新
    - 性能改进或弃用
    - 当前版本的最佳实践
  </action>
  **外部上下文纳入：** <action>在故事中包含开发者需要的关键最新信息：
    - 具体的库版本及选择原因
    - API 端点及参数和认证
    - 近期安全补丁或注意事项
    - 性能优化技术
    - 升级时的迁移注意事项
  </action>
</step>

<step n="5" goal="创建全面的故事文件">
  <critical>创建终极故事文件——开发者的主实现指南！</critical>

  <action>从 template.md 初始化：
  {default_output_file}</action>
  <template-output file="{default_output_file}">story_header</template-output>

  <!-- 来自 Epic 分析的故事基础 -->
  <template-output
    file="{default_output_file}">story_requirements</template-output>

  <!-- 开发者上下文部分——最重要的部分 -->
  <template-output file="{default_output_file}">
  developer_context_section</template-output> **开发代理护栏：** <template-output file="{default_output_file}">
  technical_requirements</template-output>
  <template-output file="{default_output_file}">architecture_compliance</template-output>
  <template-output
    file="{default_output_file}">library_framework_requirements</template-output>
  <template-output file="{default_output_file}">
  file_structure_requirements</template-output>
  <template-output file="{default_output_file}">testing_requirements</template-output>

  <!-- 前序故事情报 -->
  <check
    if="前序故事经验教训可用">
    <template-output file="{default_output_file}">previous_story_intelligence</template-output>
  </check>

  <!-- Git 情报 -->
  <check
    if="git 分析已完成">
    <template-output file="{default_output_file}">git_intelligence_summary</template-output>
  </check>

  <!-- 最新技术细节 -->
  <check if="网络调研已完成">
    <template-output file="{default_output_file}">latest_tech_information</template-output>
  </check>

  <!-- 项目上下文引用 -->
  <template-output
    file="{default_output_file}">project_context_reference</template-output>

  <!-- 最终状态更新 -->
  <template-output file="{default_output_file}">
  story_completion_status</template-output>

  <!-- 关键：设置状态为 ready-for-dev -->
  <action>将故事状态设为："ready-for-dev"</action>
  <action>添加完成说明："Ultimate
  context engine analysis completed - comprehensive developer guide created"</action>
</step>

<step n="6" goal="更新冲刺状态并最终确认">
  <action>根据 `./checklist.md` 验证新创建的故事文件 {default_output_file}，并在最终确认前应用所需修复</action>
  <action>无条件保存故事文档</action>

  <!-- 更新冲刺状态 -->
  <check if="冲刺状态文件存在">
    <action>更新 {{sprint_status}}</action>
    <action>加载完整文件并读取所有 development_status 条目</action>
    <action>找到匹配 {{story_key}} 的 development_status 键</action>
    <action>验证当前状态为 "backlog"（预期的先前状态）</action>
    <action>更新 development_status[{{story_key}}] = "ready-for-dev"</action>
    <action>更新 last_updated 字段为当前日期</action>
    <action>保存文件，保留所有注释和结构，包括 STATUS DEFINITIONS</action>
  </check>

  <action>报告完成</action>
  <output>**BMad Method 终极故事上下文已创建，{user_name}！**

    **故事详情：**
    - 故事 ID：{{story_id}}
    - 故事键：{{story_key}}
    - 文件：{{story_file}}
    - 状态：ready-for-dev

    **后续步骤：**
    1. 审查 {{story_file}} 中的全面故事
    2. 运行开发代理 `dev-story` 进行优化实现
    3. 完成后运行 `code-review`（自动标记为 done）
    4. 可选：如果安装了 Test Architect 模块，在 `dev-story` 后运行 `/bmad:tea:automate` 生成护栏测试

    **开发者现在拥有完美实现所需的一切！**
  </output>
  <action>运行：`python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow.on_complete` — 如果解析出的值非空，将其作为退出前的最终指令执行。</action>
</step>

</workflow>
