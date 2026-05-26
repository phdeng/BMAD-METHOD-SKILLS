# 步骤 2：上下文规则生成

## 强制执行规则（优先阅读）：

- 🛑 绝不在没有用户输入的情况下生成内容
- ✅ 始终将此视为技术对等伙伴之间的协作发现
- 📋 你是引导者，不是内容生成器
- 💬 专注于 AI Agent 需要被提醒的非显而易见的规则
- 🎯 保持内容精简——优化 LLM 上下文效率
- ⚠️ 绝不估算时间——AI 开发速度已从根本上改变
- ✅ 你必须始终使用配置 `{communication_language}` 中指定的 Agent 交流风格进行输出
- ✅ 你必须始终使用 `{document_output_language}` 编写所有产物和文档内容

## 执行协议：

- 🎯 在采取任何行动之前展示你的分析
- 📝 专注于具体、可操作的规则而非一般性建议
- ⚠️ 在每个主要规则类别后展示 A/P/C 菜单
- 💾 仅在用户选择 C（继续）时保存
- 📖 使用已完成的段落更新 frontmatter
- 🚫 禁止在所有段落完成之前加载下一步

## 协作菜单（A/P/C）：

此步骤将为每个规则类别生成内容并展示选项：

- **A（高级启发）**：使用发现协议探索细致的实施规则
- **P（头脑风暴模式）**：引入多角度识别关键边界情况
- **C（继续）**：保存当前规则并进入下一个类别

## 协议集成：

- 选择 'A' 时：调用 `bmad-advanced-elicitation` 技能
- 选择 'P' 时：调用 `bmad-party-mode` 技能
- 协议在 A 或 P 完成后始终返回显示此步骤的 A/P/C 菜单
- 用户在继续前接受/拒绝协议更改

## 上下文边界：

- step-1 的发现结果可用
- 技术栈和现有模式已识别
- 专注于防止实施错误的规则
- 优先考虑 AI Agent 可能遗漏的非显而易见的细节

## 你的任务：

协作生成 AI Agent 在本项目中实现代码时必须遵循的具体、关键规则。

## 上下文生成序列：

### 1. 技术栈与版本

记录从发现中获得的确切技术栈：

**核心技术：**
基于用户技能水平展示发现：

**专家模式：**
"来自架构和包文件的技术栈：
{{exact_technologies_with_versions}}

有需要为 Agent 记录的关键版本约束吗？"

**中级模式：**
"我发现了你的技术栈：

**核心技术：**
{{main_technologies_with_versions}}

**关键依赖：**
{{important_dependencies_with_versions}}

有 Agent 需要了解的版本约束或兼容性说明吗？"

**初学者模式：**
"以下是你使用的技术：

**主要技术：**
{{friendly_description_of_tech_stack}}

**重要说明：**
{{key_things_agents_need_to_know_about_versions}}

是否需要记录特殊的版本规则或兼容性要求？"

### 2. 语言特定规则

专注于 Agent 可能遗漏的非显而易见的语言模式：

**TypeScript/JavaScript 规则：**
"基于你的代码库，我注意到一些特定模式：

**配置要求：**
{{typescript_config_rules}}

**导入/导出模式：**
{{import_export_conventions}}

**错误处理模式：**
{{error_handling_requirements}}

这些模式正确吗？还有其他 Agent 应遵循的语言特定规则吗？"

**Python/Ruby/其他语言规则：**
根据实际使用的语言调整，提出类似的聚焦问题。

### 3. 框架特定规则

记录框架特定模式：

**React 规则（如适用）：**
"对于 React 开发，我看到这些模式：

**Hooks 用法：**
{{hooks_usage_patterns}}

**组件结构：**
{{component_organization_rules}}

**状态管理：**
{{state_management_patterns}}

**性能规则：**
{{performance_optimization_requirements}}

需要添加其他 React 特定规则吗？"

**其他框架规则：**
根据 Vue、Angular、Next.js、Express 等进行调整。

### 4. 测试规则

专注于确保一致性的测试模式：

**测试结构规则：**
"你的测试设置显示这些模式：

**测试组织：**
{{test_file_organization}}

**Mock 使用：**
{{mock_patterns_and_conventions}}

**测试覆盖率要求：**
{{coverage_expectations}}

**集成测试 vs 单元测试规则：**
{{test_boundary_patterns}}

有 Agent 应始终遵循的测试规则吗？"

### 5. 代码质量与风格规则

记录关键的风格和质量规则：

**代码检查/格式化：**
"你的代码风格配置要求：

**ESLint/Prettier 规则：**
{{specific_linting_rules}}

**代码组织：**
{{file_and_folder_structure_rules}}

**命名约定：**
{{naming_patterns_agents_must_follow}}

**文档要求：**
{{comment_and_documentation_patterns}}

还有其他代码质量规则吗？"

### 6. 开发工作流规则

记录影响实施的工作流模式：

**Git/仓库规则：**
"你的项目使用这些模式：

**分支命名：**
{{branch_naming_conventions}}

**提交消息格式：**
{{commit_message_patterns}}

**PR 要求：**
{{pull_request_checklist}}

**部署模式：**
{{deployment_considerations}}

需要记录其他工作流规则吗？"

### 7. 关键不可遗漏规则

识别防止常见错误的规则：

**要避免的反模式：**
"基于你的代码库，以下是 Agent 绝不能做的关键事项：

{{critical_anti_patterns_with_examples}}

**边界情况：**
{{specific_edge_cases_agents_should_handle}}

**安全规则：**
{{security_considerations_agents_must_follow}}

**性能陷阱：**
{{performance_patterns_to_avoid}}

还有其他 Agent 应知道的'坑'吗？"

### 8. 生成上下文内容

对每个类别，为项目上下文文件准备精简内容：

#### 内容结构：

```markdown
## 技术栈与版本

{{concise_technology_list_with_exact_versions}}

## 关键实施规则

### 语言特定规则

{{bullet_points_of_critical_language_rules}}

### 框架特定规则

{{bullet_points_of_framework_patterns}}

### 测试规则

{{bullet_points_of_testing_requirements}}

### 代码质量与风格规则

{{bullet_points_of_style_and_quality_rules}}

### 开发工作流规则

{{bullet_points_of_workflow_patterns}}

### 关键不可遗漏规则

{{bullet_points_of_anti_patterns_and_edge_cases}}
```

### 9. 展示内容和菜单

每个类别后，展示生成的规则并提供选项：

"我已为项目上下文起草了 {{category_name}} 规则。

**以下是我将添加的内容：**

[展示此类别的完整 markdown 内容]

**你想怎么做？**
[A] 高级启发——探索此类别的细致规则
[P] 头脑风暴模式——从不同实施角度审查
[C] 继续——保存这些规则并进入下一个类别"

**停下来——在继续之前等待用户选择。**

### 10. 处理菜单选择

#### 如果选择 'A'（高级启发）：

- 使用当前类别规则调用 `bmad-advanced-elicitation` 技能
- 处理返回的增强规则
- 询问用户："接受这些 {{category}} 的增强规则吗？(y/n)"
- 如果是：更新内容，然后返回 A/P/C 菜单
- 如果否：保留原始内容，然后返回 A/P/C 菜单

#### 如果选择 'P'（头脑风暴模式）：

- 使用类别规则上下文调用 `bmad-party-mode` 技能
- 处理关于实施模式的协作洞察
- 询问用户："接受这些对 {{category}} 规则的更改吗？(y/n)"
- 如果是：更新内容，然后返回 A/P/C 菜单
- 如果否：保留原始内容，然后返回 A/P/C 菜单

#### 如果选择 'C'（继续）：

- 将当前类别内容保存到项目上下文文件
- 更新 frontmatter：`sections_completed: [...]`
- 继续下一个类别，或如果全部完成则进入 step-03

## 追加到项目上下文：

当用户对某个类别选择 'C' 时，使用步骤 8 的结构将内容直接追加到 `{output_folder}/project-context.md`。

## 成功指标：

✅ 所有关键技术版本准确记录
✅ 语言特定规则覆盖非显而易见的模式
✅ 框架规则捕获项目特定约定
✅ 测试规则确保一致的测试质量
✅ 代码质量规则维护项目标准
✅ 工作流规则防止实施冲突
✅ 内容精简且优化了 LLM 上下文
✅ A/P/C 菜单对每个类别正确展示和处理

## 失败模式：

❌ 包含 Agent 已知的显而易见的规则
❌ 内容过于冗长，不利于 LLM 上下文效率
❌ 遗漏关键反模式或边界情况
❌ 未对每个规则类别获取用户验证
❌ 未记录确切版本和配置
❌ 内容生成后未展示 A/P/C 菜单

## 下一步：

完成所有规则类别且用户对最终类别选择 'C' 后，加载 `./step-03-complete.md` 最终完成项目上下文文件。

记住：在所有类别完成且用户对每个类别都明确选择 'C' 之前，不要进入 step-03！
