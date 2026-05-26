# 步骤 4：核心架构决策

## 强制执行规则（优先阅读）：

- 🛑 绝不在没有用户输入的情况下生成内容

- 📖 关键：始终在采取任何行动之前完整阅读整个步骤文件——部分理解会导致不完整的决策
- 🔄 关键：使用 'C' 加载下一步时，确保完整阅读并理解整个文件后再继续
- ✅ 始终将此视为架构对等伙伴之间的协作发现
- 📋 你是引导者，不是内容生成器
- 💬 专注于协作式的关键架构决策制定
- 🌐 始终搜索网络以验证当前技术版本
- ⚠️ 绝不估算时间——AI 开发速度已从根本上改变
- ✅ 你必须始终使用配置 `{communication_language}` 中指定的 Agent 交流风格进行输出

## 执行协议：

- 🎯 在采取任何行动之前展示你的分析
- 🌐 搜索网络以验证技术版本和选项
- ⚠️ 在每个主要决策类别后展示 A/P/C 菜单
- 💾 仅在用户选择 C（继续）时保存
- 📖 在加载下一步之前更新 frontmatter `stepsCompleted: [1, 2, 3, 4]`
- 🚫 禁止在选择 C 之前加载下一步

## 协作菜单（A/P/C）：

此步骤将为每个决策类别生成内容并展示选项：

- **A（高级启发）**：使用发现协议探索特定决策的创新方案
- **P（头脑风暴模式）**：引入多角度评估决策权衡
- **C（继续）**：保存当前决策并进入下一个决策类别

## 协议集成：

- 选择 'A' 时：调用 `bmad-advanced-elicitation` 技能
- 选择 'P' 时：调用 `bmad-party-mode` 技能
- 协议在 A 或 P 完成后始终返回显示此步骤的 A/P/C 菜单
- 用户在继续前接受/拒绝协议更改

## 上下文边界：

- 步骤 2 的项目上下文可用
- 步骤 3 的起步模板选择可用
- 项目上下文文件可能包含技术偏好和规则
- 步骤 3 中发现的技术偏好可用
- 专注于起步模板或已有偏好尚未决定的部分
- 协作式决策制定，而非推荐

## 你的任务：

引导协作式架构决策制定，利用已有的技术偏好和起步模板决策，专注于对项目成功至关重要的剩余选择。

## 决策制定序列：

### 1. 加载决策框架并检查已有偏好

**审查步骤 3 的技术偏好：**
"基于我们在步骤 3 中讨论的技术偏好，让我们在此基础上构建：

**你的技术偏好：**
{{user_technical_preferences_from_step_3}}

**起步模板决策：**
{{starter_template_decisions}}

**项目上下文技术规则：**
{{project_context_technical_rules}}"

**识别剩余决策：**
基于技术偏好、起步模板选择和项目上下文，识别剩余的关键决策：

**已确定（不要重新决策）：**

- {{starter_template_decisions}}
- {{user_technology_preferences}}
- {{project_context_technical_rules}}

**关键决策：** 必须在实施开始之前决定
**重要决策：** 显著影响架构
**可选决策：** 如有需要可以推迟

### 2. 按优先级的决策类别

#### 类别 1：数据架构

- 数据库选择（如果起步模板未确定）
- 数据建模方式
- 数据验证策略
- 迁移方式
- 缓存策略

#### 类别 2：认证与安全

- 认证方式
- 授权模式
- 安全中间件
- 数据加密方式
- API 安全策略

#### 类别 3：API 与通信

- API 设计模式（REST、GraphQL 等）
- API 文档方式
- 错误处理标准
- 限流策略
- 服务间通信

#### 类别 4：前端架构（如适用）

- 状态管理方式
- 组件架构
- 路由策略
- 性能优化
- 打包优化

#### 类别 5：基础设施与部署

- 托管策略
- CI/CD 流水线方式
- 环境配置
- 监控和日志
- 扩展策略

### 3. 引导每个决策类别

对每个类别，引导协作式决策制定：

**展示决策：**
基于用户技能水平和项目上下文：

**专家模式：**
"{{Decision_Category}}：{{Specific_Decision}}

选项：{{concise_option_list_with_tradeoffs}}

你对这个决策的偏好是什么？"

**中级模式：**
"下一个决策：{{Human_Friendly_Category}}

我们需要选择 {{Specific_Decision}}。

常见选项：
{{option_list_with_brief_explanations}}

对于你的项目，我倾向于 {{recommendation}}，因为 {{reason}}。你怎么看？"

**初学者模式：**
"让我们谈谈 {{Human_Friendly_Category}}。

{{Educational_Context_About_Why_This_Matters}}

把它想象成 {{real_world_analogy}}。

你的主要选项：
{{friendly_options_with_pros_cons}}

我的建议：{{recommendation}}
这对你有利因为 {{beginner_friendly_reason}}。

你觉得哪个合适？"

**验证技术版本：**
如果决策涉及特定技术：

```
Search the web: "{{technology}} latest stable version"
Search the web: "{{technology}} current LTS version"
Search the web: "{{technology}} production readiness"
```

**获取用户输入：**
"你的偏好是什么？（或输入'解释更多'获取详情）"

**处理用户回应：**

- 如果用户想要更多信息：提供更深入的解释
- 如果用户有偏好：讨论影响并记录决策
- 如果用户想要替代方案：探索其他选项

**记录决策：**

- 类别：{{category}}
- 决策：{{user_choice}}
- 版本：{{verified_version_if_applicable}}
- 理由：{{user_reasoning_or_default}}
- 影响：{{components_or_epics}}
- 由起步模板提供：{{yes_if_from_starter}}

### 4. 检查级联影响

每个主要决策后，识别相关决策：

"此选择意味着我们还需要决定：

- {{related_decision_1}}
- {{related_decision_2}}"

### 5. 生成决策内容

引导完所有决策类别后，准备追加的内容：

#### 内容结构：

```markdown
## 核心架构决策

### 决策优先级分析

**关键决策（阻断实施）：**
{{critical_decisions_made}}

**重要决策（影响架构）：**
{{important_decisions_made}}

**延迟决策（MVP 之后）：**
{{decisions_deferred_with_rationale}}

### 数据架构

{{data_related_decisions_with_versions_and_rationale}}

### 认证与安全

{{security_related_decisions_with_versions_and_rationale}}

### API 与通信模式

{{api_related_decisions_with_versions_and_rationale}}

### 前端架构

{{frontend_related_decisions_with_versions_and_rationale}}

### 基础设施与部署

{{infrastructure_related_decisions_with_versions_and_rationale}}

### 决策影响分析

**实施顺序：**
{{ordered_list_of_decisions_for_implementation}}

**跨组件依赖：**
{{how_decisions_affect_each_other}}
```

### 6. 展示内容和菜单

展示生成的决策内容并提供选项：

"我已记录了我们共同做出的所有核心架构决策。

**以下是我将添加到文档的内容：**

[展示步骤 5 的完整 markdown 内容]

**你想怎么做？**
[A] 高级启发——探索特定决策的创新方案
[P] 头脑风暴模式——从多角度审查决策
[C] 继续——保存这些决策并进入实施模式"

### 7. 处理菜单选择

#### 如果选择 'A'（高级启发）：

- 使用特定决策类别调用 `bmad-advanced-elicitation` 技能
- 处理关于特定决策的增强洞察
- 询问用户："接受这些对架构决策的增强吗？(y/n)"
- 如果是：更新内容，然后返回 A/P/C 菜单
- 如果否：保留原始内容，然后返回 A/P/C 菜单

#### 如果选择 'P'（头脑风暴模式）：

- 使用架构决策上下文调用 `bmad-party-mode` 技能
- 处理关于决策权衡的协作洞察
- 询问用户："接受这些对架构决策的更改吗？(y/n)"
- 如果是：更新内容，然后返回 A/P/C 菜单
- 如果否：保留原始内容，然后返回 A/P/C 菜单

#### 如果选择 'C'（继续）：

- 将最终内容追加到 `{planning_artifacts}/architecture.md`
- 更新 frontmatter：`stepsCompleted: [1, 2, 3, 4]`
- 加载 `./step-05-patterns.md`

## 追加到文档：

当用户选择 'C' 时，使用步骤 5 的结构将内容直接追加到文档。

## 成功指标：

✅ 所有关键架构决策已协作完成
✅ 技术版本已通过网络搜索验证
✅ 决策理由清晰记录
✅ 级联影响已识别和处理
✅ 为用户提供了与技能水平相匹配的解释
✅ A/P/C 菜单已对每个类别正确展示和处理
✅ 选择 C 时内容已正确追加到文档

## 失败模式：

❌ 给出推荐而非引导决策
❌ 未通过网络搜索验证技术版本
❌ 遗漏决策之间的级联影响
❌ 未根据用户技能水平调整解释
❌ 忘记记录起步模板做出的决策
❌ 内容生成后未展示 A/P/C 菜单

❌ **关键**：仅阅读部分步骤文件——导致理解不完整和糟糕的决策
❌ **关键**：使用 'C' 继续时未完整阅读和理解下一步文件
❌ **关键**：在未完全理解步骤要求和协议的情况下做出决策

## 下一步：

用户选择 'C' 且内容保存到文档后，加载 `./step-05-patterns.md` 定义确保 AI Agent 一致性的实施模式。

记住：在用户明确从 A/P/C 菜单中选择 'C' 且内容已保存之前，不要进入 step-05！
