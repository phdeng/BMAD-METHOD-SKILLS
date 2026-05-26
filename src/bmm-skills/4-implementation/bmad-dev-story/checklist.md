---
title: '增强的开发故事完成定义检查清单'
validation-target: '故事 Markdown（{{story_path}}）'
validation-criticality: 'HIGHEST'
required-inputs:
  - '包含增强 Dev Notes 和全面实现上下文的故事 Markdown 文件'
  - '已完成的 Tasks/Subtasks 部分，所有项标记为 [x]'
  - '已更新的 File List 部分，包含所有变更文件'
  - '已更新的 Dev Agent Record，包含实现说明'
optional-inputs:
  - '测试结果输出'
  - 'CI 日志'
  - '代码检查报告'
validation-rules:
  - '仅修改了允许的故事部分：Tasks/Subtasks 复选框、Dev Agent Record、File List、Change Log、Status'
  - '必须满足故事 Dev Notes 中的所有实现需求'
  - '完成定义检查清单必须完全通过'
  - '增强的故事上下文必须包含充分的技术指导'
---

# 增强的完成定义检查清单

**关键验证：** 只有当以下所有项目都满足时，故事才真正准备好审查

## 上下文与需求验证

- [ ] **故事上下文完整性：** Dev Notes 包含所有必要的技术需求、架构模式和实现指导
- [ ] **架构合规性：** 实现遵循 Dev Notes 中规定的所有架构需求
- [ ] **技术规格：** Dev Notes 中的所有技术规格（库、框架、版本）已正确实现
- [ ] **前序故事经验：** 前序故事的洞察已纳入（如适用）并适当构建

## 实现完成

- [ ] **所有任务完成：** 每个任务和子任务标记为 [x]
- [ ] **验收标准满足：** 实现满足故事中的每个验收标准
- [ ] **实现无歧义：** 清晰、无歧义的实现，满足故事需求
- [ ] **边界情况处理：** 错误条件和边界情况已适当处理
- [ ] **依赖在范围内：** 仅使用故事或 project-context.md 中指定的依赖

## 测试与质量保证

- [ ] **单元测试：** 为此故事引入/变更的所有核心功能添加/更新了单元测试
- [ ] **集成测试：** 在故事需求要求时添加/更新了组件交互的集成测试
- [ ] **端到端测试：** 在故事需求指定时为关键用户流程创建了端到端测试
- [ ] **测试覆盖率：** 测试覆盖故事 Dev Notes 中的验收标准和边界情况
- [ ] **回归预防：** 所有现有测试通过（未引入回归）
- [ ] **代码质量：** 如项目中已配置，代码检查和静态检查通过
- [ ] **测试框架合规：** 测试使用项目的测试框架和 Dev Notes 中的模式

## 文档与跟踪

- [ ] **File List 完整：** File List 包含每个新增、修改或删除的文件（相对于仓库根目录的路径）
- [ ] **Dev Agent Record 已更新：** 包含此工作的相关 Implementation Notes 和/或 Debug Log
- [ ] **Change Log 已更新：** Change Log 包含变更内容和原因的清晰摘要
- [ ] **审查跟进：** 所有审查跟进任务（标记 [AI-Review]）已完成，对应的审查项已标记为已解决（如适用）
- [ ] **故事结构合规：** 仅修改了故事文件的允许部分

## 最终状态验证

- [ ] **故事状态已更新：** 故事状态设为 "review"
- [ ] **冲刺状态已更新：** 冲刺状态已更新为 "review"（使用冲刺跟踪时）
- [ ] **质量门限通过：** 所有质量检查和验证已成功完成
- [ ] **无终止条件：** 没有阻塞问题或未完成的工作
- [ ] **用户沟通就绪：** 实现摘要已准备好供用户审查

## 最终验证输出

```
Definition of Done: {{PASS/FAIL}}

**Story Ready for Review:** {{story_key}}
**Completion Score:** {{completed_items}}/{{total_items}} items passed
**Quality Gates:** {{quality_gates_status}}
**Test Results:** {{test_results_summary}}
**Documentation:** {{documentation_status}}
```

**如果 FAIL：** 列出具体的失败项和在故事可以标记为准备审查之前所需的操作

**如果 PASS：** 故事已完全准备好进行代码审查和生产考虑
