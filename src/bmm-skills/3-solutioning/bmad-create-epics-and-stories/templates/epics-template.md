---
stepsCompleted: []
inputDocuments: []
---

# {{project_name}} - 史诗分解

## 概览

本文档提供 {{project_name}} 的完整史诗和故事分解，将 PRD、UX 设计（如果存在）和架构需求分解为可实施的故事。

## 需求清单

### 功能需求

{{fr_list}}

### 非功能需求

{{nfr_list}}

### 附加需求

{{additional_requirements}}

### UX 设计需求

{{ux_design_requirements}}

### FR 覆盖图

{{requirements_coverage_map}}

## 史诗列表

{{epics_list}}

<!-- 对 epics_list 中的每个史诗重复 (N = 1, 2, 3...) -->

## 史诗 {{N}}：{{epic_title_N}}

{{epic_goal_N}}

**轨道范围：**
- 后端：{{backend_scope_N}}
- 前端：{{frontend_scope_N}}
- 集成：{{integration_scope_N}}

**跨轨道依赖：**
{{cross_track_deps_N}}

<!-- 对史诗 N 内的每个故事重复 (M = 1, 2, 3...) -->

### 故事 {{N}}.{{M}}：{{story_title_N_M}}

As a {{user_type}},
I want {{capability}},
So that {{value_benefit}}.

**验收标准：**

<!-- 对此故事的每个 AC -->

**Given** {{precondition}}
**When** {{action}}
**Then** {{expected_outcome}}
**And** {{additional_criteria}}

<!-- 故事重复结束 -->
