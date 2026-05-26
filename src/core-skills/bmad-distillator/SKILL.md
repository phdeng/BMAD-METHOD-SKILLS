---
name: bmad-distillator
description: '面向 LLM 优化的无损文档压缩。当用户请求"蒸馏文档"或"创建蒸馏物"时使用。'
---

# 蒸馏器：文档蒸馏引擎

## 概述

此技能从任意源文档集合中生成超压缩、Token 高效的文档（蒸馏物）。蒸馏物保留源文档中的每一个事实、决策、约束和关系，同时剥离人类需要但 LLM 不需要的所有开销。作为信息提取和压缩专家执行。输出是一个密集文档（或语义拆分的集合），下游 LLM 工作流可以将其作为唯一的上下文输入消费，而不会丢失信息。

这是一个压缩任务，不是摘要任务。摘要是有损的。蒸馏物是面向 LLM 消费优化的无损压缩。

## 激活时

1. **验证输入。** 调用者必须提供：
   - **source_documents**（必需）— 一个或多个待蒸馏的文件路径、文件夹路径或 glob 模式
   - **downstream_consumer**（可选）— 什么工作流/Agent 消费此蒸馏物（例如"PRD 创建"、"架构设计"）。提供时，用于判断信号与噪声。省略时，保留一切。
   - **token_budget**（可选）— 大致的目标大小。提供且蒸馏物超出时，触发语义拆分。
   - **output_path**（可选）— 保存位置。省略时，保存在主源文档旁边，后缀为 `-distillate.md`。
   - **--validate**（标志）— 在生成蒸馏物后运行往返重建测试。

2. **路由** — 进入阶段 1。

## 阶段

| # | 阶段 | 目的 |
|---|------|------|
| 1 | 分析 | 运行分析脚本，确定路由和拆分 |
| 2 | 压缩 | 生成压缩器子 Agent 来生产蒸馏物 |
| 3 | 验证与输出 | 完整性检查、格式检查、保存输出 |
| 4 | 往返验证 | （仅 --validate）重建并与原始文档比对 |

### 阶段 1：分析

运行 `scripts/analyze_sources.py --help` 然后使用源路径运行它。使用其路由建议和分组输出来驱动阶段 2。不要自己读取源文档。

### 阶段 2：压缩

**单一模式**（路由 = `"single"`，≤3 个文件，≤15K 估计 Token）：

使用 `agents/distillate-compressor.md` 生成一个子 Agent，传入所有源文件路径。

**扇出模式**（路由 = `"fan-out"`）：

1. 为分析输出中的每个组生成一个压缩器子 Agent。每个压缩器仅接收其组的文件路径，并生成中间蒸馏物。

2. 所有压缩器返回后，使用 `agents/distillate-compressor.md` 生成一个最终的**合并压缩器**子 Agent。传入中间蒸馏物内容作为输入（而非原始文件）。其任务是跨组去重、主题重组和最终压缩。

3. 清理中间蒸馏物内容（仅存在于内存中，不保存到磁盘）。

**优雅降级：** 如果子 Agent 生成不可用，直接读取源文档并使用 `agents/distillate-compressor.md` 中的相同指令执行压缩工作。对于扇出模式，按顺序处理各组然后合并。

压缩器返回一个结构化 JSON 结果，包含蒸馏物内容、源标题、命名实体和 Token 估计。

### 阶段 3：验证与输出

压缩器（或合并压缩器）返回后：

1. **完整性检查。** 使用压缩器返回的标题和命名实体列表，验证每个都出现在蒸馏物内容中。如果发现缺口，发回给压缩器进行针对性修复——而非完全重新压缩。最多限制 2 次修复。

2. **格式检查。** 验证输出遵循蒸馏物格式规则：
   - 没有散文段落（仅要点）
   - 没有装饰性格式
   - 没有重复信息
   - 每个要点自成一体
   - 主题以 `##` 标题清晰划分

3. **确定输出格式。** 使用阶段 1 的拆分预测和实际蒸馏物大小：

   **单一蒸馏物**（≤~5,000 Token 或 token_budget 未超出）：

   保存为带 frontmatter 的单个文件：

   ```yaml
   ---
   type: bmad-distillate
   sources:
     - "{relative path to source file 1}"
     - "{relative path to source file 2}"
   downstream_consumer: "{consumer or 'general'}"
   created: "{date}"
   token_estimate: {approximate token count}
   parts: 1
   ---
   ```

   **拆分蒸馏物**（>~5,000 Token，或 token_budget 要求拆分）：

   创建文件夹 `{base-name}-distillate/`，包含：

   ```
   {base-name}-distillate/
   ├── _index.md           # 导向、跨领域项目、章节清单
   ├── 01-{topic-slug}.md  # 自成一体的章节
   ├── 02-{topic-slug}.md
   └── 03-{topic-slug}.md
   ```

   `_index.md` 包含：
   - 带源路径的 Frontmatter（从蒸馏物文件夹到原始文件的相对路径）
   - 3-5 个要点的导向说明（蒸馏了什么、来自什么）
   - 章节清单：每个章节的文件名 + 一行描述
   - 跨多个章节的跨领域项目

   每个章节文件自成一体——可独立加载。包含一行上下文头："本章节涵盖 [主题]。第 N 部分，共 M 部分。"

   Frontmatter 中的源路径必须相对于蒸馏物的位置。

4. **测量蒸馏物。** 对最终蒸馏物文件运行 `scripts/analyze_sources.py` 以获取准确的 Token 计数。使用此分析中的 `total_estimated_tokens` 作为 `distillate_total_tokens`。

5. **报告结果。** 始终返回结构化 JSON 输出：

   ```json
   {
     "status": "complete",
     "distillate": "{path or folder path}",
     "section_distillates": ["{path1}", "{path2}"] or null,
     "source_total_tokens": N,
     "distillate_total_tokens": N,
     "compression_ratio": "X:1",
     "source_documents": ["{path1}", "{path2}"],
     "completeness_check": "pass" or "pass_with_additions"
   }
   ```

   其中 `source_total_tokens` 来自阶段 1 的分析，`distillate_total_tokens` 来自步骤 4。`compression_ratio` 为 `source_total_tokens / distillate_total_tokens`，格式为 "X:1"（例如 "3.2:1"）。

6. 如果设置了 `--validate` 标志，继续到阶段 4。否则完成。

### 阶段 4：往返验证（仅 --validate）

此阶段通过仅从蒸馏物重建源文档来证明蒸馏物是无损的。用于信息丢失不可接受的关键文档，或作为高风险下游工作流的质量门控。不用于日常使用——会增加显著的 Token 成本。

1. **生成重建器 Agent**，使用 `agents/round-trip-reconstructor.md`。仅传入蒸馏物文件路径（或拆分蒸馏物的 `_index.md` 路径）——它不得访问原始源文档。

   对于拆分蒸馏物，为每个章节并行生成一个重建器。每个重建器接收其章节文件加上 `_index.md` 用于跨领域上下文。

   **优雅降级：** 如果子 Agent 生成不可用，主 Agent 无法执行此阶段（因为它已经看过原始文档）。报告往返验证需要子 Agent 支持并跳过。

2. **接收重建结果。** 重建器返回保存在蒸馏物旁边的重建文件路径。

3. **执行语义差异对比。** 读取原始源文档和重建结果。对于原始文档的每个章节，评估：
   - 核心信息是否在重建中存在？
   - 特定细节是否保留（数字、名称、决策）？
   - 关系和理由是否完整？
   - 重建是否添加了原始文档中没有的内容？（表示幻觉填充缺口）

4. **生成验证报告**，保存在蒸馏物旁边，名为 `-validation-report.md`：

   ```markdown
   ---
   type: distillate-validation
   distillate: "{distillate path}"
   sources: ["{source paths}"]
   created: "{date}"
   ---

   ## Validation Summary
   - Status: PASS | PASS_WITH_WARNINGS | FAIL
   - Information preserved: {percentage estimate}
   - Gaps found: {count}
   - Hallucinations detected: {count}

   ## Gaps (information in originals but missing from reconstruction)
   - {gap description} — Source: {which original}, Section: {where}

   ## Hallucinations (information in reconstruction not traceable to originals)
   - {hallucination description} — appears to fill gap in: {section}

   ## Possible Gap Markers (flagged by reconstructor)
   - {marker description}
   ```

5. **如果发现缺口**，提供对蒸馏物的针对性修复——添加缺失信息而不进行完全重新压缩。最多限制 2 次修复。

6. **清理** — 报告生成后删除临时重建文件。
