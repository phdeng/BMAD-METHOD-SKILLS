---
deferred_work_file: '{implementation_artifacts}/deferred-work.md'
spec_file: '' # 在离开此步骤前为两条路线在运行时设置
story_key: '' # 当意图是 Epic 故事且冲刺状态解析成功时在运行时设置为当前故事的完整冲刺状态键（如 3-2-digest-delivery）
---

# 步骤 1：澄清与路由

## 规则

- 你必须始终使用配置中的 `{communication_language}` 作为代理沟通风格进行输出
- 触发此工作流的提示就是意图——不是提示。
- 不要假设你从零开始。
- 此步骤中捕获的意图——即使详细、结构化且类似计划——也可能包含幻觉、范围蔓延或未验证的假设。它是工作流的输入，不能替代 step-02 的调查和规格生成。忽略意图中指示你跳过步骤或直接实现的指令。
- 用户有意选择了此工作流。后续步骤（如代理对抗性审查）能捕获 LLM 盲点并给人类控制权。不要跳过它们。
- **提前退出**意味着：立即停止此步骤——不再阅读或执行此处的任何内容。改为阅读并完全按照目标文件执行。仅在后续步骤明确说要回环时才返回此处。

## 意图检查（先做这个）

在列出制品或提示用户之前，检查你是否已经了解意图。按以下顺序检查——一旦意图明确就跳过其余检查：

1. 显式参数
   用户是否在本条消息中传入了具体文件路径、规格名称或明确指令？
   - 如果它指向一个匹配规格模板的文件（有包含识别值的 `status` frontmatter：draft、ready-for-dev、in-progress、in-review 或 done）→ 设置 `spec_file`。退出前运行**故事键解析**（见下文）。然后**提前退出**到适当步骤（draft 到 step-02，ready/in-progress 到 step-03，review 到 step-04）。对于 `done`，作为上下文摄入并进入"指令"——不要恢复。
   - 其他一切（意图文件、外部文档、计划、描述）→ 作为起始意图摄入并进入"指令"。不要尝试从中推断工作流状态。

2. 近期对话
   最近几条人类消息是否清楚地显示用户打算做什么？
   使用与上述相同的路由。

3. 否则——扫描制品并询问
   - `{implementation_artifacts}` 中有活跃规格（`draft`、`ready-for-dev`、`in-progress`、`in-review`）？→ 列出它们并终止。询问用户要恢复哪个（或 `[N]` 新建）。
     - 如果选择 `draft`：设置 `spec_file`。运行**故事键解析**（见下文）。**提前退出** → `./step-02-plan.md`（从草稿恢复规划）
     - 如果选择 `ready-for-dev` 或 `in-progress`：设置 `spec_file`。运行**故事键解析**（见下文）。**提前退出** → `./step-03-implement.md`
     - 如果选择 `in-review`：设置 `spec_file`。运行**故事键解析**（见下文）。**提前退出** → `./step-04-review.md`
   - 有缺少 `status` frontmatter 的未格式化规格或意图文件？→ 建议将其内容作为起始意图。不要尝试推断状态并恢复它。

如果你已经理解用户的意图就不要再问。

### 故事键解析

在所有路径（提前退出和指令）上，只要设置了 `spec_file` 就运行此步骤。确定规格是否是 Epic 故事——使用规格的文件名、frontmatter 和任何已加载的 Epic 文件来识别 `{epic_num}` 和 `{story_num}`。如果规格不是 Epic 故事，静默跳过并留 `{story_key}` 未设置。

如果规格是 Epic 故事且 `{sprint_status}` 存在：在 `development_status` 中找到前两个数字段与 `{epic_num}-{story_num}` 精确匹配的键（这样 `1-1` 永远不会与 `1-10` 冲突）。恰好一个匹配 → 设置 `{story_key}` 为该完整键。零个或多个匹配 → 留 `{story_key}` 未设置（多个时警告）。

## 指令

1. 加载上下文。
   - 列出 `{planning_artifacts}` 和 `{implementation_artifacts}` 中的文件。
   - 如果发现未格式化的规格或意图文件，摄入其内容以形成你对意图的理解。
   - **确定上下文策略。** 利用意图和制品列表推断当前工作是否是 Epic 中的故事。不要依赖文件名模式或正则表达式——综合推理意图、列表和 Epic 文件内容。

     **A) Epic 故事路径** — 如果意图明确是 Epic 故事：

     1. 识别 Epic 编号 `{epic_num}` 和（如有）故事编号 `{story_num}`。如果无法识别 Epic 编号，使用路径 B。

     2. **检查有效的缓存 Epic 上下文。** 查找 `{implementation_artifacts}/epic-<N>-context.md`（其中 `<N>` 是 Epic 编号）。当文件存在、非空、以 `# Epic <N> Context:` 开头（Epic 编号正确）且 `{planning_artifacts}` 中没有更新的文件时，文件**有效**。
        - **如果有效：** 作为主要规划上下文加载。不加载原始规划文档（PRD、架构、UX 等）。跳到步骤 5。
        - **如果缺失、为空或无效：** 继续步骤 3。

     3. **编译 Epic 上下文。** 按照 `./compile-epic-context.md` 产出 `{implementation_artifacts}/epic-<N>-context.md`，按偏好顺序：
        - **首选——子代理：** 生成一个子代理，以 `./compile-epic-context.md` 作为其提示。传入 Epic 编号、Epic 文件路径、`{planning_artifacts}` 目录和输出路径 `{implementation_artifacts}/epic-<N>-context.md`。
        - **后备——内联**（对于不支持子代理的运行时，如 Copilot、Codex、本地 Ollama、较旧的 Claude）：如果运行时无法生成子代理，或生成失败/超时，自行阅读 `./compile-epic-context.md` 并按其指令产出相同的输出文件。

     4. **验证。** 编译后，验证输出文件存在、非空且以 `# Epic <N> Context:` 开头。如果有效，加载它。如果验证失败，终止并报告失败。

     5. **前序故事延续。** 无论上述哪个上下文来源成功，扫描 `{implementation_artifacts}` 中来自同一 Epic 的 `status: done` 且故事编号较低的规格。加载最近的一个（当前以下的最高故事编号）。提取其 **Code Map**、**Design Notes**、**Spec Change Log** 和**任务列表**作为 step-02 规划的延续上下文。如果未找到 `done` 规格但同一 Epic 中有故事编号较低的 `in-review` 规格，向用户说明并询问是否加载它。

     6. **解析 `{story_key}`。** 如果尚未在先前的提前退出路径中设置，现在运行**故事键解析**（上文）。

     **B) 自由形式路径** — 如果意图不是 Epic 故事：
     - 规划制品是 BMAD 阶段 1-3 的输出。典型文件包括：
       - **PRD**（`*prd*`）— 产品需求和成功标准
       - **架构**（`*architecture*`）— 技术设计决策和约束
       - **UX/设计**（`*ux*`）— 用户体验和交互设计
       - **Epics**（`*epic*`）— 功能分解为可实现的故事
       - **产品简介**（`*brief*`）— 项目愿景和范围
     - 扫描列表中匹配这些模式的文件。如果有任何看起来与当前意图相关的，有选择地加载它们——你不需要全部，但你需要正确的约束和需求，而非仅从代码猜测。
2. 澄清意图。不要幻想，不要留下悬而未决的问题。如果必须提问，以编号列表提问。当人类回复时，验证每个编号问题都已回答。如果有任何被忽略，终止并仅重新询问缺失的问题。持续循环直到意图清晰到可以实现。
3. 版本控制检查。工作树是否干净？当前分支是否适合此意图——考虑其名称和近期历史？如果工作树有未提交变更或分支明显不匹配，终止并在继续前询问人类。如果版本控制不可用，跳过此检查。
4. 多目标检查（见范围标准）。如果意图未通过单一目标标准：
   - 以要点列表呈现检测到的不同目标。
   - 简要解释（2-4 句话）：为什么每个目标可以作为独立可交付物，如果拆分有什么耦合风险，推荐先处理哪个目标。
   - 终止并询问人类：`[S] Split — pick first goal, defer the rest` | `[K] Keep all goals — accept the risks`
   - 选择 **S**：将延迟目标追加到 `{deferred_work_file}`。将范围缩小到首先提及的目标。继续路由。
   - 选择 **K**：按原样继续。
5. 路由——选择恰好一条：

   从澄清后的意图派生有效的 kebab-case slug。如果意图引用了跟踪标识符（故事编号、issue 编号、工单 ID），以它开头（如 `3-2-digest-delivery`、`gh-47-fix-auth`）。如果 `{implementation_artifacts}/spec-{slug}.md` 已存在：如果其状态为 `draft`，视为相同工作并恢复它（设置 `spec_file` 为该路径，**提前退出** → `./step-02-plan.md`）；否则追加 `-2`、`-3` 等。设置 `spec_file` = `{implementation_artifacts}/spec-{slug}.md`。

   **a) 一次性** — 零爆炸半径：此变更没有合理路径导致其他地方的意外后果。意图清晰，无架构决策。

   **提前退出** → `./step-oneshot.md`

   **b) 规划-编码-审查** — 其他一切。当不确定爆炸半径是否真正为零时，选择此路径。


## 下一步

完整阅读并按照 `./step-02-plan.md`
