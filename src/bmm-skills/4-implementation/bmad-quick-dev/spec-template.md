---
title: '{title}'
type: 'feature' # feature | bugfix | refactor | chore
created: '{date}'
status: 'draft' # draft | ready-for-dev | in-progress | in-review | done
context: [] # 可选：`{project-root}/` 前缀的路径，指向实现代理应加载的项目级标准/文档。保持简短——仅包含尚未精炼到规格正文中的内容。
---

<!-- 目标：900-1300 token。高于 1600 = 上下文衰减风险高。
     绝不过度指定"如何"——使用边界 + 示例替代。
     内聚的跨层故事（DB+BE+UI）保留在一个文件中。
     重要：填写此模板时移除所有 HTML 注释。 -->

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

<!-- 什么有问题或缺失，为什么重要。然后是高层方案——"做什么"而非"怎么做"。 -->

**Problem:** ONE_TO_TWO_SENTENCES

**Approach:** ONE_TO_TWO_SENTENCES

## Boundaries & Constraints

<!-- 三个层级：Always = 不变规则。Ask First = 需人类把关的决策。Never = 超出范围 + 禁止的方案。 -->

**Always:** INVARIANT_RULES

**Ask First:** DECISIONS_REQUIRING_HUMAN_APPROVAL
<!-- 代理：如果执行过程中触发了这些中的任何一个，停下来在继续前询问用户。 -->

**Never:** NON_GOALS_AND_FORBIDDEN_APPROACHES

## I/O & Edge-Case Matrix

<!-- 如果不存在有意义的 I/O 场景，删除整个此部分。不要写"N/A"或"None"。 -->

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| HAPPY_PATH | INPUT | OUTCOME | N/A |
| ERROR_CASE | INPUT | OUTCOME | ERROR_HANDLING |

</frozen-after-approval>

## Code Map

<!-- 代理在规划阶段填充。带注释的路径防止盲目搜索代码库。 -->

- `FILE` -- ROLE_OR_RELEVANCE
- `FILE` -- ROLE_OR_RELEVANCE

## Tasks & Acceptance

<!-- 任务：反引号引用的文件路径 -- 操作 -- 理由。优先每个任务一个文件；仅在拆分不自然时才将紧耦合变更分组。 -->
<!-- 如果存在 I/O Matrix，包含一个对其边界情况进行单元测试的任务。 -->
<!-- AC 覆盖 I/O Matrix 未捕获的系统级行为。不要在此重复 I/O 场景。 -->

**Execution:**
- [ ] `FILE` -- ACTION -- RATIONALE

**Acceptance Criteria:**
- Given PRECONDITION, when ACTION, then EXPECTED_RESULT

## Spec Change Log

<!-- 仅追加。由 step-04 在审查循环中填充。不要修改或删除现有条目。
     每个条目记录：什么发现触发了变更，修改了什么，修改避免了什么已知的错误状态，
     以及任何 KEEP 指令（什么效果好且必须在重新派生中保留）。
     在第一次 bad_spec 回环之前为空。 -->

## Design Notes

<!-- 如果方案直接明了，删除整个此部分。不要写"N/A"或"None"。 -->
<!-- 仅在不明显时提供设计理由和黄金示例。示例保持 5-10 行。 -->

DESIGN_RATIONALE_AND_EXAMPLES

## Verification

<!-- 如果没有适用的构建、测试或检查命令，删除整个此部分。不要写"N/A"或"None"。 -->
<!-- 代理如何确认自己的工作。优先使用 CLI 命令。当没有 CLI 检查适用时，说明要手动检查什么。 -->

**Commands:**
- `COMMAND` -- expected: SUCCESS_CRITERIA

**Manual checks (if no CLI):**
- WHAT_TO_INSPECT_AND_EXPECTED_STATE
