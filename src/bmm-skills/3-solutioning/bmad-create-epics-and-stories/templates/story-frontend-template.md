# 故事 {{epic_num}}.{{story_num}}：{{story_title}}

Status: ready-for-dev
Track: frontend
Type: {{story_type}}

## 故事

As a {{role}},
I want {{action}},
so that {{benefit}}.

## 故事类型参考

| 类型前缀 | 用途 | 粒度 | 示例 |
|-------------|---------|-------------|---------|
| `page-` | 完整页面 | 一个路由 = 一个页面 | `story-1.1-page-login.md` |
| `component-` | 可复用 UI 组件 | 复杂组件 | `story-1.2-component-editor.md` |
| `feature-` | 跨页面功能 | 路由守卫、全局状态 | `story-1.3-feature-auth-guard.md` |
| `style-` | 样式/主题 | 主题切换、样式系统 | `story-1.4-style-dark-mode.md` |

## UI 设计

### 设计参考

- {{design_refs}}

### 页面功能

{{page_functions}}

### 布局

{{layout_description}}

### 样式规格

{{style_specs}}

## 数据规格

### 数据来源

{{data_source}}

### 依赖的 API

| API 路径 | 方法 | 用途 | 后端故事 |
|----------|--------|---------|---------------|
| {{api_path}} | {{method}} | {{purpose}} | {{backend_story_ref}} |

### TypeScript 类型

{{typescript_types}}

## 路由信息

- 路径：{{route_path}}
- 名称：{{route_name}}
- 父级：{{route_parent}}
- 权限：{{route_permission}}

## 验收标准

1. **Given** {{precondition}}
   **When** {{action}}
   **Then** {{expected_outcome}}

## 依赖

### 前置故事

- {{prerequisite_stories}}

### 依赖的后端故事

- {{backend_deps}}

### 跨轨道依赖

- 需要的后端 API：{{required_apis}}
- 测试此功能的集成故事：{{integration_deps}}

## 任务 / 子任务

- [ ] 任务 1 (AC: #)
  - [ ] 子任务 1.1
- [ ] 任务 2 (AC: #)
  - [ ] 子任务 2.1

## 开发备注

- 组件库引用
- 状态管理方式
- 响应式设计需求

### 测试要求

- 组件测试：{{component_tests}}
- E2E 测试：{{e2e_tests}}

### 参考

- 引用所有技术细节的源路径和段落

## 开发 Agent 记录

### 使用的 Agent 模型

{{agent_model_name_version}}

### 调试日志引用

### 完成备注列表

### 文件列表
