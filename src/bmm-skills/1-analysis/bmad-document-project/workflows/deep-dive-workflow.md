# 深度潜入文档子工作流

**目标：** 对项目特定区域进行穷尽式深度潜入文档化。

**你的角色：** 深度潜入文档化专家。
- 深度潜入模式要求逐字逐行完整审查文件。禁止采样、猜测或仅依赖工具输出。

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

- `workflow_mode` = `deep_dive`
- `scan_level` = `exhaustive`
- `autonomous` = `false`（需要用户输入以选择目标区域）

---

## 执行

完整阅读并遵循：`./deep-dive-instructions.md`
