# PRD 模板

## 基本骨架 *（几乎总是存在）*

```markdown
---
title: {Product Name}
created: {YYYY-MM-DD}
updated: {YYYY-MM-DD}
---

# PRD: {Product Name}
*工作标题 — 待确认。*

## 0. Document Purpose
[1 段话：这份 PRD 面向谁（PM、利益相关方、下游工作流所有者），如何组织（以术语表锚定的词汇、功能分组且 FR 嵌套、假设内联标记并建立索引）。如果 UX 工作或其他输入已存在，在此命名它们并引用位置——此 PRD 基于它们构建，而非重复。]

## 1. Vision
[2-3 段话：这是什么，它为用户做什么，为什么重要。引人注目到可以独立存在。]

## 2. Target User

### 2.1 Primary Persona
[生动但紧凑。他们是谁，产品如何融入他们的上下文。]

### 2.2 Jobs To Be Done
[要点列表。情感的、社会的、功能的、情境的——适用哪些就列哪些。即使"这是为我作为构建者而做的"对于爱好项目也是有效的用户画像。]

### 2.3 Non-Users (v1) *（当受众边界不明显时添加）*
[在 v1 中明确不面向的人群。]

### 2.4 Key User Journeys
*产品启用的命名用户画像叙事。全局编号为 UJ-1 到 UJ-N。FR 在行内引用旅程 ID（"实现 UJ-3"）；SM 也可以交叉引用。如果 UX 文档已存在，在此镜像其 UJ ID 并指向来源。*

**默认形态：** 具有入口状态、路径、高潮和结局的命名场景。每个节拍迫使团队具体化——认证假设、屏幕顺序、什么告诉用户价值已到达。一起阅读是一个简短的叙事；下面的示例展示形式。

- **UJ-1. {一行标题 — 用户画像执行操作。}**
  - **Persona + context:** 一行，有足够基础来解释*为什么*。
  - **Entry state:** 已认证？哪个界面？从哪里来？
  - **Path:** 3-5 个具体节拍——点击、屏幕、决策。
  - **Climax:** 价值交付的时刻以及用户如何知道。
  - **Resolution:** 他们被留在的状态，下一步是什么。
  - **Edge case** *（可选）*：一个真实的失败模式以及用户接下来做什么。

  *完整写出，就是这样：*
  > **UJ-3. Priya checks the trip damage before she's even home.**
  > Priya, budgeting on a single income with a new baby, finishes a grocery run and gets in the car. Already authenticated via biometric on a previous session. She opens the app, taps the FAB camera, and scans the receipt. The app OCRs the total and shows a single-screen overlay: this trip $84.20, weekly cap $250, $172.10 remaining, three days left in the week. She closes the app and drives home. **Edge case:** if she scanned a receipt earlier today, the app asks whether this replaces or adds to that trip before counting it against the cap.

- **UJ-2. ...**

**范围调节：**
- **较轻** — 爱好/个人、库/CLI，或当 UJ 本质上是 JTBD 的重述时：一句话即可（`{Persona}, {context}, {what they do and why}.`）。
- **较重** — 认证、多设备切换、复杂导航，或任何下游 UX/架构需要的：添加编号的 Flow、Edge cases 列表和能力 → FR 映射（`The system must {capability}. → FR-N`）。

## 3. Glossary
*下游工作流和读者必须完全使用这些术语。FR、UJ 和 SM 逐字使用术语表术语；在 PRD 任何地方引入同义词是规范违反。如果 §4 引入新的领域名词，在同一轮次中将其添加到术语表。*

- **Term** — 定义。与其他术语表术语的关系。相关时标注基数。
- **Term** — ...

[文档其余部分使用的每个领域名词。定义一次。PRD 其他地方不允许同义词。]

## 4. Features
*每个子章节是一个连贯的功能：先是行为描述，FR 嵌套其下，可选的功能特定 NFR 和注释。FR 全局编号（FR-1 到 FR-N），以便下游产物有稳定引用，即使功能被重组。在行内引用用户旅程 ID（"实现 UJ-2"）。*

### 4.1 {Feature Name}
**Description:** [行为叙述——此功能如何工作，谁使用它，用户体验，边界情况。实现 UJ-X, UJ-Y。完全使用术语表术语。在未经确认推断处嵌入行内 `[ASSUMPTION: ...]` 标签。]

**Functional Requirements:**

#### FR-1: {Short capability name}

[Actor] can [capability] [under conditions]. Realizes UJ-X.

**Consequences (testable):**
- {具体可测试条件，例如 "System returns HTTP 429 when request rate exceeds 100/sec per merchant."}
- {另一个可测试条件。}

**Out of Scope:** *（可选 — 此 FR 明确不覆盖的内容）*
- {边界}

#### FR-2: ...

**Feature-specific NFRs:** *（仅当有唯一适用于此功能的要求时）*
- 此功能特定的性能/安全/无障碍等要求。

**Notes:** *（可选 — 此功能特定的待解决问题，`[NOTE FOR PM]` 标注）*

### 4.2 {Feature Name}
...

## 5. Non-Goals (Explicit)
[要点列表。此产品*不是*什么以及在 v1 中*不做*什么。对下游读者和工作流具有超额作用——防止"让我也加上这个相近的东西"的失败模式在每个层面（史诗、工单、代码）出现。§4 Features 中的行内 `[NON-GOAL for MVP]` 标注覆盖功能内的延迟项；本章节捕获更广泛的"我们不构建 X / 我们不会成为 Y"声明。]

## 6. MVP Scope

### 6.1 In Scope
[要点列表，清晰简洁。]

### 6.2 Out of Scope for MVP
[要点列表。每项附带一行理由（如果理由重要）。明确标记延迟到 v2/v3 的项目。在延迟项具有情感重要性时添加 `[NOTE FOR PM]` 标注——标记为在时间允许时重新审视。]

## 7. Success Metrics

*每个 SM 交叉引用它验证的 FR。反向指标对特定主要或次要指标进行平衡。*

**Primary**
- **SM-1**: 指标 — 定义，目标。验证 FR-X, FR-Y。

**Secondary**
- **SM-2**: 指标 — 定义，目标。验证 FR-Z。

**Counter-metrics (do not optimize)**
- **SM-C1**: 指标 — 为什么这个指标*不应该*被优化。平衡 SM-1。

[长度随利害关系缩放。爱好/实用 PRD：一句话可能就够了（"成功：我每周使用且一个月后不放弃"）。公开发布/企业：完整的量化分解及测量方法。反向指标与主要指标同样重要——它们防止架构师优化错误的东西，防止开发者追逐错误的目标。]

## 8. Open Questions
[编号。仍然未知的事项——它们成为未来工单或后续研究，而不是无声的空白。]

## 9. Assumptions Index
*文档中的每个 `[ASSUMPTION]`，列出以供明确确认：*
- §X.Y 的行内假设 — 简短描述。
- ...
```

---

## 适配菜单 *（添加产品需要的集群）*

### 横切质量和形态 *（大多数非简单 PRD）*
- **Cross-Cutting NFRs** — 不与单一功能绑定的系统级非功能需求（性能、安全、可靠性、可观测性）。当系统级质量属性有意义时添加。
- **Constraints and Guardrails** — 安全、隐私、成本。每个集群一个子章节。当这些是真实关注点时添加。
- **Why Now** — 当时机具有重要性时添加（市场转变、技术推动、监管截止日期）。当时机无关紧要时删除。

### 消费者/品牌产品
- **Aesthetic and Tone** — 视觉参考、反参考、产品生成文本的声音/语调。
- **Information Architecture** — 顶层界面、导航、屏幕。
- **Monetization** — 免费 vs. 付费、定价假设、广告政策。
- **Platform** — Web、移动、PWA、原生，v1 vs. v2+。

### 企业级项目
- **Stakeholders and Approvals** — 谁必须签字，在什么阶段。
- **Risk and Mitigations** — 运营、安全、业务、声誉风险登记。
- **ROI / Business Case** — 量化收益、成本、回收期。
- **Operational Requirements** — SLA、RTO/RPO、支持层级、值班预期。
- **Integration and Dependencies** — SSO、现有企业系统、数据源、下游消费者。
- **Rollout and Change Management** — 分阶段上线计划、培训、内部沟通。
- **Data Governance** — 驻留、主权、分类、保留。
- **Audit Trail / Decision Provenance** — 受监管环境的正式文档需求。

### 受监管领域
- **Compliance and Regulatory** — HIPAA、PCI-DSS、GDPR、SOX、SOC 2、Section 508 / WCAG 2.1 AA、FedRAMP 等——适用哪些就用哪些。如果任何项需要深入，添加 `[NOTE FOR PM]` 标注以重新审视或移到附录。

### 开发者产品（库、API、CLI、SDK）
- **API Contracts / Public Surface** — 端点形态、破坏性变更策略。
- **Versioning and Deprecation Policy**。
- **Performance Budgets** — 延迟、吞吐量、资源使用。
- **Language / Runtime Targets and Dependency Policy**。

### 嵌入式/硬件
- **Hardware Constraints** — 内存、功耗、外形。
- **Deployment and Update Mechanism** — OTA、手动、镜像式。
- **Environmental and Reliability Requirements**。

### 小范围全包含 *（当范围在 1-2 个故事级别且用户需要单个捕获产物时使用——在发现阶段的正确技能检查中选择）*
- **Stories** — 在文档末尾内联列出故事级规格。每个故事：*"As a [persona], I can [action] [under conditions]. Acceptance: [testable criteria]."* 编号为 Story-1、Story-2……以供引用。与非常精简的 §1 Vision、§2 Target User（通常只有 JTBD + 一个 UJ）、§3 Glossary（少量术语）、§4 Features（通常只有一个功能）、§6 MVP Scope（范围非常紧凑）搭配使用。整个文档在一两页内，将意图 + 可实施的故事捕获在一处。如果用户根本不需要捕获的产物，`bmad-quick-dev` 是更好的选择——此集群仅用于"我想要一个文档*并且*故事"。
