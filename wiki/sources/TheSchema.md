---
title: Wiki 规范
description: 日本迷茫一代知识库的 wiki 页面规范
tags:
  - meta/schema
created: 2026-07-01
---

# Wiki 规范 (TheSchema)

本文件定义「日本迷茫一代知识库」的 wiki 页面结构规范，包括分类体系、页面模板、命名规则和链接规则。

---

## 一、分类体系

| 目录 | 用途 | 标签 |
|------|------|------|
| `wiki/overview/` | 主题概览，全局视角 | #overview |
| `wiki/concepts/` | 核心概念与术语定义 | #concept |
| `wiki/entitle/books/` | 书籍条目 | #entitle/book |
| `wiki/entitle/papers/` | 学术论文条目 | #entitle/paper |
| `wiki/entitle/documentaries/` | 纪录片条目 | #entitle/documentary |
| `wiki/entitle/reports/` | 政府/机构报告 | #entitle/report |
| `wiki/entitle/researchers/` | 研究者档案 | #entitle/researcher |
| `wiki/sources/` | 原始材料引用 | #source |
| `wiki/comparsions/` | 比较分析 | #comparison |

---

## 二、页面模板

### 2.1 Overview 概览页面

```yaml
---
title: 
aliases: 
tags: [overview]
created: YYYY-MM-DD
---
```

内容结构：
- **简介** — 概要说明
- **时间线**（如适用）
- **核心内容** — 分节阐述
- **关联概念** — 链接到概念页面 `[[wiki/concepts/xxx]]`
- **参考资料** — 链接到实体页面 `[[wiki/entitle/xxx]]`

### 2.2 Concept 概念页面

```yaml
---
title: 
aliases: [日文名, 英文名]
tags: [concept]
related_concepts: []
created: YYYY-MM-DD
---
```

内容结构：
- **定义** — 一句话定义
- **背景与起源** — 概念提出的背景
- **详细说明** — 展开阐述
- **关联概念** — 链接到其他概念
- **参考资料** — 链接到相关书籍/论文

### 2.3 Entity 实体页面

#### 书籍 (Book)

```yaml
---
title: 
author: 
year: 
type: book
tags: [entitle/book]
created: YYYY-MM-DD
---
```

#### 论文 (Paper)

```yaml
---
title: 
author: 
year: 
journal: 
doi: 
type: paper
tags: [entitle/paper]
created: YYYY-MM-DD
---
```

#### 纪录片 (Documentary)

```yaml
---
title: 
type: documentary
tags: [entitle/documentary]
created: YYYY-MM-DD
---
```

#### 报告 (Report)

```yaml
---
title: 
organization: 
year: 
type: report
tags: [entitle/report]
created: YYYY-MM-DD
---
```

#### 研究者 (Researcher)

```yaml
---
title: 
name_en: 
affiliation: 
field: 
type: researcher
tags: [entitle/researcher]
created: YYYY-MM-DD
---
```

---

## 三、命名规则

1. **文件名**：中文标题，空格保留，避免特殊符号
2. **文件后缀**：`.md`
3. **链接风格**：使用 Wiki 链接 `[[路径/文件名]]`
4. **路径引用**：使用从 vault 根目录开始的完整目录路径

---

## 四、链接规则

### 4.1 链接方向

- **概念 → 概念**：相关概念之间相互链接
- **概念 → 实体**：概念页面的「参考资料」链接到相关书籍/论文
- **实体 → 概念**：书籍/论文页面的「关键词」链接到概念
- **实体 → 研究者**：书籍/论文链接到其作者
- **概览 → 全部**：概览页面链接到所有相关概念和实体
- **概览 → 概览**：如多个概览页面，互相链接

### 4.2 链接格式

```
[[wiki/concepts/概念名称]]
[[wiki/entitle/books/书籍名称]]
[[wiki/entitle/papers/论文名称]]
[[wiki/entitle/researchers/研究者名称]]
```

### 4.3 分类标签标签

使用两级命名空间标签：
- `#concept` — 概念
- `#entitle/book` — 书籍
- `#entitle/paper` — 论文
- `#entitle/documentary` — 纪录片
- `#entitle/report` — 报告
- `#entitle/researcher` — 研究者
- `#overview` — 概览
- `#source` — 原始资料
- `#comparison` — 比较分析

---

## 五、页面示例

### 概念页面示例结构

```markdown
---
title: 失落的一代
aliases: [ロストジェネレーション, Lost Generation, ロスジェネ]
tags: [concept]
related_concepts: [就业冰河期世代, 茧居族]
created: 2026-07-01
---

# 失落的一代

## 定义

## 背景与起源

## 影响

## 关联概念

## 参考资料
```

### 书籍页面示例结构

```markdown
---
title: Lost in Transition
author: Mary C. Brinton
year: 2011
type: book
tags: [entitle/book]
created: 2026-07-01
---

# Lost in Transition

## 基本信息

## 核心论点

## 目录概要

## 关联概念

## 相关研究者
```
