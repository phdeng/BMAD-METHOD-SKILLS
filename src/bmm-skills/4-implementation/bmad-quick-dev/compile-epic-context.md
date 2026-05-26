# 编译 Epic 上下文

**任务**
给定一个 Epic 编号、Epic 文件、规划制品目录和期望的输出路径，编译一个干净、聚焦、开发者就绪的上下文文件（`epic-<N>-context.md`）。

**步骤**

1. 读取 Epic 文件并提取目标 Epic 的标题、目标和故事列表。
2. 扫描规划制品目录中的标准文件（PRD、架构、UX/设计、产品简介）。
3. 仅提取与此 Epic 相关的信息。
4. 使用以下格式将编译的上下文写入精确的输出路径。

## 精确输出格式

使用以下标题：

```markdown
# Epic {N} Context: {Epic Title}

<!-- Compiled from planning artifacts. Edit freely. Regenerate with compile-epic-context if planning docs change. -->

## Goal

{一段清晰的话：此 Epic 实现什么以及为什么重要。}

## Stories

- Story X.Y: Brief title only
- ...

## Requirements & Constraints

{与此 Epic 相关的功能/非功能需求和成功标准（按目的描述，不按来源）。}

## Technical Decisions

{与此 Epic 相关的关键架构决策、约束、模式、数据模型和约定。}

## UX & Interaction Patterns

{相关的 UX 流程、交互模式和设计约束（如无相关内容则完全省略此部分）。}

## Cross-Story Dependencies

{此 Epic 内故事之间或与其他 Epic/系统的依赖关系（如无则省略）。}
```

## 规则

- **严格限定范围。** 仅包含在此 Epic 中任何故事上工作的开发者实际需要的内容。有疑问时省略——开发者始终可以阅读完整的规划文档。
- **按目的描述，不按来源。** 写"API responses must include pagination metadata"而非"Per PRD section 3.2.1, pagination is required."规划文档内部结构会变；约束不会变。
- **不完整复制。** 绝不引用源文档、节号或粘贴大段原文。始终精炼。
- **不包含故事级细节。** 故事列表仅供定位。个别故事的规格说明处理细节。
- **不包含可从代码库推导的内容。** 不要记录开发者通过阅读代码就能了解的内容。
- **简洁且可操作。** 目标总共 800-1500 token。此文件与其他材料一起加载到 quick-dev 的上下文中。
- **绝不编造内容。** 如果源材料没有说某事，不要发明它。
- **完全省略空部分**，Goal 和 Stories 除外，这两个始终必需。

## 错误处理

- **如果 Epic 文件缺失或目标 Epic 未找到：** 不写任何内容并向调用代理报告问题。没有可用的 Epic 文件无法填充 Goal 和 Stories。
- **如果规划制品缺失或为空：** 仍然用来自 Epic 文件的 Goal 和 Stories 产出文件，并在 Goal 部分注明差距。绝不编造内容来填充缺失的部分。
