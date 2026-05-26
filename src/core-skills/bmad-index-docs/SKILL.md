---
name: bmad-index-docs
description: '生成或更新 index.md 以引用文件夹中的所有文档。当用户请求创建或更新特定文件夹中所有文件的索引时使用。'
---

# 索引文档

**目标：** 生成或更新 index.md 以引用目标文件夹中的所有文档。


## 执行

### 步骤 1：扫描目录

- 列出目标位置的所有文件和子目录

### 步骤 2：分组内容

- 按类型、用途或子目录组织文件

### 步骤 3：生成描述

- 读取每个文件以理解其实际用途，并基于内容（而非仅仅是文件名）创建简要的（3-10 个词）描述

### 步骤 4：创建/更新索引

- 编写或更新 index.md，包含有组织的文件列表


## 输出格式

```markdown
# Directory Index

## Files

- **[filename.ext](./filename.ext)** - Brief description
- **[another-file.ext](./another-file.ext)** - Brief description

## Subdirectories

### subfolder/

- **[file1.ext](./subfolder/file1.ext)** - Brief description
- **[file2.ext](./subfolder/file2.ext)** - Brief description

### another-folder/

- **[file3.ext](./another-folder/file3.ext)** - Brief description
```


## 停止条件

- 如果目标目录不存在或不可访问则停止
- 如果用户没有创建 index.md 的写入权限则停止


## 验证

- 使用以 ./ 开头的相对路径
- 将相似文件分组在一起
- 读取文件内容以生成准确的描述——不要根据文件名猜测
- 保持描述简洁但有信息量（3-10 个词）
- 在分组内按字母顺序排序
- 跳过隐藏文件（以 . 开头），除非特别指定
