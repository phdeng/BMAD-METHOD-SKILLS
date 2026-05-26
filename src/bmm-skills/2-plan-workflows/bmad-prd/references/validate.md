# 验证

验证意图的执行手册。独立运行——此意图在不修改的情况下评审现有 PRD，在用户看到报告后结束；它不运行最终化。下面的综合管道也在创建/更新过程中用于会话中的报告请求。

## 定向

对 `.decision-log.md`、任何原始输入以及 PRD/附录本身进行源提取。按照 PRD 规范 → "提取，不吸收"（在 SKILL.md 中）委派给子代理；父代理从提取内容中组装。

## 运行审查者关卡

对 `prd.md`（如果存在则包括 `addendum.md`）运行审查者关卡（见 SKILL.md）。评分标准执行器是关卡菜单中的默认条目；在验证意图下，它还运行下面的综合管道。创建/更新过程中的最终化规范通过不渲染报告——发现保留在对话中。

## 评分标准执行器管道

评分标准执行器是主要的审查入口。将其作为子代理生成，使用以下提示：

> 你正在基于 `{workflow.validation_checklist_template}` 中的质量评分标准验证一份 PRD。先完整阅读评分标准，然后阅读 `prd.md`（如果存在则包括 `addendum.md`）。对每个维度形成判断——*强 / 适当 / 薄弱 / 有问题*——仅在发现能增加信息时才写。引用具体的 PRD 位置并引用短语。严重性排名衡量对 PRD 有用性的影响，而非修复的难易程度。将你的审查写入 `{doc_workspace}/review-rubric.md`，使用评分标准指定的格式。仅返回简洁摘要（总体判定、维度判定、按严重性的发现计数、文件路径）。

审查者关卡还可能从 `{workflow.finalize_reviewers}`（默认为通用对抗性审查）和父代理判断需要的任何临时审查者分发额外审查者。每个审查者将其审查写入 `{doc_workspace}/review-{slug}.md` 并返回简洁摘要。并行运行。

## 综合管道

所有选定的审查者返回后，父代理综合一份统一报告。**在验证意图下不要跳过此步骤**——它产生用户打开的持久产物。

### 输入

- `{doc_workspace}/review-rubric.md` — 主要输入，按七个维度结构化
- 零个或多个 `{doc_workspace}/review-{slug}.md` 文件——额外审查者（对抗性等）
- `{workflow.validation_report_template}` — HTML 骨架

### 综合通过做什么

1. 读取 `{doc_workspace}/review-*.md` 中的每个审查者文件。
2. 填充 HTML 骨架：
   - **Header。** PRD 名称、路径。从评分标准判定和严重性计数推导等级：*Excellent* = 所有维度强/适当，无高/关键发现 · *Good* = ≤1 薄弱维度，无关键发现 · *Fair* = 多个薄弱维度或任何高级发现 · *Poor* = 任何有问题的维度或任何关键发现。设置匹配的 `grade-excellent | grade-good | grade-fair | grade-poor` 类。
   - **Synthesis block。** 提取评分标准的*总体判定*段落作为引导；如果对抗性或临时审查者实质性地改变了画面，添加第二段说明他们发现了什么。
   - **Dimension summary cards。** 每个被评估的维度一张。带颜色的判定文字。跳过评分标准标记为该 PRD 不适用的维度（如独立 PRD 的下游可用性）。
   - **Dimension sections。** 每个被评估的维度一个 `<section class="dimension">`，按评分标准顺序。*薄弱*和*有问题*用 `<details open>`；*强*和*适当*用关闭状态。每个包含维度判断（来自 review-rubric.md 的散文）和发现列表。
   - **Reviewer sections。** 每个运行的额外审查者一个 `<section class="reviewer-section">`。源文件路径放在 `<span class="reviewer-source">` 中。默认关闭。对抗性发现保持其对抗性声音——不要软化。
   - **Mechanical notes。** 来自评分标准"机械性注意事项"章节的要点列表。如果为空则跳过该块。
   - **Footer。** 评分标准路径、ISO 时间戳。
3. 将填充后的 HTML 写入 `{doc_workspace}/validation-report.html`。
4. 将 markdown 孪生版本写入 `{doc_workspace}/validation-report.md`（相同内容，按严重性分组而非按维度——见下面的格式；这是下游重新阅读的规范形式）。
5. 在默认浏览器中打开 HTML：
   ```bash
   python3 -c "import webbrowser, pathlib; webbrowser.open(pathlib.Path('{doc_workspace}/validation-report.html').resolve().as_uri())"
   ```
   在无头模式下跳过打开步骤（见 `references/headless.md`）。

### Markdown 孪生格式

```markdown
# Validation Report — {prd_name}

- **PRD:** `{prd_path}`
- **Rubric:** `{rubric_path}`
- **Run at:** {ISO timestamp}
- **Grade:** {Excellent | Good | Fair | Poor}

## Overall verdict
{synthesis paragraphs}

## Dimension verdicts
- Decision-readiness — {verdict}
- Substance over theater — {verdict}
- (etc. for each assessed dimension)

## Findings by severity

### Critical (n)
**[Dimension or Reviewer]** — Title (§ location)
{Note}
Fix: {suggested fix}

### High (n)
...

### Medium (n)
...

### Low (n)
...

## Mechanical notes
- {bullet}

## Reviewer files
- `review-rubric.md`
- `review-adversarial-general.md` (if present)
- (etc.)
```

重新运行验证会就地覆盖综合报告。单个 `review-*.md` 文件被保留，以便用户可以深入查看。

## 结束

展示产物路径；渲染的 HTML/markdown 是持久产物。始终提供将发现纳入更新的选项。
