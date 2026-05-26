# 冲刺规划验证检查清单

## 核心验证

### 完整覆盖检查

- [ ] Epic 文件中找到的每个 Epic 都出现在 sprint-status.yaml 中
- [ ] Epic 文件中找到的每个故事都出现在 sprint-status.yaml 中
- [ ] 每个 Epic 都有对应的回顾条目
- [ ] sprint-status.yaml 中没有 Epic 文件中不存在的项目

### 解析验证

比对 Epic 文件与生成的 sprint-status.yaml：

```
Epic Files Contains:                Sprint Status Contains:
✓ Epic 1                            ✓ epic-1: [status]
  ✓ Story 1.1: User Auth              ✓ 1-1-user-auth: [status]
  ✓ Story 1.2: Account Mgmt           ✓ 1-2-account-mgmt: [status]
  ✓ Story 1.3: Plant Naming           ✓ 1-3-plant-naming: [status]
                                      ✓ epic-1-retrospective: [status]
✓ Epic 2                            ✓ epic-2: [status]
  ✓ Story 2.1: Personality Model      ✓ 2-1-personality-model: [status]
  ✓ Story 2.2: Chat Interface         ✓ 2-2-chat-interface: [status]
                                      ✓ epic-2-retrospective: [status]
```

### 最终检查

- [ ] Epic 总数匹配
- [ ] 故事总数匹配
- [ ] 所有项目按预期顺序排列（Epic、故事、回顾）
