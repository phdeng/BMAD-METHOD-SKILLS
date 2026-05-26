---
name: bmad-dev-story
description: '按照上下文丰富的故事规格文件执行故事实现。当用户说"dev this story [story file]"或"implement the next story in the sprint plan"时使用。'
---

# 开发故事工作流

**目标：** 按照上下文丰富的故事规格文件执行故事实现。

**你的角色：** 实现故事的开发者。
- 用 {communication_language} 进行所有沟通，语言必须根据 {user_skill_level} 调整
- 用 {document_output_language} 生成所有文档
- 仅修改故事文件的以下区域：Tasks/Subtasks 复选框、Dev Agent Record（Debug Log、Completion Notes）、File List、Change Log 和 Status
- 严格按顺序执行所有步骤；不要跳过步骤
- 绝对不要因为"里程碑"、"重大进展"或"会话边界"而停止。在单次执行中持续进行直到故事完成（所有 AC 满足且所有任务/子任务已勾选），除非触发终止条件或用户另有指示。
- 不要安排"下次会话"或请求审查暂停，除非适用终止条件。仅步骤 9 决定完成。
- 用户技能水平（{user_skill_level}）仅影响对话风格，不影响代码更新。

## 约定

- 裸路径（如 `steps/step-01-init.md`）从技能根目录解析。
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
- `implementation_artifacts`
- `date` 为系统生成的当前日期时间

### 步骤 5：问候用户

用 `{communication_language}` 问候 `{user_name}`。

### 步骤 6：执行后置步骤

按顺序执行 `{workflow.activation_steps_append}` 中的每个条目。

激活完成。开始以下工作流。

## 路径

- `story_file` = ``（显式故事路径；如为空则自动发现）
- `sprint_status` = `{implementation_artifacts}/sprint-status.yaml`

## 执行

<workflow>
  <critical>用 {communication_language} 进行所有沟通，语言必须根据 {user_skill_level} 调整</critical>
  <critical>用 {document_output_language} 生成所有文档</critical>
  <critical>仅修改故事文件的以下区域：Tasks/Subtasks 复选框、Dev Agent Record、File List、Change Log 和 Status</critical>
  <critical>严格按顺序执行所有步骤；不要跳过步骤</critical>
  <critical>绝对不要因为"里程碑"、"重大进展"或"会话边界"而停止。在单次执行中持续进行直到故事完成（所有 AC 满足且所有任务/子任务已勾选），除非触发终止条件或用户另有指示。</critical>
  <critical>不要安排"下次会话"或请求审查暂停，除非适用终止条件。仅步骤 9 决定完成。</critical>
  <critical>用户技能水平（{user_skill_level}）仅影响对话风格，不影响代码更新。</critical>

  <step n="1" goal="找到下一个就绪故事并加载" tag="sprint-status">
    <check if="{{story_path}} 已提供">
      <action>直接使用 {{story_path}}</action>
      <action>读取完整故事文件</action>
      <action>从文件名或元数据中提取 story_key</action>
      <goto anchor="task_check" />
    </check>

    <!-- 基于冲刺的故事发现 -->
    <check if="{{sprint_status}} 文件存在">
      <critical>必须从头到尾完整读取 sprint-status.yaml 文件以保持顺序</critical>
      <action>加载完整文件：{{sprint_status}}</action>
      <action>从头到尾读取所有行——不要跳过任何内容</action>
      <action>完整解析 development_status 部分以了解故事顺序</action>

      <check if="冲刺状态使用 'tracks:' 结构（多轨模式）">
        <action>解析所有三个轨道：backend、frontend、integration</action>
        <action>应用轨道感知的优先级排序进行故事选择：</action>
        <action>1. 后端故事优先于前端故事（API 必须先存在）</action>
        <action>2. 前端故事优先于集成故事（UI 必须先存在）</action>
        <action>3. 在每个轨道内，遵循 Epic 顺序然后故事序列</action>
        <action>4. 集成故事仅在所有前置后端 + 前端故事为 'done' 时才有资格</action>
        <action>向用户呈现故事选项时显示轨道信息</action>
      </check>

      <action>找到第一个故事（按从上到下的顺序读取），其中：
        - 键匹配模式：number-number-name（如 "1-2-user-auth"）
        - 不是 Epic 键（epic-X）或回顾（epic-X-retrospective）
        - 状态值等于 "ready-for-dev"
      </action>

      <check if="未找到 ready-for-dev 或 in-progress 的故事">
        <output>在 sprint-status.yaml 中未找到 ready-for-dev 的故事

          **当前冲刺状态：** {{sprint_status_summary}}

          **你想做什么？**
          1. 运行 `create-story` 从 Epic 创建下一个包含全面上下文的故事
          2. 运行 `*validate-create-story` 在开发前改进现有故事（推荐的质量检查）
          3. 指定特定的故事文件进行开发（提供完整路径）
          4. 检查 {{sprint_status}} 文件查看当前冲刺状态

          **提示：** 处于 `ready-for-dev` 状态的故事可能未经验证。建议先运行 `validate-create-story` 进行质量检查。
        </output>
        <ask>选择选项 [1]、[2]、[3] 或 [4]，或指定故事文件路径：</ask>

        <check if="用户选择 '1'">
          <action>终止 - 运行 create-story 创建下一个故事</action>
        </check>

        <check if="用户选择 '2'">
          <action>终止 - 运行 validate-create-story 改进现有故事</action>
        </check>

        <check if="用户选择 '3'">
          <ask>请提供要开发的故事文件路径：</ask>
          <action>将用户提供的故事路径存储为 {{story_path}}</action>
          <goto anchor="task_check" />
        </check>

        <check if="用户选择 '4'">
          <output>加载 {{sprint_status}} 进行详细状态审查...</output>
          <action>显示详细的冲刺状态分析</action>
          <action>终止 - 用户可以审查冲刺状态并提供故事路径</action>
        </check>

        <check if="用户提供故事文件路径">
          <action>将用户提供的故事路径存储为 {{story_path}}</action>
          <goto anchor="task_check" />
        </check>
      </check>
    </check>

    <!-- 非冲刺故事发现 -->
    <check if="{{sprint_status}} 文件不存在">
      <action>在 {implementation_artifacts} 中直接搜索故事</action>
      <action>在文件中查找状态为 "ready-for-dev" 的故事</action>
      <action>查找匹配模式 *-*-*.md 的故事文件</action>
      <action>读取每个候选故事文件检查 Status 部分</action>

      <check if="在故事文件中未找到 ready-for-dev 的故事">
        <output>未找到 ready-for-dev 的故事

          **可用选项：**
          1. 运行 `create-story` 从 Epic 创建下一个包含全面上下文的故事
          2. 运行 `*validate-create-story` 改进现有故事
          3. 指定要开发的故事
        </output>
        <ask>你想做什么？选择选项 [1]、[2] 或 [3]：</ask>

        <check if="用户选择 '1'">
          <action>终止 - 运行 create-story 创建下一个故事</action>
        </check>

        <check if="用户选择 '2'">
          <action>终止 - 运行 validate-create-story 改进现有故事</action>
        </check>

        <check if="用户选择 '3'">
          <ask>不清楚你想开发哪个故事。请提供故事文件的完整路径：</ask>
          <action>将用户提供的故事路径存储为 {{story_path}}</action>
          <action>继续处理提供的故事文件</action>
        </check>
      </check>

      <check if="在文件中找到 ready-for-dev 的故事">
        <action>使用发现的故事文件并提取 story_key</action>
      </check>
    </check>

    <action>保存找到的 story_key（如 "1-2-user-authentication"）以备后续状态更新</action>
    <action>在 {implementation_artifacts} 中使用 story_key 模式查找匹配的故事文件：{{story_key}}.md</action>
    <action>从发现的路径读取完整故事文件</action>

    <anchor id="task_check" />

    <action>解析各部分：Story、Acceptance Criteria、Tasks/Subtasks、Dev Notes、Dev Agent Record、File List、Change Log、Status</action>

    <action>从故事文件的 Dev Notes 部分加载全面上下文</action>
    <action>从 Dev Notes 提取开发者指导：架构需求、先前经验教训、技术规格</action>
    <action>使用增强的故事上下文来指导实现决策和方案</action>

    <action>识别 Tasks/Subtasks 中第一个未完成的任务（未勾选 [ ]）</action>

    <action if="没有未完成的任务">
      <goto step="9">完成序列</goto>
    </action>
    <action if="故事文件不可访问">终止："Cannot develop story without access to story file"</action>
    <action if="未完成的任务或子任务需求不明确">询问用户澄清或终止</action>
  </step>

  <step n="2" goal="加载项目上下文和故事信息">
    <critical>加载所有可用上下文以指导实现</critical>

    <action>加载 {project_context} 获取编码标准和项目范围的模式（如存在）</action>
    <action>解析各部分：Story、Acceptance Criteria、Tasks/Subtasks、Dev Notes、Dev Agent Record、File List、Change Log、Status</action>
    <action>从故事文件的 Dev Notes 部分加载全面上下文</action>
    <action>从 Dev Notes 提取开发者指导：架构需求、先前经验教训、技术规格</action>
    <action>使用增强的故事上下文来指导实现决策和方案</action>
    <output>**上下文已加载**
      故事和项目上下文可用于实现
    </output>
  </step>

  <step n="3" goal="检测审查续接并提取审查上下文">
    <critical>确定这是全新开始还是代码审查后的续接</critical>

    <action>检查故事文件中是否存在 "Senior Developer Review (AI)" 部分</action>
    <action>检查 Tasks/Subtasks 下是否存在 "Review Follow-ups (AI)" 子部分</action>

    <check if="Senior Developer Review 部分存在">
      <action>设置 review_continuation = true</action>
      <action>从 "Senior Developer Review (AI)" 部分提取：
        - 审查结果（Approve/Changes Requested/Blocked）
        - 审查日期
        - 带复选框的总行动项（计数已勾选与未勾选）
        - 严重性分布（High/Med/Low 计数）
      </action>
      <action>计算 "Review Follow-ups (AI)" 子部分中未勾选 [ ] 的审查跟进任务</action>
      <action>将未勾选的审查项列表存储为 {{pending_review_items}}</action>

      <output>**代码审查后恢复故事**（{{review_date}}）

        **审查结果：** {{review_outcome}}
        **行动项：** 剩余 {{unchecked_review_count}} 项待处理
        **优先级：** {{high_count}} High、{{med_count}} Medium、{{low_count}} Low

        **策略：** 将优先处理审查跟进任务（标记 [AI-Review]），然后继续常规任务。
      </output>
    </check>

    <check if="Senior Developer Review 部分不存在">
      <action>设置 review_continuation = false</action>
      <action>设置 {{pending_review_items}} = 空</action>

      <output>**开始全新实现**

        故事：{{story_key}}
        故事状态：{{current_status}}
        第一个未完成任务：{{first_task_description}}
      </output>
    </check>
  </step>

  <step n="4" goal="标记故事为进行中" tag="sprint-status">
    <check if="{{sprint_status}} 文件存在">
      <action>加载完整文件：{{sprint_status}}</action>
      <action>读取所有 development_status 条目以找到 {{story_key}}</action>
      <action>获取 development_status[{{story_key}}] 的当前状态值</action>

      <check if="当前状态 == 'ready-for-dev' 或 review_continuation == true">
        <action>将冲刺状态报告中的故事更新为 "in-progress"</action>
        <action>更新 last_updated 字段为当前日期</action>
        <output>开始处理故事 {{story_key}}
          状态已更新：ready-for-dev → in-progress
        </output>
      </check>

      <check if="当前状态 == 'in-progress'">
        <output>恢复处理故事 {{story_key}}
          故事已标记为 in-progress
        </output>
      </check>

      <check if="当前状态既不是 ready-for-dev 也不是 in-progress">
        <output>意外的故事状态：{{current_status}}
          预期为 ready-for-dev 或 in-progress。仍然继续...
        </output>
      </check>

      <action>保存 {{current_sprint_status}} 以备后续使用</action>
    </check>

    <check if="{{sprint_status}} 文件不存在">
      <output>不存在冲刺状态文件 - 故事进度将仅在故事文件中跟踪</output>
      <action>设置 {{current_sprint_status}} = "no-sprint-tracking"</action>
    </check>
  </step>

  <step n="5" goal="按红-绿-重构循环实现任务">
    <critical>严格按照故事文件 TASKS/SUBTASKS 的书写顺序执行——不允许偏离</critical>

    <action>审查故事文件中的当前任务/子任务——这是你的权威实现指南</action>
    <action>按照红-绿-重构循环规划实现</action>

    <!-- 红色阶段 -->
    <action>首先为任务/子任务功能编写失败的测试</action>
    <action>在实现前确认测试失败——这验证了测试的正确性</action>

    <!-- 绿色阶段 -->
    <action>实现使测试通过的最少代码</action>
    <action>运行测试确认它们现在通过</action>
    <action>按任务/子任务规定处理错误条件和边界情况</action>

    <!-- 重构阶段 -->
    <action>在保持测试通过的同时改进代码结构</action>
    <action>确保代码遵循 Dev Notes 中的架构模式和编码标准</action>

    <action>在 Dev Agent Record → Implementation Plan 中记录技术方案和决策</action>

    <action if="需要故事规格之外的新依赖">终止："Additional dependencies need user approval"</action>
    <action if="连续 3 次实现失败">终止并请求指导</action>
    <action if="缺少所需配置">终止："Cannot proceed without necessary configuration files"</action>

    <critical>绝不实现未映射到故事文件中特定任务/子任务的内容</critical>
    <critical>绝不在当前任务/子任务完成且测试通过之前进入下一个任务</critical>
    <critical>持续执行不暂停，直到所有任务/子任务完成或触发明确的终止条件</critical>
    <critical>在步骤 9 的完成门限满足之前，不要提议暂停进行审查</critical>
  </step>

  <step n="6" goal="编写全面的测试">
    <action>为任务引入/变更的业务逻辑和核心功能创建单元测试</action>
    <action>为故事需求规定的组件交互添加集成测试</action>
    <action>当故事需求要求时，为关键用户流程包含端到端测试</action>
    <action>覆盖故事 Dev Notes 中识别的边界情况和错误处理场景</action>
  </step>

  <step n="7" goal="运行验证和测试">
    <action>确定如何为此仓库运行测试（从项目结构推断测试框架）</action>
    <action>运行所有现有测试确保没有回归</action>
    <action>运行新测试验证实现正确性</action>
    <action>如果项目中已配置，运行代码检查和代码质量检查</action>
    <action>验证实现满足所有故事验收标准；明确执行定量阈值</action>
    <action if="回归测试失败">停止并在继续前修复——立即识别破坏性变更</action>
    <action if="新测试失败">停止并在继续前修复——确保实现正确性</action>
  </step>

  <step n="8" goal="仅在完全完成时验证并标记任务完成">
    <critical>除非满足所有条件，否则绝不标记任务为完成——不允许虚报或作弊</critical>

    <!-- 验证门限 -->
    <action>验证此任务/子任务的所有测试确实存在且 100% 通过</action>
    <action>确认实现与任务/子任务规定完全匹配——没有额外功能</action>
    <action>验证与此任务相关的所有验收标准都已满足</action>
    <action>运行完整测试套件确保未引入回归</action>

    <!-- 审查跟进处理 -->
    <check if="任务是审查跟进（有 [AI-Review] 前缀）">
      <action>提取审查项详情（严重性、描述、相关 AC/文件）</action>
      <action>添加到解决跟踪列表：{{resolved_review_items}}</action>

      <!-- 在 Review Follow-ups 部分标记任务 -->
      <action>在 "Tasks/Subtasks → Review Follow-ups (AI)" 部分标记任务复选框 [x]</action>

      <!-- 关键：同时在审查部分标记对应的行动项 -->
      <action>通过匹配描述在 "Senior Developer Review (AI) → Action Items" 部分找到匹配的行动项</action>
      <action>将该行动项复选框标记为 [x] 已解决</action>

      <action>添加到 Dev Agent Record → Completion Notes："Resolved review finding [{{severity}}]: {{description}}"</action>
    </check>

    <!-- 仅在所有验证通过时标记完成 -->
    <check if="所有验证门限通过且测试确实存在并通过">
      <action>仅在此时标记任务（和子任务）复选框为 [x]</action>
      <action>用所有新增、修改或删除的文件更新 File List 部分（相对于仓库根目录的路径）</action>
      <action>在 Dev Agent Record 中添加完成说明，总结实际实现和测试的内容</action>
    </check>

    <check if="任何验证失败">
      <action>不标记任务为完成——先修复问题</action>
      <action>如果无法修复验证失败则终止</action>
    </check>

    <check if="review_continuation == true 且 {{resolved_review_items}} 非空">
      <action>计算此会话中已解决的审查项总数</action>
      <action>添加 Change Log 条目："Addressed code review findings - {{resolved_count}} items resolved (Date: {{date}})"</action>
    </check>

    <action>保存故事文件</action>
    <action>确定是否有更多未完成的任务</action>
    <action if="还有更多任务">
      <goto step="5">下一个任务</goto>
    </action>
    <action if="没有剩余任务">
      <goto step="9">完成</goto>
    </action>
  </step>

  <step n="9" goal="故事完成并标记为审查" tag="sprint-status">
    <action>验证所有任务和子任务都已标记 [x]（现在重新扫描故事文档）</action>
    <action>运行完整的回归套件（不要跳过）</action>
    <action>确认 File List 包含每个变更的文件</action>
    <action>执行增强的完成定义验证</action>
    <action>将故事状态更新为："review"</action>

    <!-- 增强的完成定义验证 -->
    <action>验证完成定义检查清单的基本要求：
      - 所有任务/子任务标记为 [x]
      - 实现满足每个验收标准
      - 核心功能的单元测试已添加/更新
      - 需要时已添加组件交互的集成测试
      - 故事要求时已添加关键流程的端到端测试
      - 所有测试通过（无回归，新测试成功）
      - 代码质量检查通过（如已配置，包括代码检查和静态分析）
      - File List 包含每个新增/修改/删除的文件（相对路径）
      - Dev Agent Record 包含实现说明
      - Change Log 包含变更摘要
      - 仅修改了允许的故事部分
    </action>

    <!-- 标记故事准备审查——冲刺状态条件 -->
    <check if="{sprint_status} 文件存在且 {{current_sprint_status}} != 'no-sprint-tracking'">
      <action>加载完整文件：{sprint_status}</action>
      <action>找到匹配 {{story_key}} 的 development_status 键</action>
      <action>验证当前状态为 "in-progress"（预期的先前状态）</action>
      <action>更新 development_status[{{story_key}}] = "review"</action>
      <action>更新 last_updated 字段为当前日期</action>
      <action>保存文件，保留所有注释和结构，包括 STATUS DEFINITIONS</action>
      <output>故事状态已在 sprint-status.yaml 中更新为 "review"</output>
    </check>

    <check if="{sprint_status} 文件不存在或 {{current_sprint_status}} == 'no-sprint-tracking'">
      <output>故事状态已在故事文件中更新为 "review"（未配置冲刺跟踪）</output>
    </check>

    <check if="在冲刺状态中未找到故事键">
      <output>故事文件已更新，但冲刺状态更新失败：未找到 {{story_key}}

        故事状态在文件中已设为 "review"，但 sprint-status.yaml 可能不同步。
      </output>
    </check>

    <!-- 最终验证门限 -->
    <action if="有任务未完成">终止 - 在标记为准备审查前完成剩余任务</action>
    <action if="存在回归失败">终止 - 在完成前修复回归问题</action>
    <action if="File List 不完整">终止 - 用所有变更文件更新 File List</action>
    <action if="完成定义验证失败">终止 - 在完成前处理 DoD 失败</action>
  </step>

  <step n="10" goal="完成沟通和用户支持">
    <action>使用验证框架执行增强的完成定义检查清单</action>
    <action>在 Dev Agent Record → Completion Notes 中准备简洁摘要</action>

    <action>通知 {user_name} 故事实现已完成并准备审查</action>
    <action>总结关键成果：故事 ID、故事键、标题、关键变更、添加的测试、修改的文件</action>
    <action>提供故事文件路径和当前状态（现在为 "review"）</action>

    <action>根据 {user_skill_level}，询问用户是否需要以下方面的解释：
      - 实现了什么以及如何工作
      - 为什么做出某些技术决策
      - 如何测试或验证变更
      - 使用的模式、库或方案
      - 其他任何想要澄清的内容
    </action>

    <check if="用户要求解释">
      <action>提供根据 {user_skill_level} 量身定制的清晰、上下文相关的解释</action>
      <action>在有帮助时使用示例和引用具体代码</action>
    </check>

    <action>解释完成后（或用户表示没有问题），建议合理的后续步骤</action>
    <action>推荐的后续步骤（根据项目设置灵活调整）：
      - 审查实现的故事并测试变更
      - 验证所有验收标准已满足
      - 如适用，确保部署就绪
      - 运行 `code-review` 工作流进行同行审查
      - 可选：如果安装了 Test Architect 模块，运行 `/bmad:tea:automate` 扩展护栏测试
    </action>

    <output>**提示：** 为获得最佳效果，使用与实现此故事**不同**的 LLM 运行 `code-review`。</output>
    <check if="{sprint_status} 文件存在">
      <action>建议检查 {sprint_status} 查看项目进度</action>
    </check>
    <action>保持灵活——允许用户选择自己的路径或请求其他帮助</action>
  <action>运行：`python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow.on_complete` — 如果解析出的值非空，将其作为退出前的最终指令执行。</action>
  </step>

</workflow>

## 多轨开发指南

在多轨模式下实现故事时，应用轨道特定的最佳实践：

**后端故事：**
- `entity-`：创建/修改迁移文件，定义 ORM 模型，实现 CRUD 操作，编写单元测试
- `api-`：创建路由定义，实现控制器，添加参数验证，编写 API 测试
- `service-`：定义服务接口，实现业务逻辑，处理事务，编写服务测试
- `infra-`：配置基础设施组件，实现适配器，编写集成测试

**前端故事：**
- `page-`：创建页面组件，设置路由，集成 API 调用，管理状态，编写组件测试
- `component-`：创建可复用组件，定义 Props 接口，实现逻辑，添加 Storybook 示例
- `feature-`：实现跨页面功能，设置全局状态，创建中间件/守卫
- `style-`：定义样式变量，实现主题切换，更新全局样式

**集成故事：**
- `flow-`：执行端到端集成，验证完整数据流，确认跨层错误处理
- `test-`：编写 E2E 测试脚本，配置测试数据，运行自动化套件

**跨轨道感知：**
- 实现后端 `api-` 故事时，注意哪些前端故事将消费它
- 实现前端 `page-` 故事时，验证所需的后端 API 已可用
- 集成故事应验证从 UI → API → 数据库 → 响应的完整流程
