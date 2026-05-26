# 同步冲刺状态

quick-dev 过程中更新 `sprint-status.yaml` 的共享子步骤。从任何路线（plan-code-review、one-shot、未来路线）调用，带有 `{target_status}` 参数。

## 前置条件

如果以下任何条件为真，跳过整个文件（返回调用者）：
- `{story_key}` 未设置
- `{sprint_status}` 在磁盘上不存在

## 指令

1. 加载完整的 `{sprint_status}` 文件。
2. 找到匹配 `{story_key}` 的 `development_status` 条目。如果未找到，向用户警告一次（`"{story_key} not found in sprint-status; skipping sprint sync"`）并返回调用者。
3. **幂等性检查。** 如果 `development_status[{story_key}]` 已处于 `{target_status}` 或更靠后的状态（`review` 比 `in-progress` 靠后；`done` 比两者都靠后），返回调用者——无需写入。绝不回退故事的状态。
4. 将 `development_status[{story_key}]` 设为 `{target_status}`。
5. **Epic 提升（仅当 `{target_status}` = `in-progress` 时）。** 从 `{story_key}` 的前导数字段派生父 Epic 键为 `epic-{N}`（如 `3-2-digest-delivery` → `epic-3`）。如果该条目存在且为 `backlog`，将其设为 `in-progress`。否则保持不变。当 `{target_status}` 不是 `in-progress` 时完全跳过此子步骤。
6. 刷新 `last_updated` 为当前日期。
7. 保存文件，保留所有注释和结构，包括 STATUS DEFINITIONS 和 WORKFLOW NOTES。
