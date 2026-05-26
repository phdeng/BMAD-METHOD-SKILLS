# 变更引导检查清单

<critical>此检查清单作为 ./workflow.md 的一部分执行</critical>
<critical>与用户系统地完成每个部分，记录发现和影响</critical>

<checklist>

<section n="1" title="理解触发因素和上下文">

<check-item id="1.1">
<prompt>识别揭示此问题的触发故事</prompt>
<action>记录故事 ID 和简要描述</action>
<status>[ ] Done / [ ] N/A / [ ] Action-needed</status>
</check-item>

<check-item id="1.2">
<prompt>精确定义核心问题</prompt>
<action>对问题类型进行分类：</action>
  - 实施过程中发现的技术限制
  - 来自利益相关方的新需求
  - 对原始需求的误解
  - 战略转向或市场变化
  - 方案失败需要不同的解决方案
<action>编写清晰的问题陈述</action>
<status>[ ] Done / [ ] N/A / [ ] Action-needed</status>
</check-item>

<check-item id="1.3">
<prompt>评估初始影响并收集支持证据</prompt>
<action>收集具体示例、错误消息、利益相关方反馈或技术约束</action>
<action>记录证据以供后续参考</action>
<status>[ ] Done / [ ] N/A / [ ] Action-needed</status>
</check-item>

<halt-condition>
<action if="触发因素不明确">终止："Cannot proceed without understanding what caused the need for change"</action>
<action if="未提供证据">终止："Need concrete evidence or examples of the issue before analyzing impact"</action>
</halt-condition>

</section>

<section n="2" title="Epic 影响评估">

<check-item id="2.1">
<prompt>评估包含触发故事的当前 Epic</prompt>
<action>该 Epic 是否仍可按原计划完成？</action>
<action>如果不能，需要哪些修改？</action>
<status>[ ] Done / [ ] N/A / [ ] Action-needed</status>
</check-item>

<check-item id="2.2">
<prompt>确定所需的 Epic 级别变更</prompt>
<action>检查每种情况：</action>
  - 修改现有 Epic 的范围或验收标准
  - 添加新 Epic 来处理问题
  - 移除或延迟不再可行的 Epic
  - 基于新理解完全重新定义 Epic
<action>记录所需的具体 Epic 变更</action>
<status>[ ] Done / [ ] N/A / [ ] Action-needed</status>
</check-item>

<check-item id="2.3">
<prompt>审查所有剩余计划 Epic 的必要变更</prompt>
<action>检查每个未来 Epic 的影响</action>
<action>识别可能受影响的依赖关系</action>
<status>[ ] Done / [ ] N/A / [ ] Action-needed</status>
</check-item>

<check-item id="2.4">
<prompt>检查问题是否使未来 Epic 失效或需要新 Epic</prompt>
<action>此变更是否使任何已计划的 Epic 过时？</action>
<action>是否需要新 Epic 来填补此变更造成的差距？</action>
<status>[ ] Done / [ ] N/A / [ ] Action-needed</status>
</check-item>

<check-item id="2.5">
<prompt>考虑 Epic 顺序或优先级是否应改变</prompt>
<action>基于此问题是否应重新排列 Epic 顺序？</action>
<action>优先级是否需要调整？</action>
<status>[ ] Done / [ ] N/A / [ ] Action-needed</status>
</check-item>

</section>

<section n="3" title="制品冲突和影响分析">

<check-item id="3.1">
<prompt>检查 PRD 是否存在冲突</prompt>
<action>问题是否与 PRD 核心目标或目的冲突？</action>
<action>需求是否需要修改、添加或移除？</action>
<action>已定义的 MVP 是否仍可实现，还是需要调整范围？</action>
<status>[ ] Done / [ ] N/A / [ ] Action-needed</status>
</check-item>

<check-item id="3.2">
<prompt>审查架构文档是否存在冲突</prompt>
<action>检查每个区域的影响：</action>
  - 系统组件及其交互
  - 架构模式和设计决策
  - 技术栈选择
  - 数据模型和模式
  - API 设计和契约
  - 集成点
<action>记录需要更新的具体架构部分</action>
<status>[ ] Done / [ ] N/A / [ ] Action-needed</status>
</check-item>

<check-item id="3.3">
<prompt>检查 UI/UX 规格是否存在冲突</prompt>
<action>检查以下方面的影响：</action>
  - 用户界面组件
  - 用户流程和旅程
  - 线框图或原型
  - 交互模式
  - 无障碍考虑
<action>注明需要修改的具体 UI/UX 部分</action>
<status>[ ] Done / [ ] N/A / [ ] Action-needed</status>
</check-item>

<check-item id="3.4">
<prompt>考虑对其他制品的影响</prompt>
<action>审查其他制品的影响：</action>
  - 部署脚本
  - 基础设施即代码（IaC）
  - 监控和可观测性设置
  - 测试策略
  - 文档
  - CI/CD 管道
<action>记录需要更新的二级制品</action>
<status>[ ] Done / [ ] N/A / [ ] Action-needed</status>
</check-item>

</section>

<section n="4" title="前进路径评估">

<check-item id="4.1">
<prompt>评估选项 1：直接调整</prompt>
<action>能否通过修改现有故事来解决问题？</action>
<action>能否在当前 Epic 结构内添加新故事？</action>
<action>这种方案是否能维持项目时间线和范围？</action>
<action>工作量估算：[High/Medium/Low]</action>
<action>风险级别：[High/Medium/Low]</action>
<status>[ ] Viable / [ ] Not viable</status>
</check-item>

<check-item id="4.2">
<prompt>评估选项 2：潜在回滚</prompt>
<action>回退最近完成的故事是否会简化问题处理？</action>
<action>哪些故事需要回退？</action>
<action>回退的工作量是否值得获得的简化？</action>
<action>工作量估算：[High/Medium/Low]</action>
<action>风险级别：[High/Medium/Low]</action>
<status>[ ] Viable / [ ] Not viable</status>
</check-item>

<check-item id="4.3">
<prompt>评估选项 3：PRD MVP 审查</prompt>
<action>在此问题下原始 PRD MVP 是否仍可实现？</action>
<action>MVP 范围是否需要缩减或重新定义？</action>
<action>核心目标是否需要基于新约束进行修改？</action>
<action>如果缩减范围，哪些内容将延迟到 MVP 之后？</action>
<action>工作量估算：[High/Medium/Low]</action>
<action>风险级别：[High/Medium/Low]</action>
<status>[ ] Viable / [ ] Not viable</status>
</check-item>

<check-item id="4.4">
<prompt>选择推荐的前进路径</prompt>
<action>基于所有选项的分析，选择最佳路径</action>
<action>提供明确的理由，考虑：</action>
  - 实施工作量和时间线影响
  - 技术风险和复杂性
  - 对团队士气和动力的影响
  - 长期可持续性和可维护性
  - 利益相关方期望和商业价值
<action>选定方案：[Option 1 / Option 2 / Option 3 / Hybrid]</action>
<action>理由：[记录推理过程]</action>
<status>[ ] Done / [ ] N/A / [ ] Action-needed</status>
</check-item>

</section>

<section n="5" title="冲刺变更提案组件">

<check-item id="5.1">
<prompt>创建问题摘要</prompt>
<action>编写清晰、简洁的问题陈述</action>
<action>包含关于发现和影响的上下文</action>
<status>[ ] Done / [ ] N/A / [ ] Action-needed</status>
</check-item>

<check-item id="5.2">
<prompt>记录 Epic 影响和制品调整需求</prompt>
<action>总结 Epic 影响评估（第 2 部分）的发现</action>
<action>总结制品冲突分析（第 3 部分）的发现</action>
<action>具体说明需要哪些变更及原因</action>
<status>[ ] Done / [ ] N/A / [ ] Action-needed</status>
</check-item>

<check-item id="5.3">
<prompt>呈现推荐的前进路径及理由</prompt>
<action>包含第 4 部分中选定的方案</action>
<action>提供推荐的完整理由</action>
<action>说明考虑过的权衡和备选方案</action>
<status>[ ] Done / [ ] N/A / [ ] Action-needed</status>
</check-item>

<check-item id="5.4">
<prompt>定义 PRD MVP 影响和高级行动计划</prompt>
<action>明确说明 MVP 是否受影响</action>
<action>概述实施所需的主要行动项</action>
<action>识别依赖关系和排序</action>
<status>[ ] Done / [ ] N/A / [ ] Action-needed</status>
</check-item>

<check-item id="5.5">
<prompt>制定代理交接计划</prompt>
<action>确定哪些角色/代理将执行变更：</action>
  - 开发者代理（用于实施）
  - 产品负责人/开发者（用于待办事项变更）
  - 产品经理/架构师（用于战略变更）
<action>定义每个角色的职责</action>
<status>[ ] Done / [ ] N/A / [ ] Action-needed</status>
</check-item>

</section>

<section n="6" title="最终审查和交接">

<check-item id="6.1">
<prompt>审查检查清单完成情况</prompt>
<action>验证所有适用部分已处理</action>
<action>确认所有 [Action-needed] 项已记录</action>
<action>确保分析全面且可操作</action>
<status>[ ] Done / [ ] N/A / [ ] Action-needed</status>
</check-item>

<check-item id="6.2">
<prompt>验证冲刺变更提案准确性</prompt>
<action>审查完整提案的一致性和清晰度</action>
<action>确保所有推荐都有分析支撑</action>
<action>检查提案是否可操作且具体</action>
<status>[ ] Done / [ ] N/A / [ ] Action-needed</status>
</check-item>

<check-item id="6.3">
<prompt>获取用户明确批准</prompt>
<action>向用户呈现完整提案</action>
<action>获取明确的是/否批准</action>
<action>记录批准及任何条件</action>
<status>[ ] Done / [ ] N/A / [ ] Action-needed</status>
</check-item>

<check-item id="6.4">
<prompt>更新 sprint-status.yaml 以反映批准的 Epic 变更</prompt>
<action>如果添加了 Epic：添加状态为 'backlog' 的新 Epic 条目</action>
<action>如果移除了 Epic：移除相应条目</action>
<action>如果 Epic 重新编号：更新 Epic ID 和故事引用</action>
<action>如果添加/移除了故事：更新受影响 Epic 中的故事条目</action>
<status>[ ] Done / [ ] N/A / [ ] Action-needed</status>
</check-item>

<check-item id="6.5">
<prompt>确认后续步骤和交接计划</prompt>
<action>与用户审查交接职责</action>
<action>确保所有利益相关方了解其角色</action>
<action>确认时间线和成功标准</action>
<status>[ ] Done / [ ] N/A / [ ] Action-needed</status>
</check-item>

<halt-condition>
<action if="任何关键部分无法完成">终止："Cannot proceed to proposal without complete impact analysis"</action>
<action if="未获得用户批准">终止："Must have explicit approval before implementing changes"</action>
<action if="交接职责不明确">终止："Must clearly define who will execute the proposed changes"</action>
</halt-condition>

</section>

</checklist>

<execution-notes>
<note>此检查清单用于影响项目方向的重大变更</note>
<note>与用户交互式工作——由他们做最终决定</note>
<note>分析问题时要客观，不要追责</note>
<note>专业地将变更视为改善项目的机会</note>
<note>在整个过程中保持对话上下文——这是协作工作</note>
</execution-notes>
