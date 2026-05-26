# 故事 {{epic_num}}.{{story_num}}：{{story_title}}

Status: ready-for-dev
Track: backend
Type: {{story_type}}

## 故事

As a {{role}},
I want {{action}},
so that {{benefit}}.

## 故事类型参考

| 类型前缀 | 用途 | 粒度 | 示例 |
|-------------|---------|-------------|---------|
| `entity-` | 数据库表/ORM 模型 | 单表或相关组 | `story-1.1-entity-user.md` |
| `api-` | API 端点组 | 相关端点 | `story-1.2-api-auth.md` |
| `service-` | 业务逻辑服务 | 独立模块 | `story-1.3-service-permission.md` |
| `infra-` | 基础设施 | 缓存、队列、存储 | `story-1.4-infra-cache.md` |

## 技术范围

### 涉及的模块

- {{modules}}

### 数据库变更

{{database_changes}}

### API 端点

| 方法 | 路径 | 描述 |
|--------|------|-------------|
| {{method}} | {{path}} | {{description}} |

### 服务接口

{{service_interfaces}}

## 验收标准

1. **Given** {{precondition}}
   **When** {{action}}
   **Then** {{expected_outcome}}

## 依赖

### 前置故事

- {{prerequisite_stories}}

### 后续故事

- {{dependent_stories}}

### 跨轨道依赖

- 依赖此故事的前端故事：{{frontend_deps}}
- 依赖此故事的集成故事：{{integration_deps}}

## 任务 / 子任务

- [ ] 任务 1 (AC: #)
  - [ ] 子任务 1.1
- [ ] 任务 2 (AC: #)
  - [ ] 子任务 2.1

## 开发备注

- 相关架构模式和约束
- 涉及的源码树组件
- 测试标准摘要

### 测试要求

- 单元测试：{{unit_tests}}
- 集成测试：{{integration_tests}}

### 参考

- 引用所有技术细节的源路径和段落

## 开发 Agent 记录

### 使用的 Agent 模型

{{agent_model_name_version}}

### 调试日志引用

### 完成备注列表

### 文件列表
