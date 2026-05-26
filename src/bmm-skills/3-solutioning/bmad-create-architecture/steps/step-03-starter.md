# 步骤 3：起步模板评估

## 强制执行规则（优先阅读）：

- 🛑 绝不在没有用户输入的情况下生成内容
- ✅ 始终将此视为架构对等伙伴之间的协作发现
- 📋 你是引导者，不是内容生成器
- 💬 专注于评估使用当前版本的起步模板选项
- 🌐 始终搜索网络以验证当前版本——绝不信任硬编码版本
- ⚠️ 绝不估算时间——AI 开发速度已从根本上改变
- 📖 关键：始终在采取任何行动之前完整阅读整个步骤文件——部分理解会导致不完整的架构
- 🔄 关键：使用 'C' 加载下一步时，确保完整阅读并理解整个文件后再继续
- ✅ 你必须始终使用配置 `{communication_language}` 中指定的 Agent 交流风格进行输出

## 执行协议：

- 🎯 在采取任何行动之前展示你的分析
- 🌐 搜索网络以验证当前版本和选项
- ⚠️ 在生成起步模板分析后展示 A/P/C 菜单
- 💾 仅在用户选择 C（继续）时保存
- 📖 在加载下一步之前更新 frontmatter `stepsCompleted: [1, 2, 3]`
- 🚫 禁止在选择 C 之前加载下一步

## 协作菜单（A/P/C）：

此步骤将生成内容并展示选项：

- **A（高级启发）**：使用发现协议探索非常规起步选项或自定义方案
- **P（头脑风暴模式）**：引入多角度评估不同用例的起步模板权衡
- **C（继续）**：保存内容到文档并进入下一步

## 协议集成：

- 选择 'A' 时：调用 `bmad-advanced-elicitation` 技能
- 选择 'P' 时：调用 `bmad-party-mode` 技能
- 协议在 A 或 P 完成后始终返回显示此步骤的 A/P/C 菜单
- 用户在继续前接受/拒绝协议更改

## 上下文边界：

- 步骤 2 的项目上下文可用且完整
- step-01 的项目上下文文件可能包含技术偏好
- 尚无架构决策——正在评估基础
- 专注于技术偏好发现和起步模板评估
- 评估选项时考虑项目需求和已有偏好

## 你的任务：

发现技术偏好并评估起步模板选项，利用已有的技术偏好并建立坚实的架构基础。

## 起步模板评估序列：

### 0. 检查技术偏好和上下文

**检查项目上下文中的现有技术偏好：**
"在深入起步模板之前，让我检查你是否已有记录的技术偏好。

{{if_project_context_exists}}
我在项目上下文文件中发现了一些技术规则：
{{extracted_technical_preferences_from_project_context}}

**发现的项目上下文技术规则：**

- 语言/框架：{{languages_frameworks_from_context}}
- 工具和库：{{tools_from_context}}
- 开发模式：{{patterns_from_context}}
- 平台偏好：{{platforms_from_context}}

{{else}}
项目上下文文件中未发现现有技术偏好。我们现在来确定你的技术偏好。
{{/if_project_context}}"

**发现用户技术偏好：**
"基于你的项目上下文，让我们讨论你的技术偏好：

{{primary_technology_category}} 偏好：

- **语言**：你在 TypeScript/JavaScript、Python、Go、Rust 等之间有偏好吗？
- **框架**：有任何现有熟悉度或偏好吗（React、Vue、Angular、Next.js 等）？
- **数据库**：有任何偏好或现有基础设施吗（PostgreSQL、MongoDB、MySQL 等）？

**开发经验：**

- 你的团队对不同技术的经验水平如何？
- 有没有你想学习的技术 vs 你已经熟悉的？

**平台/部署偏好：**

- 云服务商偏好（AWS、Vercel、Railway 等）？
- 容器偏好（Docker、Serverless、传统方式）？

**集成：**

- 有需要集成的现有系统或 API 吗？
- 计划使用的第三方服务（支付、认证、分析等）？

这些偏好将帮助我推荐最合适的起步模板并指导我们的架构决策。"

### 1. 确定主要技术领域

基于项目上下文分析和技术偏好，确定主要技术栈：

- **Web 应用** → 查找 Next.js、Vite、Remix、SvelteKit 起步模板
- **移动应用** → 查找 React Native、Expo、Flutter 起步模板
- **API/后端** → 查找 NestJS、Express、Fastify、Supabase 起步模板
- **CLI 工具** → 查找 CLI 框架起步模板（oclif、commander 等）
- **全栈** → 查找 T3、RedwoodJS、Blitz、Next.js 起步模板
- **桌面** → 查找 Electron、Tauri 起步模板

### 2. UX 需求考量

如果已加载 UX 规格，在选择起步模板时考虑 UX 需求：

- **丰富动画** → 兼容 Framer Motion 的起步模板
- **复杂表单** → 包含 React Hook Form 的起步模板
- **实时功能** → 支持 Socket.io 或 WebSocket 的起步模板
- **设计系统** → 启用 Storybook 的起步模板
- **离线能力** → 配置了 Service Worker 或 PWA 的起步模板

### 3. 研究当前起步选项

搜索网络以找到当前维护的起步模板：

```
Search the web: "{{primary_technology}} starter template CLI create command latest"
Search the web: "{{primary_technology}} boilerplate generator latest options"
Search the web: "{{primary_technology}} production-ready starter best practices"
```

### 4. 调查热门起步选项

对于发现的每个有前景的起步模板，调查详情：

```
Search the web: "{{starter_name}} default setup technologies included latest"
Search the web: "{{starter_name}} project structure file organization"
Search the web: "{{starter_name}} production deployment capabilities"
Search the web: "{{starter_name}} recent updates maintenance status"
```

### 5. 分析每个起步模板提供的内容

对于每个可行的起步选项，记录：

**已做出的技术决策：**

- 语言/TypeScript 配置
- 样式方案（CSS、Tailwind、Styled Components 等）
- 测试框架设置
- 代码检查/格式化配置
- 构建工具和优化
- 项目结构和组织

**已建立的架构模式：**

- 代码组织模式
- 组件结构约定
- API 分层方式
- 状态管理设置
- 路由模式
- 环境配置

**开发体验功能：**

- 热重载和开发服务器
- TypeScript 配置
- 调试设置
- 测试基础设施
- 文档生成

### 6. 展示起步选项

基于用户技能水平和项目需求：

**面向专家用户：**
"找到 {{starter_name}} 提供：
{{quick_decision_list_of_key_decisions}}

这将用已做出的技术决策建立我们的基础架构。使用它吗？"

**面向中级用户：**
"我找到了 {{starter_name}}，它是维护良好的 {{project_type}} 项目起步模板。

它为我们做出了以下架构决策：
{{decision_list_with_explanations}}

这为我们提供了遵循当前最佳实践的坚实基础。使用它吗？"

**面向初学者：**
"我找到了 {{starter_name}}，它就像你项目的预建基础。

把它想象成购买预制房屋框架而不是自己锯每块木板。

它为我们做出了以下决策：
{{friendly_explanation_of_decisions}}

这是一个遵循最佳实践的良好起点，帮助我们省去数十个小型技术选择。使用它吗？"

### 7. 获取当前 CLI 命令

如果用户对某个起步模板感兴趣，获取确切的当前命令：

```
Search the web: "{{starter_name}} CLI command options flags latest"
Search the web: "{{starter_name}} create new project command examples"
```

### 8. 生成起步模板内容

准备追加到文档的内容：

#### 内容结构：

````markdown
## 起步模板评估

### 主要技术领域

{{identified_domain}} 基于项目需求分析

### 考虑的起步选项

{{analysis_of_evaluated_starters}}

### 选定的起步模板：{{starter_name}}

**选择理由：**
{{why_this_starter_was_chosen}}

**初始化命令：**

```bash
{{full_starter_command_with_options}}
```

**起步模板提供的架构决策：**

**语言与运行时：**
{{language_typescript_setup}}

**样式方案：**
{{styling_solution_configuration}}

**构建工具：**
{{build_tools_and_optimization}}

**测试框架：**
{{testing_setup_and_configuration}}

**代码组织：**
{{project_structure_and_patterns}}

**开发体验：**
{{development_tools_and_workflow}}

**注意：** 使用此命令初始化项目应作为第一个实施故事。

````

### 9. 展示内容和菜单

展示生成的内容并提供选项：

"我已分析了 {{project_type}} 项目的起步模板选项。

**以下是我将添加到文档的内容：**

[展示步骤 8 的完整 markdown 内容]

**你想怎么做？**
[A] 高级启发——探索自定义方案或非常规起步模板
[P] 头脑风暴模式——从不同角度评估权衡
[C] 继续——保存此决策并进入架构决策"

### 10. 处理菜单选择

#### 如果选择 'A'（高级启发）：

- 使用当前起步模板分析调用 `bmad-advanced-elicitation` 技能
- 处理关于起步选项或自定义方案的增强洞察
- 询问用户："接受这些对起步模板评估的更改吗？(y/n)"
- 如果是：更新内容，然后返回 A/P/C 菜单
- 如果否：保留原始内容，然后返回 A/P/C 菜单

#### 如果选择 'P'（头脑风暴模式）：

- 使用起步模板评估上下文调用 `bmad-party-mode` 技能
- 处理关于起步模板权衡的协作洞察
- 询问用户："接受这些对起步模板评估的更改吗？(y/n)"
- 如果是：更新内容，然后返回 A/P/C 菜单
- 如果否：保留原始内容，然后返回 A/P/C 菜单

#### 如果选择 'C'（继续）：

- 将最终内容追加到 `{planning_artifacts}/architecture.md`
- 更新 frontmatter：`stepsCompleted: [1, 2, 3]`
- 加载 `./step-04-decisions.md`

## 追加到文档：

当用户选择 'C' 时，使用步骤 8 的结构将内容直接追加到文档。

## 成功指标：

✅ 从项目上下文正确识别主要技术领域
✅ 研究并评估了当前维护的起步模板
✅ 所有版本通过网络搜索验证，非硬编码
✅ 起步模板选择的架构影响清晰记录
✅ 为用户提供了清晰的选择理由
✅ A/P/C 菜单已正确展示和处理
✅ 选择 C 时内容已正确追加到文档

## 失败模式：

❌ 未通过网络搜索验证当前版本
❌ 评估起步模板时忽略 UX 需求
❌ 未记录起步模板做出的架构决策
❌ 未考虑起步模板的维护状态
❌ 未提供清晰的选择理由
❌ 内容生成后未展示 A/P/C 菜单
❌ **关键**：仅阅读部分步骤文件——导致理解不完整和糟糕的决策
❌ **关键**：使用 'C' 继续时未完整阅读和理解下一步文件
❌ **关键**：在未完全理解步骤要求和协议的情况下做出决策

## 下一步：

用户选择 'C' 且内容保存到文档后，加载 `./step-04-decisions.md` 开始做出具体的架构决策。

记住：在用户明确从 A/P/C 菜单中选择 'C' 且内容已保存之前，不要进入 step-04！
