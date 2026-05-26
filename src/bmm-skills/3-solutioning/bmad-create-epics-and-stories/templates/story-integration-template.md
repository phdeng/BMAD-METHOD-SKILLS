# 故事 {{epic_num}}.{{story_num}}：{{story_title}}

Status: ready-for-dev
Track: integration
Type: {{story_type}}

## 故事

As a {{role}},
I want {{action}},
so that {{benefit}}.

## 故事类型参考

| 类型前缀 | 用途 | 粒度 | 示例 |
|-------------|---------|-------------|---------|
| `flow-` | 业务流程 E2E | 完整的用户操作 | `story-1.1-flow-login.md` |
| `test-` | 集成测试场景 | E2E 测试用例 | `story-1.2-test-e2e-auth.md` |

## 集成范围

### 业务流程

{{process_flow}}

## 依赖的故事

### 必需的后端故事（必须先完成）

| 故事 | 状态 | 描述 |
|-------|--------|-------------|
| {{backend_story}} | {{status}} | {{description}} |

### 必需的前端故事（必须先完成）

| 故事 | 状态 | 描述 |
|-------|--------|-------------|
| {{frontend_story}} | {{status}} | {{description}} |

## 集成场景

### 场景 1：主流程

{{main_flow_steps}}

### 场景 2：异常流程

{{exception_flow_steps}}

## 验收标准

1. **Given** {{precondition}}
   **When** {{action}}
   **Then** {{expected_outcome}}

## 测试数据

### 准备

{{test_data_prep}}

### 清理策略

{{cleanup_strategy}}

## 集成检查清单

### 接口集成
- [ ] 请求/响应格式正确
- [ ] 错误码正确处理
- [ ] 认证流程已验证

### 数据集成
- [ ] 类型匹配已验证
- [ ] 空值处理正确
- [ ] 分页功能正常

### 状态集成
- [ ] 加载状态正确
- [ ] 错误状态已处理
- [ ] 刷新/重试功能正常

## 任务 / 子任务

- [ ] 任务 1 (AC: #)
  - [ ] 子任务 1.1
- [ ] 任务 2 (AC: #)
  - [ ] 子任务 2.1

## 问题记录

| # | 描述 | 严重程度 | 状态 | 解决方案 |
|---|-------------|----------|--------|------------|

## 开发 Agent 记录

### 使用的 Agent 模型

{{agent_model_name_version}}

### 调试日志引用

### 完成备注列表

### 文件列表
