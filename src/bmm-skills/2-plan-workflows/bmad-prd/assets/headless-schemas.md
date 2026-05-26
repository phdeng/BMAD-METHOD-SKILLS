# 无头模式 JSON 模式

每次无头运行都以以下格式之一的负载结束。未生成的产物省略对应字段。

## 通用字段

- `status` — `"complete"`、`"blocked"` 或 `"partial"`
- `intent` — `"create"`、`"update"` 或 `"validate"`（与检测到的意图匹配）
- `reason` — `status` 为 `"blocked"` 时必需；一句话解释
- `assumptions` — 未经输入直接确认的推断值数组
- `open_questions` — 在产物被视为最终之前需要人工决策的事项数组

## Create

```json
{
  "status": "complete",
  "intent": "create",
  "prd": "{doc_workspace}/prd.md",
  "addendum": "{doc_workspace}/addendum.md",
  "decision_log": "{doc_workspace}/.decision-log.md",
  "open_questions": [],
  "assumptions": [],
  "external_handoffs": [
    {"directive": "Confluence upload", "tool": "corp:confluence_upload", "url": "https://confluence.corp/PROD/123", "status": "ok"}
  ]
}
```

## Update

```json
{
  "status": "complete",
  "intent": "update",
  "prd": "{doc_workspace}/prd.md",
  "decision_log": "{doc_workspace}/.decision-log.md",
  "changes_summary": "1-3 sentences describing what changed and why",
  "conflicts_with_prior_decisions": [],
  "open_questions": [],
  "external_handoffs": [
    {"directive": "Confluence upload", "tool": "corp:confluence_upload", "url": "https://confluence.corp/PROD/123", "status": "ok"}
  ]
}
```

## Validate

```json
{
  "status": "complete",
  "intent": "validate",
  "validation_report": "{doc_workspace}/validation-report.md",
  "findings_summary": {
    "critical": 0,
    "high": 0,
    "medium": 0,
    "low": 0
  },
  "offer_to_update": true
}
```

`validation_report` 始终为验证意图写入——此处的路径是必需的，不是可选的。

## Blocked

```json
{
  "status": "blocked",
  "intent": "update",
  "reason": "Change signal ambiguous — could be a scope expansion or a clarification; no inferred direction"
}
```

始终包含意图（不确定时取最佳猜测）和一句话的 `reason`。
