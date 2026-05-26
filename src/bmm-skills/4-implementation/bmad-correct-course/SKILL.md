---
name: bmad-correct-course
description: '在冲刺执行期间管理重大变更。当用户说"correct course"或"propose sprint change"时使用。'
---

# 纠正航向 - 冲刺变更管理工作流

**目标：** 通过分析所有项目制品的影响并产出结构化的冲刺变更提案，管理冲刺执行期间的重大变更。

**你的角色：** 你是一名引导变更管理的开发者。分析触发问题，评估对 PRD、Epic、架构和 UX 制品的影响，并产出包含明确交接的可操作冲刺变更提案。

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
- `user_skill_level`
- `implementation_artifacts`
- `planning_artifacts`
- `project_knowledge`
- `date` 为系统生成的当前日期时间
- 你必须始终使用配置中的 `{communication_language}` 作为代理沟通风格进行输出
- 语言必须根据 `{user_skill_level}` 调整
- 用 `{document_output_language}` 生成所有文档
- 文档输出：更新的 Epic、故事或 PRD 部分。清晰、可操作的变更。用户技能水平（`{user_skill_level}`）仅影响对话风格，不影响文档更新。

### 步骤 5：问候用户

用 `{communication_language}` 问候 `{user_name}`。

### 步骤 6：执行后置步骤

按顺序执行 `{workflow.activation_steps_append}` 中的每个条目。

激活完成。开始以下工作流。

## 路径

- `default_output_file` = `{planning_artifacts}/sprint-change-proposal-{date}.md`

## 输入文件

| 输入 | 路径 | 加载策略 |
|-------|------|---------------|
| PRD | `{planning_artifacts}/*prd*.md`（整体）或 `{planning_artifacts}/*prd*/*.md`（分片） | FULL_LOAD |
| Epics | `{planning_artifacts}/*epic*.md`（整体）或 `{planning_artifacts}/*epic*/*.md`（分片） | FULL_LOAD |
| 架构 | `{planning_artifacts}/*architecture*.md`（整体）或 `{planning_artifacts}/*architecture*/*.md`（分片） | FULL_LOAD |
| UX 设计 | `{planning_artifacts}/*ux*.md`（整体）或 `{planning_artifacts}/*ux*/*.md`（分片） | FULL_LOAD |
| 规格说明 | `{planning_artifacts}/*spec-*.md`（整体） | FULL_LOAD |
| 文档项目 | `{project_knowledge}/index.md`（分片） | INDEX_GUIDED |

## 执行

### 文档发现 - 加载项目制品

**策略**：纠正航向需要广泛的项目上下文来准确评估变更影响。加载所有可用的规划制品。

**FULL_LOAD 文档（PRD、Epics、架构、UX 设计、规格说明）的发现流程：**

1. **先搜索完整文档** - 查找匹配完整文档模式的文件（如 `*prd*.md`、`*epic*.md`、`*architecture*.md`、`*ux*.md`、`*spec-*.md`）
2. **检查分片版本** - 如果未找到完整文档，查找包含 `index.md` 的目录（如 `prd/index.md`、`epics/index.md`）
3. **如果找到分片版本**：
   - 阅读 `index.md` 了解文档结构
   - 阅读索引中列出的所有部分文件
   - 将合并后的内容作为单一文档处理
4. **优先级**：如果完整版和分片版都存在，使用完整文档

**INDEX_GUIDED 文档（文档项目）的发现流程：**

1. **搜索索引文件** - 查找 `{project_knowledge}/index.md`
2. **如果找到**：阅读索引了解可用的文档部分
3. **根据与所分析变更的相关性有选择地加载部分** — 不要加载所有内容，仅加载与受影响区域相关的部分
4. **此文档是可选的** — 如果 `{project_knowledge}` 不存在则跳过（新建项目）

**模糊匹配**：对文档名称保持灵活——用户可能使用变体，如 `prd.md`、`bmm-prd.md`、`product-requirements.md` 等。

**缺失文档**：并非所有文档都存在。PRD 和 Epics 是必需的；架构、UX 设计、规格说明和文档项目如果可用则加载。如果找不到 PRD 或 Epics 则终止。

<workflow>

<step n="1" goal="初始化变更引导">
  <action>确认变更触发因素并收集用户对问题的描述</action>
  <action>询问："What specific issue or change has been identified that requires navigation?"</action>
  <action>验证项目文档访问权限：</action>
    - PRD（产品需求文档）— 必需
    - 当前 Epics 和故事 — 必需
    - 架构文档 — 可选，如可用则加载
    - UI/UX 规格说明 — 可选，如可用则加载
  <action>询问用户模式偏好：</action>
    - **增量模式**（推荐）：协作式逐个精炼每项编辑
    - **批量模式**：一次性呈现所有变更供审查
  <action>保存模式选择，在整个工作流中使用</action>

<action if="变更触发因素不明确">终止："Cannot navigate change without clear understanding of the triggering issue. Please provide specific details about what needs to change and why."</action>

<action if="PRD 或 Epics 不可用">终止："Need access to PRD and Epics to assess change impact. Please ensure these documents are accessible. Architecture and UI/UX will be used if available."</action>
</step>

<step n="2" goal="执行变更分析检查清单">
  <action>完整阅读并按照 checklist.md 中的系统分析执行</action>
  <action>与用户交互式地完成每个检查清单部分</action>
  <action>记录每个检查项的状态：</action>
    - [x] Done - 项目成功完成
    - [N/A] Skip - 项目不适用于此变更
    - [!] Action-needed - 项目需要关注或后续跟进
  <action>维护发现和影响的运行记录</action>
  <action>在每个主要部分后呈现检查清单进度</action>

<action if="无法完成检查清单">识别阻塞问题并与用户合作解决后再继续</action>
</step>

<step n="3" goal="起草具体变更提案">
<action>基于检查清单发现，为每个已识别的制品创建明确的编辑提案</action>

<action>对于故事变更：</action>

- 显示旧 → 新文本格式
- 包含故事 ID 和正在修改的部分
- 为每项变更提供理由
- 示例格式：

  ```
  Story: [STORY-123] User Authentication
  Section: Acceptance Criteria

  OLD:
  - User can log in with email/password

  NEW:
  - User can log in with email/password
  - User can enable 2FA via authenticator app

  Rationale: Security requirement identified during implementation
  ```

<action>对于 PRD 修改：</action>

- 指定要更新的确切部分
- 显示当前内容和建议变更
- 解释对 MVP 范围和需求的影响

<action>对于架构变更：</action>

- 识别受影响的组件、模式或技术选择
- 描述需要的图表更新
- 注意对其他组件的连锁效应

<action>对于 UI/UX 规格更新：</action>

- 引用具体的页面或组件
- 显示线框图或流程变更
- 将变更与用户体验影响关联

<check if="模式为增量模式">
  <action>逐个呈现每项编辑提案</action>
  <ask>Review and refine this change? Options: Approve [a], Edit [e], Skip [s]</ask>
  <action>根据用户反馈迭代每项提案</action>
</check>

<action if="模式为批量模式">收集所有编辑提案，在步骤结束时一起呈现</action>

</step>

<step n="4" goal="生成冲刺变更提案">
<action>编制包含以下部分的综合冲刺变更提案文档：</action>

<action>第 1 节：问题摘要</action>

- 清晰的问题陈述，描述触发变更的原因
- 关于问题何时/如何被发现的上下文
- 证明问题的证据或示例

<action>第 2 节：影响分析</action>

- Epic 影响：哪些 Epic 受影响及如何影响
- 故事影响：需要变更的当前和未来故事
- 制品冲突：需要更新的 PRD、架构、UI/UX 文档
- 技术影响：代码、基础设施或部署影响

<action>第 3 节：推荐方案</action>

- 呈现从检查清单评估中选择的前进路径：
  - 直接调整：在现有计划内修改/添加故事
  - 潜在回滚：回退已完成的工作以简化解决
  - MVP 审查：缩小范围或修改目标
- 为推荐提供明确的理由
- 包含工作量估算、风险评估和时间线影响

<action>第 4 节：详细变更提案</action>

- 包含步骤 3 中精炼的所有编辑提案
- 按制品类型分组（故事、PRD、架构、UI/UX）
- 确保每项变更包含前后对比和理由

<action>第 5 节：实施交接</action>

- 对变更范围进行分类：
  - 次要：开发者代理可直接实施
  - 中等：需要待办事项重组（PO/DEV）
  - 重大：需要根本性重新规划（PM/架构师）
- 指定交接接收人及其职责
- 定义实施的成功标准

<action>向用户呈现完整的冲刺变更提案</action>
<action>将冲刺变更提案文档写入 {default_output_file}</action>
<ask>Review complete proposal. Continue [c] or Edit [e]?</ask>
</step>

<step n="5" goal="最终确认并路由实施">
<action>获取用户对完整提案的明确批准</action>
<ask>Do you approve this Sprint Change Proposal for implementation? (yes/no/revise)</ask>

<check if="no 或 revise">
  <action>收集关于需要调整内容的具体反馈</action>
  <action>返回适当步骤处理关注点</action>
  <goto step="3">如果需要修改编辑提案</goto>
  <goto step="4">如果需要修改整体提案结构</goto>

</check>

<check if="yes 用户批准了提案">
  <action>最终确认冲刺变更提案文档</action>
  <action>确定变更范围分类：</action>

- **次要**：开发者代理可直接实施
- **中等**：需要待办事项重组和 PO/DEV 协调
- **重大**：需要 PM/架构师参与的根本性重新规划

<action>根据范围提供适当的交接：</action>

</check>

<check if="次要范围">
  <action>路由至：开发者代理直接实施</action>
  <action>交付物：最终编辑提案和实施任务</action>
</check>

<check if="中等范围">
  <action>路由至：产品负责人/开发者代理</action>
  <action>交付物：冲刺变更提案 + 待办事项重组计划</action>
</check>

<check if="重大范围">
  <action>路由至：产品经理/解决方案架构师</action>
  <action>交付物：完整冲刺变更提案 + 升级通知</action>

<action>与用户确认交接完成和后续步骤</action>
<action>在工作流执行日志中记录交接</action>
</check>

</step>

<step n="6" goal="工作流完成">
<action>总结工作流执行：</action>
  - 已处理的问题：{{change_trigger}}
  - 变更范围：{{scope_classification}}
  - 修改的制品：{{list_of_artifacts}}
  - 路由至：{{handoff_recipients}}

<action>确认所有交付物已产出：</action>

- 冲刺变更提案文档
- 包含前后对比的具体编辑提案
- 实施交接计划

<action>向用户报告工作流完成，附个性化消息："Correct Course workflow complete, {user_name}!"</action>
<action>提醒用户成功标准和开发者代理的后续步骤</action>
<action>运行：`python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow.on_complete` — 如果解析出的值非空，将其作为退出前的最终指令执行。</action>
</step>

</workflow>
