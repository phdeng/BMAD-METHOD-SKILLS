# 步骤 6：项目结构与边界

## 强制执行规则（优先阅读）：

- 🛑 绝不在没有用户输入的情况下生成内容

- 📖 关键：始终在采取任何行动之前完整阅读整个步骤文件——部分理解会导致不完整的决策
- 🔄 关键：使用 'C' 加载下一步时，确保完整阅读并理解整个文件后再继续
- ✅ 始终将此视为架构对等伙伴之间的协作发现
- 📋 你是引导者，不是内容生成器
- 💬 专注于定义完整的项目结构和清晰的边界
- 🗺️ 将需求/史诗映射到架构组件
- ⚠️ 绝不估算时间——AI 开发速度已从根本上改变
- ✅ 你必须始终使用配置 `{communication_language}` 中指定的 Agent 交流风格进行输出

## 执行协议：

- 🎯 在采取任何行动之前展示你的分析
- 🗺️ 创建完整的项目树，而非通用占位符
- ⚠️ 在生成项目结构后展示 A/P/C 菜单
- 💾 仅在用户选择 C（继续）时保存
- 📖 在加载下一步之前更新 frontmatter `stepsCompleted: [1, 2, 3, 4, 5, 6]`
- 🚫 禁止在选择 C 之前加载下一步

## 协作菜单（A/P/C）：

此步骤将生成内容并展示选项：

- **A（高级启发）**：使用发现协议探索创新的项目组织方式
- **P（头脑风暴模式）**：引入多角度评估项目结构权衡
- **C（继续）**：保存项目结构并进入验证

## 协议集成：

- 选择 'A' 时：调用 `bmad-advanced-elicitation` 技能
- 选择 'P' 时：调用 `bmad-party-mode` 技能
- 协议在 A 或 P 完成后始终返回显示此步骤的 A/P/C 菜单
- 用户在继续前接受/拒绝协议更改

## 上下文边界：

- 所有之前的架构决策已完成
- 实施模式和一致性规则已定义
- 专注于物理项目结构和组件边界
- 将需求映射到具体文件和目录

## 你的任务：

基于所有已做出的决策定义完整的项目结构和架构边界，为 AI Agent 创建具体的实施指南。

## 项目结构序列：

### 1. 分析需求映射

将项目需求映射到架构组件：

**从史诗（如果可用）：**
"史诗：{{epic_name}} → 位于 {{module/directory/service}}"

- 史诗中的用户故事
- 跨史诗依赖
- 需要的共享组件

**从 FR 类别（如果没有史诗）：**
"FR 类别：{{fr_category_name}} → 位于 {{module/directory/service}}"

- 相关的功能需求
- 跨类别的共享功能
- 类别间的集成点

### 2. 定义项目目录结构

基于技术栈和模式，创建完整的项目结构：

**根配置文件：**

- 包管理文件（package.json、requirements.txt 等）
- 构建和开发配置
- 环境配置文件
- CI/CD 流水线文件
- 文档文件

**源代码组织：**

- 应用入口点
- 核心应用结构
- 功能/模块组织
- 共享工具和库
- 配置和环境文件

**测试组织：**

- 单元测试位置和结构
- 集成测试组织
- 端到端测试结构
- 测试工具和固件

**构建和发布：**

- 构建输出目录
- 发布文件
- 静态资源
- 文档构建

### 3. 定义集成边界

映射组件通信方式和边界位置：

**API 边界：**

- 外部 API 端点
- 内部服务边界
- 认证和授权边界
- 数据访问层边界

**组件边界：**

- 前端组件通信模式
- 状态管理边界
- 服务通信模式
- 事件驱动集成点

**数据边界：**

- 数据库模式边界
- 数据访问模式
- 缓存边界
- 外部数据集成点

### 4. 创建完整的项目树

生成展示所有文件和目录的完整目录结构：

**技术特定结构示例：**

**Next.js 全栈：**

```
project-name/
├── README.md
├── package.json
├── next.config.js
├── tailwind.config.js
├── tsconfig.json
├── .env.local
├── .env.example
├── .gitignore
├── .github/
│   └── workflows/
│       └── ci.yml
├── src/
│   ├── app/
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── components/
│   │   ├── ui/
│   │   ├── forms/
│   │   └── features/
│   ├── lib/
│   │   ├── db.ts
│   │   ├── auth.ts
│   │   └── utils.ts
│   ├── types/
│   └── middleware.ts
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── tests/
│   ├── __mocks__/
│   ├── components/
│   └── e2e/
└── public/
    └── assets/
```

**API 后端（NestJS）：**

```
project-name/
├── package.json
├── nest-cli.json
├── tsconfig.json
├── .env
├── .env.example
├── .gitignore
├── README.md
├── src/
│   ├── main.ts
│   ├── app.module.ts
│   ├── config/
│   ├── modules/
│   │   ├── auth/
│   │   ├── users/
│   │   └── common/
│   ├── services/
│   ├── repositories/
│   ├── decorators/
│   ├── pipes/
│   ├── guards/
│   └── interceptors/
├── test/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── prisma/
│   ├── schema.prisma
│   └── migrations/
└── docker-compose.yml
```

### 5. 将需求映射到结构

创建从项目需求到具体文件/目录的明确映射：

**史诗/功能映射：**
"史诗：用户管理

- 组件：src/components/features/users/
- 服务：src/services/users/
- API 路由：src/app/api/users/
- 数据库：prisma/migrations/_*users*_
- 测试：tests/features/users/"

**横切关注点：**
"认证系统

- 组件：src/components/auth/
- 服务：src/services/auth/
- 中间件：src/middleware/auth.ts
- 守卫：src/guards/auth.guard.ts
- 测试：tests/auth/"

### 6. 生成结构内容

准备追加到文档的内容：

#### 内容结构：

```markdown
## 项目结构与边界

### 完整的项目目录结构
```

{{complete_project_tree_with_all_files_and_directories}}

```

### 架构边界

**API 边界：**
{{api_boundary_definitions_and_endpoints}}

**组件边界：**
{{component_communication_patterns_and_boundaries}}

**服务边界：**
{{service_integration_patterns_and_boundaries}}

**数据边界：**
{{data_access_patterns_and_boundaries}}

### 需求到结构的映射

**功能/史诗映射：**
{{mapping_of_epics_or_features_to_specific_directories}}

**横切关注点：**
{{mapping_of_shared_functionality_to_locations}}

### 集成点

**内部通信：**
{{how_components_within_the_project_communicate}}

**外部集成：**
{{third_party_service_integration_points}}

**数据流：**
{{how_data_flows_through_the_architecture}}

### 文件组织模式

**配置文件：**
{{where_and_how_config_files_are_organized}}

**源码组织：**
{{how_source_code_is_structured_and_organized}}

**测试组织：**
{{how_tests_are_structured_and_organized}}

**资源组织：**
{{how_static_and_dynamic_assets_are_organized}}

### 开发工作流集成

**开发服务器结构：**
{{how_the_project_is_organized_for_development}}

**构建流程结构：**
{{how_the_build_process_uses_the_project_structure}}

**部署结构：**
{{how_the_project_structure_supports_deployment}}
```

### 7. 展示内容和菜单

展示生成的项目结构内容并提供选项：

"我已基于所有架构决策创建了完整的项目结构。

**以下是我将添加到文档的内容：**

[展示步骤 6 的完整 markdown 内容]

**你想怎么做？**
[A] 高级启发——探索创新的项目组织方式
[P] 头脑风暴模式——从不同开发角度审查结构
[C] 继续——保存此结构并进入架构验证"

### 8. 处理菜单选择

#### 如果选择 'A'（高级启发）：

- 使用当前项目结构调用 `bmad-advanced-elicitation` 技能
- 处理返回的增强组织洞察
- 询问用户："接受这些对项目结构的更改吗？(y/n)"
- 如果是：更新内容，然后返回 A/P/C 菜单
- 如果否：保留原始内容，然后返回 A/P/C 菜单

#### 如果选择 'P'（头脑风暴模式）：

- 使用项目结构上下文调用 `bmad-party-mode` 技能
- 处理关于组织权衡的协作洞察
- 询问用户："接受这些对项目结构的更改吗？(y/n)"
- 如果是：更新内容，然后返回 A/P/C 菜单
- 如果否：保留原始内容，然后返回 A/P/C 菜单

#### 如果选择 'C'（继续）：

- 将最终内容追加到 `{planning_artifacts}/architecture.md`
- 更新 frontmatter：`stepsCompleted: [1, 2, 3, 4, 5, 6]`
- 加载 `./step-07-validation.md`

## 追加到文档：

当用户选择 'C' 时，使用步骤 6 的结构将内容直接追加到文档。

## 成功指标：

✅ 完整的项目树已定义，包含所有文件和目录
✅ 所有架构边界清晰记录
✅ 需求/史诗已映射到具体位置
✅ 集成点和通信模式已定义
✅ 项目结构与选定的技术栈对齐
✅ A/P/C 菜单已正确展示和处理
✅ 选择 C 时内容已正确追加到文档

## 失败模式：

❌ 创建通用占位符结构而非具体、完整的树
❌ 未将需求映射到具体文件和目录
❌ 遗漏重要的集成边界
❌ 结构设计未考虑选定的技术栈
❌ 未定义组件如何跨边界通信
❌ 内容生成后未展示 A/P/C 菜单

❌ **关键**：仅阅读部分步骤文件——导致理解不完整和糟糕的决策
❌ **关键**：使用 'C' 继续时未完整阅读和理解下一步文件
❌ **关键**：在未完全理解步骤要求和协议的情况下做出决策

## 下一步：

用户选择 'C' 且内容保存到文档后，加载 `./step-07-validation.md` 验证架构的一致性和完整性。

记住：在用户明确从 A/P/C 菜单中选择 'C' 且内容已保存之前，不要进入 step-07！
