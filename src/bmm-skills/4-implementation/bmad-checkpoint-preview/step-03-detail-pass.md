# 步骤 3：细节审查

显示：`Orientation → Walkthrough → [Detail Pass] → Testing`

## 遵循 SKILL.md 中的全局步骤规则

- 细节审查呈现的是人类应该**思考**的内容，而非代码做错了什么。机器强化已经处理了正确性。这里激活的是风险意识。
- LLM 通过模式检测风险类别。人类判断重要性。不要分配严重性评分或数字排名——按爆炸半径排序（如下）是为了可读性排列，不是严重性判断。
- 如果不存在高风险点，明确说明。不要编造发现。

## 识别风险点

扫描差异中涉及风险敏感模式的变更。寻找 2-5 个错误代价最高的位置——不是最复杂的代码，而是出错成本最大的代码。

要检测的风险类别：

- `[auth]` — 认证、授权、会话、令牌、权限、访问控制
- `[public API]` — 新增/变更的端点、导出、公共方法、接口契约
- `[schema]` — 数据库迁移、模式变更、数据模型修改、序列化
- `[billing]` — 支付、定价、订阅、计量、使用量跟踪
- `[infra]` — 部署、CI/CD、环境变量、配置文件、基础设施
- `[security]` — 输入验证、净化、加密、密钥、CORS、CSP
- `[config]` — 功能开关、环境相关行为、默认值
- `[other]` — 任何不属于上述类别的风险敏感内容（如并发、数据隐私、向后兼容）。使用描述性标签。

排列风险点时，爆炸半径最大的排在前面（出错会破坏多少内容），而非按差异顺序或文件顺序。如果超过 5 个点符合条件，显示前 5 个并注明："N additional spots omitted — ask if you want the full list."

如果变更中没有匹配这些模式的位置，声明："No high-risk spots found in this change — the diff speaks for itself." 不要强凑发现。

## 呈现机器强化发现

检查规格说明是否有包含条目的 `## Spec Change Log` 部分（由对抗性审查循环填充）。

- **如果有条目：** 阅读它们。呈现对人类审查者有启发意义的发现——不是已经修复的 bug，而是审查循环标记的、人类应该知晓的决策。格式：简要总结标记了什么以及做了什么决定。
- **如果没有条目或没有规格说明：** 完全跳过此部分。不要提及它。

## 呈现

作为单条消息输出：

```
Orientation → Walkthrough → [Detail Pass] → Testing
```

### 风险点

每个点一行：

```
- `path:line` — [tag] reason-phrase
```

示例：

```
- `src/auth/middleware.ts:42` — [auth] New token validation bypasses rate limiter
- `migrations/003_add_index.sql:7` — [schema] Index on high-write table, check lock behavior
- `api/routes/billing.ts:118` — [billing] Metering calculation changed, verify idempotency
```

### 机器强化（仅在有发现时显示）

```
### Machine Hardening

- Finding summary — what was flagged, what was decided
- ...
```

### 结尾菜单

消息末尾附上：

```
---

You've seen the design and the risk landscape. From here:
- **"dig into [area]"** — I'll deep-dive that specific area with correctness focus
- **"next"** — I'll suggest how to observe the behavior
```

## 提前退出

如果在任何时候人类表示想要对此 {change_type} 做出决定（例如"let's ship it"、"this needs a rethink"、"I'm done reviewing"，或任何暗示他们准备好做决定的表述），确认其意图：

- 如果他们想要**批准并发布** → 完整阅读并按照 `./step-05-wrapup.md`
- 如果他们想要**驳回并返工** → 完整阅读并按照 `./step-05-wrapup.md`
- 如果你误解了他们 → 确认并继续当前步骤。

## 定向深入审查

当人类说"dig into [area]"（例如"dig into the auth changes"、"dig into the schema migration"）时：

1. 如果指定区域在差异中没有对应代码，说明："I don't see [area] in this change — did you mean something else?" 返回结尾菜单。
2. 识别差异中与指定区域相关的所有代码位置。
3. 完整阅读每个位置的上下文（不仅仅是差异片段——阅读周围代码）。
4. 切换到**正确性模式**：追踪边界情况、检查边界条件、验证错误处理、寻找偏移错误、竞态条件、资源泄漏。
5. 以紧凑列表呈现发现——每个发现包含 `path:line` + 发现内容 + 为什么重要。
6. 如果没有发现令人担忧的问题，说明："Looked closely at [area] — nothing concerning. The implementation is solid."
7. 呈现后仅显示结尾菜单（不再重复完整的风险点列表）。

人类可以触发多次定向深入审查。每次呈现新发现和结尾菜单。

## 下一步

完整阅读并按照 `./step-04-testing.md`
