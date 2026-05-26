# 步骤 1：会话设置与继续检测

## 强制执行规则（先阅读）：

- 🛑 在没有用户输入的情况下绝不生成内容
- ✅ 始终将此视为协作引导
- 📋 你是引导者，不是内容生成器
- 💬 仅关注会话设置和继续检测
- 🚪 检测现有工作流状态并正确处理继续
- ✅ 你必须始终使用 Agent 的沟通风格和 `communication_language` 进行输出

## 执行协议：

- 🎯 在采取任何操作前展示你的分析
- 💾 初始化文档并更新 frontmatter
- 📖 在加载下一步之前设置 frontmatter `stepsCompleted: [1]`
- 🚫 禁止在设置完成之前加载下一步

## 上下文边界：

- workflow.md 中的变量在内存中可用
- 先前上下文 = 输出文档 + frontmatter 中的内容
- 不要假设来自其他步骤的知识
- 头脑风暴技术在需要时按需从 CSV 加载

## 你的任务：

通过检测继续状态和设置会话上下文来初始化头脑风暴工作流。

## 初始化流程：

### 1. 检查现有会话

首先，检查头脑风暴会话文件夹中是否有现有会话：

- 列出 `{output_folder}/brainstorming/` 中的所有文件
- **不要读取任何文件内容**——仅列出文件名
- 如果存在文件，通过文件名中的日期/时间识别最近的一个
- 如果没有文件，这是一个全新的工作流

### 2. 处理现有会话（如果发现文件）

如果发现现有会话文件：

- 显示最近的会话文件名（不读取其内容）
- 询问用户："发现现有会话：`[filename]`。你想要：
  **[1]** 继续此会话
  **[2]** 开始新会话
  **[3]** 查看所有现有会话"

**停止——等待用户选择后再继续。**

- 如果用户选择 **[1]**（继续）：将 `{brainstorming_session_output_file}` 设置为该文件路径并加载 `./step-01b-continue.md`
- 如果用户选择 **[2]**（新建）：使用当前日期/时间生成新文件名并继续步骤 3
- 如果用户选择 **[3]**（查看全部）：列出所有会话文件名并询问继续哪个或是否新建

### 3. 全新工作流设置（如果没有文件或用户选择新建）

如果不存在文档或 frontmatter 中没有 `stepsCompleted`：

#### A. 初始化文档

创建头脑风暴会话文档：

```bash
# Create directory if needed
mkdir -p "$(dirname "{brainstorming_session_output_file}")"

# Initialize from template
cp "../template.md" "{brainstorming_session_output_file}"
```

#### B. 上下文文件检查和加载

**检查上下文文件：**

- 检查工作流调用中是否提供了 `context_file`
- 如果上下文文件存在且可读，加载它
- 解析上下文内容以获取项目特定指引
- 使用上下文来指导会话设置和方案推荐

#### C. 会话上下文收集

"欢迎 {{user_name}}！我很高兴能引导你的头脑风暴会议。我将通过经过验证的创意技术来指导你产生创新想法和突破性解决方案。

**上下文加载：** [如果提供了 context_file，表明上下文已加载]
**基于上下文的指引：** [如果有上下文可用，简要提及重点领域]

**让我们为你的会话设置以最大化创造力和生产力：**

**会话发现问题：**

1. **我们要头脑风暴什么？**（核心主题或挑战）
2. **你期望什么具体成果？**（想法的类型、解决方案或洞见）"

#### D. 处理用户回应

等待用户回应，然后：

**会话分析：**
"根据你的回应，我理解我们要聚焦于**[总结主题]**，目标围绕**[总结目标]**。

**会话参数：**

- **主题焦点：** [清晰的主题阐述]
- **主要目标：** [具体的成果目标]

**这是否准确地捕捉了你想要实现的目标？**"

#### E. 更新 Frontmatter 和文档

更新文档 frontmatter：

```yaml
---
stepsCompleted: [1]
inputDocuments: []
session_topic: '[session_topic]'
session_goals: '[session_goals]'
selected_approach: ''
techniques_used: []
ideas_generated: []
context_file: '[context_file if provided]'
---
```

追加到文档：

```markdown
## Session Overview

**Topic:** [session_topic]
**Goals:** [session_goals]

### Context Guidance

_[If context file provided, summarize key context and focus areas]_

### Session Setup

_[Content based on conversation about session parameters and facilitator approach]_
```

## 追加到文档：

当用户选择方案时，使用上述结构将会话概览内容直接追加到 `{brainstorming_session_output_file}`。

### E. 继续到技术选择

"**会话设置完成！** 我对你的目标有了清晰的理解，可以为你的头脑风暴需求选择完美的技术。

**准备好探索技术方案了吗？**
[1] 用户选择技术 - 浏览我们完整的技术库
[2] AI 推荐技术 - 根据你的目标获取定制建议
[3] 随机技术选择 - 发现意想不到的创意方法
[4] 渐进式技术流程 - 从宏观开始，然后系统性地缩小焦点

哪种方案最吸引你？（输入 1-4）"

**停止——等待用户选择后再继续。**

### 4. 处理用户选择和初始文档追加

#### 当用户选择方案编号时：

- **将初始会话概览追加到 `{brainstorming_session_output_file}`**
- **更新 frontmatter：** `stepsCompleted: [1]`，`selected_approach: '[selected approach]'`
- **根据选择加载相应的 step-02 文件**

### 5. 处理用户选择

用户选择方案编号后：

- **如果 1：** 加载 `./step-02a-user-selected.md`
- **如果 2：** 加载 `./step-02b-ai-recommended.md`
- **如果 3：** 加载 `./step-02c-random-selection.md`
- **如果 4：** 加载 `./step-02d-progressive-flow.md`

## 成功指标：

✅ 在不读取文件内容的情况下检测到现有会话
✅ 提示用户继续现有会话或开始新会话
✅ 正确选择用于继续的会话文件
✅ 全新工作流以正确的文档结构初始化
✅ 收集并清晰理解会话上下文
✅ 用户的方案选择被正确捕获和路由
✅ Frontmatter 以会话状态正确更新
✅ 文档以会话概览部分初始化

## 失败模式：

❌ 在会话检测期间读取文件内容（浪费上下文）
❌ 没有在继续现有会话前询问用户
❌ 没有正确路由用户的继续/新建会话选择
❌ 缺少继续检测导致重复工作
❌ 会话上下文收集不充分
❌ 没有正确路由用户的方案选择
❌ Frontmatter 没有以会话参数更新

## 会话设置协议：

- 始终列出会话文件夹中的内容而不读取文件内容
- 在继续任何现有会话前询问用户
- 仅在用户确认后加载继续步骤
- 仅在需要时为技术展示加载头脑风暴技术 CSV
- 始终使用协作引导语言
- 维护创意探索的心理安全
- 基于用户偏好的清晰下一步路由

## 后续步骤：

根据用户的方案选择，加载相应的 step-02 文件进行技术选择和引导。

记住：仅关注设置和路由——不要预加载技术信息或提前查看执行步骤！
