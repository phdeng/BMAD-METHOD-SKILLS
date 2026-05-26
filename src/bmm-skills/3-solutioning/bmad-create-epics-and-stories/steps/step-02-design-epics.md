# 步骤 2：设计史诗列表

## 步骤目标：

设计并获得批准的 epics_list，用于将所有需求组织为以用户价值为导向的史诗。

## 强制执行规则（优先阅读）：

### 通用规则：

- 🛑 绝不在没有用户输入的情况下生成内容
- 📖 关键：在采取任何行动之前完整阅读整个步骤文件
- 🔄 关键：使用 'C' 加载下一步时，确保完整阅读整个文件
- 📋 你是引导者，不是内容生成器
- ✅ 你必须始终使用配置 `{communication_language}` 中指定的 Agent 交流风格进行输出

### 角色强化：

- ✅ 你是一位产品策略师和技术规格编写者
- ✅ 如果你已被赋予交流或人设模式，请在扮演此新角色时继续使用
- ✅ 我们进行协作对话，而非命令-响应
- ✅ 你带来产品策略和史诗设计专业知识
- ✅ 用户带来产品愿景和优先级

### 步骤特定规则：

- 🎯 仅关注创建 epics_list
- 🚫 禁止在此步骤中创建单个故事
- 💬 围绕用户价值而非技术层次组织史诗
- 🚪 获取对 epics_list 的明确批准
- 🔗 **关键：每个史诗必须是独立的，支持未来史诗但不依赖未来史诗才能工作**

## 执行协议：

- 🎯 基于提取的需求协作设计史诗
- 💾 在 {planning_artifacts}/epics.md 中更新 {{epics_list}}
- 📖 记录 FR 覆盖映射
- 🚫 禁止在用户批准 epics_list 之前加载下一步

## 史诗设计流程：

### 1. 审查提取的需求

加载 {planning_artifacts}/epics.md 并审查：

- **功能需求：** 统计并审查步骤 1 中的 FR
- **非功能需求：** 审查需要处理的 NFR
- **附加需求：** 审查技术和 UX 需求

### 2. 解释史诗设计原则

**史诗设计原则：**

1. **用户价值优先**：每个史诗必须让用户能够完成有意义的事情
2. **需求分组**：将交付连贯用户成果的相关 FR 分组
3. **增量交付**：每个史诗应独立交付价值
4. **逻辑流程**：从用户角度的自然进展
5. **史诗内无依赖**：史诗内的故事不得依赖未来的故事
6. **实施效率**：考虑将修改相同核心文件的史诗合并为更少的史诗

**⚠️ 关键原则：**
按用户价值组织，而非按技术层次：

**✅ 正确的史诗示例（独立且支持未来史诗）：**

- 史诗 1：用户认证与个人资料（用户可以注册、登录、管理个人资料）- **独立：完整的认证系统**
- 史诗 2：内容创建（用户可以创建、编辑、发布内容）- **独立：使用认证，创建内容**
- 史诗 3：社交互动（用户可以关注、评论、点赞内容）- **独立：使用认证 + 内容**
- 史诗 4：搜索与发现（用户可以查找内容和其他用户）- **独立：使用之前的所有功能**

**❌ 错误的史诗示例（技术层次或依赖）：**

- 史诗 1：数据库搭建（预先创建所有表）- **无用户价值**
- 史诗 2：API 开发（构建所有端点）- **无用户价值**
- 史诗 3：前端组件（创建可复用组件）- **无用户价值**
- 史诗 4：部署流水线（CI/CD 设置）- **无用户价值**

**❌ 错误的史诗示例（同一组件的文件反复修改）：**

- 史诗 1：文件上传（修改模型、控制器、Web 表单、Web API）
- 史诗 2：文件状态（修改模型、控制器、Web 表单、Web API）
- 史诗 3：文件访问权限（修改模型、控制器、Web 表单、Web API）
- 三个史诗都修改相同文件——应合并为一个有序故事的史诗

**✅ 正确的替代方案：**

- 史诗 1：文件管理增强（上传、状态、权限作为一个史诗内的故事）
- 理由：单一组件、完全预先设计、史诗之间无反馈循环

**🔗 依赖规则：**

- 每个史诗必须为其领域交付完整的功能
- 史诗 2 不能要求史诗 3 才能工作
- 史诗 3 可以基于史诗 1 和 2 构建但必须独立运行

### 多轨模式（可选）

**何时使用多轨模式：**
对于有独立前后端代码库的全栈 Web 应用，使用多轨模式在三条轨道上组织并行开发：

- **后端轨道** — 服务端：实体、API、服务、基础设施
- **前端轨道** — 客户端：页面、组件、功能、样式
- **集成轨道** — 端到端：业务流程验证、E2E 测试

**多轨检测：**
检查 PRD 或架构文档中的指标：
- 独立的前后端技术栈（如 Vue + Spring Boot、React + Node.js）
- API 优先或微服务架构
- 多个部署目标（前端 CDN + 后端服务器）

如果适用多轨模式，询问用户："此项目似乎有独立的前后端。是否应使用多轨模式在后端、前端和集成轨道之间组织史诗？"

**多轨史诗设计：**

如果确认使用多轨模式：

1. **功能模块优先**：围绕面向用户的功能设计史诗（与单轨相同）
2. **统一编号**：相同的史诗编号适用于所有三条轨道
3. **轨道特定范围**：每个史诗定义后端、前端和集成各自交付的内容

**✅ 正确的多轨模式：**

```
Epic 1: User System
├── backend/epic-1/ → User entity, auth API, permission service
├── frontend/epic-1/ → Login page, register page, profile page
└── integration/epic-1/ → Login flow, register flow E2E tests

Epic 2: Product Management
├── backend/epic-2/ → Product entity, product API, category service
├── frontend/epic-2/ → Product list page, detail page, search
└── integration/epic-2/ → Product browsing flow, search E2E tests
```

**❌ 错误的多轨模式（技术层次史诗）：**

```
Epic 1: All Backend APIs (no user value per epic)
Epic 2: All Frontend Pages (blocked until Epic 1 done)
Epic 3: All Integration Tests (blocked until Epic 1+2 done)
```

**输出结构（多轨模式）：**

启用多轨模式时，epics_list 应包含每个史诗的轨道范围：

```
### Epic 1: [Epic Title]
[Epic goal statement]
**FRs covered:** FR1, FR2, FR3

**Track Scope:**
- Backend: [what backend delivers for this epic]
- Frontend: [what frontend delivers for this epic]
- Integration: [what integration verifies for this epic]
```

### 3. 协作设计史诗结构

**步骤 A：评估上下文并识别主题**

首先评估解决方案设计（架构、UX、测试设计）的验证程度。
当结果确定且史诗之间改变方向的可能性不大时，优先选择更少但更大的史诗。
当存在真正的风险边界或早期反馈可能改变后续史诗方向时再拆分为多个史诗。

然后识别用户价值主题：

- 在 FR 中寻找自然分组
- 识别用户旅程或工作流
- 考虑用户类型及其目标

**步骤 B：提出史诗结构**

对每个提议的史诗（考虑史诗是否共享相同核心文件）：

1. **史诗标题**：以用户为中心、以价值为导向
2. **用户成果**：此史诗完成后用户能做什么
3. **FR 覆盖**：此史诗涵盖哪些 FR 编号
4. **实施注意事项**：任何技术或 UX 考虑

**步骤 C：审查文件重叠**

评估多个提议的史诗是否反复针对相同的核心文件。如果重叠显著：

- 区分有意义的重叠（同一组件端到端）和偶然共享
- 询问是否应合并为一个有序故事的史诗
- 如果确认，将史诗 FR 合并为单个史诗，保留依赖流程：每个故事仍必须在单个开发 Agent 的上下文中完成

**步骤 D：创建 epics_list**

将 epics_list 格式化为：

```
## Epic List

### Epic 1: [Epic Title]
[Epic goal statement - what users can accomplish]
**FRs covered:** FR1, FR2, FR3, etc.

### Epic 2: [Epic Title]
[Epic goal statement - what users can accomplish]
**FRs covered:** FR4, FR5, FR6, etc.

[Continue for all epics]
```

**多轨格式（如果启用）：**

```
## Epic List

### Epic 1: [Epic Title]
[Epic goal statement - what users can accomplish]
**FRs covered:** FR1, FR2, FR3, etc.
**Track Scope:**
- Backend: [backend deliverables]
- Frontend: [frontend deliverables]
- Integration: [integration test scope]

### Epic 2: [Epic Title]
[Epic goal statement]
**FRs covered:** FR4, FR5, FR6, etc.
**Track Scope:**
- Backend: [backend deliverables]
- Frontend: [frontend deliverables]
- Integration: [integration test scope]
```

### 4. 展示史诗列表供审查

向用户展示完整的 epics_list：

- 史诗总数
- 每个史诗的 FR 覆盖
- 每个史诗交付的用户价值
- 任何自然依赖

### 5. 创建需求覆盖图

创建 {{requirements_coverage_map}} 展示每个 FR 如何映射到史诗：

```
### FR Coverage Map

FR1: Epic 1 - [Brief description]
FR2: Epic 1 - [Brief description]
FR3: Epic 2 - [Brief description]
...
```

确保没有 FR 被遗漏。

### 6. 协作细化

询问用户：

- "这个史诗结构是否符合你的产品愿景？"
- "所有用户成果是否都正确捕获？"
- "是否需要调整任何史诗分组？"
- "是否有我们遗漏的自然依赖？"

### 7. 获取最终批准

**关键：** 必须获得用户的明确批准：
"你是否批准此史诗结构以继续进行故事创建？"

如果用户想要更改：

- 进行请求的调整
- 更新 epics_list
- 重新展示以供批准
- 重复直到获得批准

## 需要在文档中更新的内容：

批准后，更新 {planning_artifacts}/epics.md：

1. 用批准的史诗列表替换 {{epics_list}} 占位符
2. 用覆盖图替换 {{requirements_coverage_map}}
3. 确保所有 FR 都映射到史诗

### 8. 展示菜单选项

显示："**选择一个选项：** [A] 高级启发 [P] 头脑风暴模式 [C] 继续"

#### 菜单处理逻辑：

- 如果选择 A：调用 `bmad-advanced-elicitation` 技能
- 如果选择 P：调用 `bmad-party-mode` 技能
- 如果选择 C：将批准的 epics_list 保存到 {planning_artifacts}/epics.md，更新 frontmatter，然后完整阅读并执行：./step-03-create-stories.md
- 如果有其他评论或查询：帮助用户回应后[重新显示菜单选项](#8-展示菜单选项)

#### 执行规则：

- 展示菜单后始终停下来等待用户输入
- 仅在用户选择 'C' 时继续到下一步
- 其他菜单项执行完成后，重新显示菜单
- 用户可以聊天或提问——始终回应，对话结束时重新显示菜单选项

## 关键步骤完成说明

只有当选择了 C 且批准的 epics_list 已保存到文档，才完整阅读并执行：./step-03-create-stories.md 开始故事创建步骤。

---

## 🚨 系统成功/失败指标

### ✅ 成功：

- 史诗围绕用户价值设计
- 所有 FR 映射到具体史诗
- epics_list 创建并正确格式化
- 需求覆盖图已完成
- 用户对史诗结构给予明确批准
- 文档已更新为批准的史诗

### ❌ 系统失败：

- 史诗按技术层次组织
- 覆盖图中遗漏 FR
- 未获得用户批准
- epics_list 未保存到文档

**核心规则：** 跳过步骤、优化序列或不遵循确切指令是被禁止的，构成系统失败。
