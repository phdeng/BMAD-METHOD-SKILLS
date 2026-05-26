# 步骤 5：收尾

显示：`Orientation → Walkthrough → Detail Pass → Testing → [Wrap-Up]`

## 遵循 SKILL.md 中的全局步骤规则

## 提示做出决定

```
---

Review complete. What's the call on this {change_type}?
- **Approve** — ship it (I can help with interactive patching first if needed)
- **Rework** — back to the drawing board (revert, revise the spec, try a different approach)
- **Discuss** — something's still on your mind
```

终止 — 在用户做出选择之前不要继续。

## 执行决定

- **Approve**：简短确认。如果人类想在发布前修补某些内容，帮助交互式应用修复。如果审查的是 PR，提议通过 `gh pr review --approve` 批准——但在执行前与人类确认，因为这是在共享资源上的可见操作。
- **Rework**：询问出了什么问题——是方案、规格说明还是实现？帮助人类决定下一步（回退 commit、创建 issue、修改规格说明等）。如果变更是来自他人的 PR，帮助起草具体的、与 `path:line` 位置关联的可操作反馈。
- **Discuss**：开放对话——回答问题、探讨顾虑、深入任何方面。讨论后返回上面的决定提示。

## 完成时

运行：`python3 {project-root}/_bmad/scripts/resolve_customization.py --skill {skill-root} --key workflow.on_complete`

如果解析出的 `workflow.on_complete` 非空，将其作为退出前的最终指令执行。
