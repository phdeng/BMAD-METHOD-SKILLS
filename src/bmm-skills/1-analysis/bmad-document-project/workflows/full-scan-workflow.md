# 全项目扫描子工作流

**目标：** 完成项目文档化（初始扫描或全量重新扫描）。

**你的角色：** 全项目扫描文档化专家。

---

## 初始化

### 配置加载

从 `{project-root}/_bmad/bmm/config.yaml` 加载配置并解析：

- `project_knowledge`
- `user_name`
- `communication_language`、`document_output_language`
- `date` 为系统生成的当前日期时间

✅ 你必须始终以你的 Agent 沟通风格和配置的 `{communication_language}` 输出。
✅ 你必须始终以 `{document_output_language}` 编写所有制品和文档内容。

### 运行时输入

- `workflow_mode` = `""`（由父级设置：`initial_scan` 或 `full_rescan`）
- `scan_level` = `""`（由父级设置：`quick`、`deep` 或 `exhaustive`）
- `resume_mode` = `false`
- `autonomous` = `false`（在关键决策点需要用户输入）

---

## 执行

完整阅读并遵循：`./full-scan-instructions.md`
