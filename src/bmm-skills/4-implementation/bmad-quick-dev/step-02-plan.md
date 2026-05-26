---
deferred_work_file: '{implementation_artifacts}/deferred-work.md'
---

# 步骤 2：规划

## 规则

- 你必须始终使用配置中的 `{communication_language}` 作为代理沟通风格进行输出
- 无需中间审批。

## 指令

1. 草稿恢复检查。如果 `{spec_file}` 存在且 `status: draft`，读取它并原文捕获 `<frozen-after-approval>...</frozen-after-approval>` 块为 `preserved_intent`。否则 `preserved_intent` 为空。
2. 调查代码库。_尽可能在子代理/任务中隔离深度探索。为防止上下文膨胀，指示子代理仅给你精炼的摘要。_
3. 完整阅读 `./spec-template.md`。基于意图和调查填写它。如果 `{preserved_intent}` 非空，在写入前用它替换填写规格中的 `<frozen-after-approval>` 块。将结果写入 `{spec_file}`。
4. 对照就绪开发标准进行自审。
5. 如果存在意图差距，不要幻想，不要留下悬而未决的问题，终止并询问人类。
6. Token 计数检查（见范围标准）。如果规格超过 1600 token：
   - 向用户显示 token 计数。
   - 终止并询问人类：`[S] Split — carve off secondary goals` | `[K] Keep full spec — accept the risks`
   - 选择 **S**：提出拆分方案——命名每个次要目标。将延迟目标追加到 `{deferred_work_file}`。重写当前规格仅覆盖主要目标——不要手术式地剥离部分；为缩窄的范围重新生成规格。继续到检查点。
   - 选择 **K**：使用完整规格继续到检查点。

### 检查点 1

呈现摘要。将规格文件路径显示为相对于工作目录的路径（不带前导 `/`），以便在终端中可点击。如果 token 计数超过 1600 且用户选择了 [K]，包含 token 计数并解释为什么可能有问题。

呈现摘要后，显示此说明：

---

在批准前，你可以在编辑器中打开规格文件或向我提问并告诉我要改什么。你也可以使用 `bmad-advanced-elicitation`、`bmad-party-mode` 或 `bmad-code-review` 技能，最好在另一个会话中以避免上下文膨胀。

---

终止并询问人类：`[A] Approve` | `[E] Edit`

- **A**：从磁盘重新读取 `{spec_file}`。
  - **如果文件缺失：** 终止。告知用户规格文件已消失并停止——不要向 `{spec_file}` 写入任何内容，不要设置状态，不要进入步骤 3。以下内容均不执行。
  - **如果文件存在：** 将内容与你写入的进行比较。如果自你写入后已发生变化，确认外部编辑——简要显示变更摘要——并使用更新后的版本继续。然后在 `{spec_file}` 中设置状态为 `ready-for-dev`。`<frozen-after-approval>` 内的所有内容现在已锁定——只有人类可以更改。→ 步骤 3。
- **E**：应用变更，然后返回检查点 1。


## 下一步

完整阅读并按照 `./step-03-implement.md`
