# 输入发现协议

**目标：** 根据工作流的输入文件配置，智能加载项目文件（整体或分片）。

**前提条件：** 仅在工作流定义了"输入文件"部分时执行此协议。如果没有配置输入文件模式，直接跳过。

---

## 步骤 1：解析输入文件模式

- 从工作流配置中读取输入文件表。
- 对于每个输入组（prd、architecture、epics、ux 等），记录指定的**加载策略**。

## 步骤 2：使用智能策略加载文件

对于输入文件表中的每个模式，按顺序完成以下子步骤：

### 2a：优先尝试分片文档

如果此输入存在分片模式，确定加载策略（未指定时默认为 **FULL_LOAD**），然后应用匹配的策略：

#### FULL_LOAD 策略

加载分片目录中的所有文件。用于 PRD、架构、UX、棕地文档，或任何需要完整全貌的场景。

1. 使用通配符模式查找所有 `.md` 文件（如 `{planning_artifacts}/*architecture*/*.md`）。
2. 完整加载每个匹配的文件。
3. 按逻辑顺序连接内容：`index.md` 在前（如存在），其余按字母顺序。
4. 将合并结果存储在以 `{pattern_name_content}` 命名的变量中（如 `{architecture_content}`）。

#### SELECTIVE_LOAD 策略

使用模板变量加载特定分片。示例：用于 Epic 的 `{{epic_num}}`。

1. 检查分片模式中的模板变量（如 `{{epic_num}}`）。
2. 如果变量未定义，向用户询问该值或从上下文推断。
3. 将模板解析为特定文件路径。
4. 加载该特定文件。
5. 存储到变量：`{pattern_name_content}`。

#### INDEX_GUIDED 策略

加载 index.md，分析索引中每个文档的结构和描述，然后智能加载相关文档。

**不要偷懒** —— 运用最佳判断加载可能包含相关信息的文档，即使相关概率只有 5%。

1. 从分片目录加载 `index.md`。
2. 解析目录、链接和节标题。
3. 分析工作流的目的和目标。
4. 识别哪些链接/引用的文档可能相关。
   - *示例：* 如果工作流关于认证，索引显示"Auth Overview"、"Payment Setup"、"Deployment"——加载认证文档，考虑部署文档，跳过支付。
5. 加载所有识别的相关文档。
6. 将合并内容存储到变量：`{pattern_name_content}`。

**有疑问时，加载它** —— 上下文很有价值，彻底总比遗漏关键信息好。

---

应用匹配策略后，将模式标记为 **RESOLVED** 并处理下一个模式。

### 2b：如果未找到分片则尝试整体文档

如果未找到分片匹配或此输入不存在分片模式：

1. 尝试对"整体"模式进行通配符匹配（如 `{planning_artifacts}/*prd*.md`）。
2. 如果找到匹配，完整加载所有匹配文件（无偏移/限制）。
3. 将内容存储到变量：`{pattern_name_content}`（如 `{prd_content}`）。
4. 将模式标记为 **RESOLVED** 并处理下一个模式。

### 2c：处理未找到的情况

如果整体和分片模式都未找到匹配：

1. 将 `{pattern_name_content}` 设为空字符串。
2. 在会话中记录："No {pattern_name} files found"——这不是错误，只是不可用。给用户提供文件的机会。

## 步骤 3：报告发现结果

列出所有已加载的内容变量及文件计数。示例：

```
OK Loaded {prd_content} from 5 sharded files: prd/index.md, prd/requirements.md, ...
OK Loaded {architecture_content} from 1 file: Architecture.md
OK Loaded {epics_content} from selective load: epics/epic-3.md
-- No ux_design files found
```

这为工作流提供了可用上下文的透明度。
