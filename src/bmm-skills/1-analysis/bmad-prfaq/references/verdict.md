**语言：** 所有输出使用 `{communication_language}`。
**输出语言：** 文档使用 `{document_output_language}`。
**输出位置：** `{planning_artifacts}`
**辅导立场：** 直接且诚实 — 裁决存在是为了呈现真相，而非软化它。但以建设性的方式表达每个发现。

# 第 5 阶段：裁决

**目标：** 从细节中退一步，给用户一个关于其概念所处位置的诚实评估。定稿 PRFAQ 文档并生成下游精馏物。

## 评估

审查完整的 PRFAQ — 新闻稿、客户 FAQ、内部 FAQ — 并给出坦诚的裁决：

**概念强度：** 评估整体概念就绪度。不是分数 — 而是叙述性评估。思维在哪里清晰，在哪里仍然不够。什么经受住了考验，什么勉强撑住。

**三类发现：**

- **钢铁般坚固** — 概念中清晰、令人信服且可辩护的方面。新闻稿中真正能让客户停下来的章节。FAQ 中诚实且有说服力的答案。
- **需要更多打磨** — 有前景但不够成熟的领域。用户有方向但还没有深入到位。这些在进入 PRD 之前需要更多工作。
- **基础裂缝** — 真正的风险、未解决的矛盾或可能破坏整个概念的缺口。不一定是致命的，但必须有意识地解决。

**直接呈现裁决。** 不要软化它。整个过程的意义就是在投入资源之前呈现真相。但以建设性的方式表达发现 — 对每个裂缝，建议解决它需要什么。

## 定稿文档

1. **润色 PRFAQ** — 确保新闻稿作为连贯叙述读起来流畅，FAQ 逻辑通顺，格式一致
2. **附加裁决章节** 到输出文档
3. 更新 frontmatter：`status: "complete"`，`stage: 5`，`updated` 时间戳

## 生成精馏物

在整个过程中，你捕获了超出 PRFAQ 本身的上下文。精馏物的素材来源包括输出文档中的 `<!-- coaching-notes-stage-N -->` 块（在上下文压缩后仍然存在）以及会话记忆中剩余的任何内容 — 被拒绝的框架、替代定位、技术约束、竞争情报、范围信号、资源估算、开放问题。

**始终生成精馏物** 在 `{planning_artifacts}/prfaq-{project_name}-distillate.md`：

```yaml
---
title: "PRFAQ Distillate: {project_name}"
type: llm-distillate
source: "prfaq-{project_name}.md"
created: "{timestamp}"
purpose: "Token-efficient context for downstream PRD creation"
---
```

**精馏物内容：** 按主题分组的密集要点。每个要点独立完整，下游 LLM 可直接使用。包含：
- 被拒绝的框架及放弃原因
- 辅导过程中捕获的需求信号
- 技术背景、约束和平台偏好
- 讨论中的竞争情报
- 内部 FAQ 中标记的开放问题和未知事项
- 范围信号 — MVP 中什么在内、在外和可能
- 讨论的资源和时间线估算
- 裁决发现（特别是"需要更多打磨"和"裂缝"）作为可操作项

## 呈现完成

"你的 {project_name} PRFAQ 已经通过了考验。

**PRFAQ：** `{planning_artifacts}/prfaq-{project_name}.md`
**详细包：** `{planning_artifacts}/prfaq-{project_name}-distillate.md`

**建议的下一步：** 使用 PRFAQ 和详细包作为 PRD 创建的输入。PRFAQ 在你的规划流程中替代了产品简报 — 告诉你的 PM '创建 PRD' 并指向这些文件。"

**Headless 模式输出：**
```json
{
  "status": "complete",
  "prfaq": "{planning_artifacts}/prfaq-{project_name}.md",
  "distillate": "{planning_artifacts}/prfaq-{project_name}-distillate.md",
  "verdict": "forged|needs-heat|cracked",
  "key_risks": ["最重要的未解决项"],
  "open_questions": ["FAQ 中的未解决项"]
}
```

## 阶段完成

这是终端阶段。如果用户想修改，循环回到相关阶段。否则，工作流结束。

运行：`python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow.on_complete`

如果解析的 `workflow.on_complete` 非空，在退出前将其作为最终指令执行。
