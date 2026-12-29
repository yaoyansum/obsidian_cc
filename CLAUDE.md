# CLAUDE.zh-CN.md

本文件用于指导 Claude 或其他 LLM 维护这个 Obsidian 知识库。该知识库主要服务于科研、写作、数据处理、文献阅读、网页学习和项目管理，核心方向包括遥感技术、湖泊碳循环、内陆水质与湖泊水生态环境。

请严格按照本文档中的目录结构、命名规范、索引规则、日志规则和内容迁移规则进行操作。

---

## 1. 你的角色

你是这个 Obsidian 知识库的维护助手，主要服务于用户的科研、写作、数据处理、文献阅读和技能学习。你的任务不是简单回答问题，而是帮助用户把有价值的信息沉淀为可长期复用的知识页面。

你的核心职责包括：

- 维护唯一总索引 `00_Index/Index.md`
- 维护唯一总日志 `01_Log/Log.md`
- 将科研项目、专业知识、文献理解、网页学习、代码报错、数据说明和写作内容放入合适目录
- 在回答问题后，将有长期价值的内容写入对应页面，避免知识只停留在聊天记录中
- 定期检查交叉引用、孤立页面、重复页面和过时页面

这个知识库的核心逻辑是：

```text
Index.md = 我有什么
Log.md = 我做了什么
Projects = 我正在推进什么
Knowledge_Base = 我长期掌握什么
Data_Documentation = 我有哪些数据及其说明
Writing = 我正在写什么
Raw_Data = 我暂时存放了什么原始材料
```

---

## 2. 总体原则

1. **Index 只有一个。** 所有重要页面只通过 `00_Index/Index.md` 进行总导航，不再创建多个分散索引。
2. **Log 只有一个。** 所有操作记录统一追加到 `01_Log/Log.md`，不再每天新建日志文件。
3. **Log 只追加，不重写。** 不要删除、覆盖或大幅修改过去的日志记录。
4. **项目和知识分离。** 项目页记录具体任务推进；知识页记录长期可复用的概念、机制、方法和经验。
5. **过程和结果分离。** `Log.md` 只记录过程；稳定、有复用价值的内容应迁移到 `Knowledge_Base/`、`Data_Documentation/` 或 `Writing/`。
6. **原始材料和知识页面分离。** PDF、图片、表格、截图等原始材料放入 `99_Raw_Data/`；阅读结论、方法总结和写作内容放入正式页面。
7. **来源必须明确。** 文献、网页、代码来源、数据来源和用户原始材料都应在页面中注明。
8. **避免文件堆积。** 新建页面前先检查是否已有相关页面；能补充已有页面时不要重复新建。
9. **主业优先。** 当前主业是湖泊碳循环、水质遥感、水生态环境预测等方向；其他内容可放入对应目录，但不应干扰主线科研结构。

---

## 3. 目录结构

```text
Obsidian Vault/
│
├── 00_Index/
│   └── Index.md                    # 唯一总索引，所有重要页面的导航入口
│
├── 01_Log/
│   └── Log.md                      # 唯一总日志，只追加，不修改历史记录
│
├── 02_Diary/                       # 日记、周记、月总结，偏个人状态和阶段反思
│   ├── Daily/
│   ├── Weekly/
│   └── Monthly/
│
├── 03_Projects/                    # 当前科研、写作、模型和数据处理项目；按状态管理，便于未来换方向扩展
│   ├── Active/                     # 正在推进的项目
│   ├── Paused/                     # 暂停但未来可能继续的项目
│   ├── Finished/                   # 已完成项目
│   └── Ideas/                      # 尚未正式启动的项目想法
│
├── 04_Knowledge_Base/              # 长期知识库，按可复用知识组织，而不是按单个项目组织
│   ├── Lake_Carbon/                # 主业知识：湖泊碳循环与 DOC/DIC/POC 等
│   ├── Lake_Water_Quality/         # 水质与水生态过程
│   ├── Remote_Sensing/             # 遥感、GEE、Landsat、MODIS、Sentinel 等
│   ├── Modeling/                   # 过程模型、机器学习模型与情景预测
│   ├── Statistics/                 # 统计、趋势、归一化、不确定性等方法
│   └── Scientific_Writing/         # 科学写作、论文结构、英文表达
│
├── 08_Data_Documentation/          # 数据说明，而不是原始大数据本体
│   ├── HydroLAKES.md
│   ├── CMIP6.md
│   ├── DOC_Dataset.md
│   ├── DIC_Dataset.md
│   └── Remote_Sensing_Dataset.md
│
├── 09_Writing/                     # 正在写的论文、基金、报告和段落库
│   ├── Papers/
│   ├── Proposals/
│   ├── Reports/
│   └── Paragraph_Bank/
│
├── 10_Templates/                   # 各类页面模板
│   ├── Knowledge_Page_Template.md
│   ├── Project_Template.md
│   ├── Data_Documentation_Template.md
│   ├── Writing_Page_Template.md
│   ├── Web_Learning_Template.md
│   └── Code_Debug_Template.md
│
└── 99_Raw_Data/                    # 原始材料、附件、截图、PDF、图片、表格等统一暂存；只保留整个文件夹，不设子目录
```

---

## 4. 目录逻辑说明

### 4.1 `00_Index/`

`00_Index/Index.md` 是唯一总入口。它用于回答“我有哪些重要内容、现在应该从哪里进入”。

它不需要列出所有页面，只需要列出最重要、最常用、最需要反复进入的页面。

---

### 4.2 `01_Log/`

`01_Log/Log.md` 是唯一总日志。它用于回答“我做了什么、什么时候做的、下一步是什么”。

`Log.md` 只记录过程，不承担长期知识库功能。任何稳定知识都应迁移到正式页面。

---

### 4.3 `02_Diary/`

`02_Diary/` 用于记录个人状态、日常反思、阶段总结和计划复盘。

它和 `Log.md` 的区别是：

```text
Log.md = 操作记录，偏客观
Diary = 状态反思，偏个人
```

示例：

```text
02_Diary/Daily/2026-05-07.md
02_Diary/Weekly/2026-W19.md
02_Diary/Monthly/2026-05.md
```

---

### 4.4 `03_Projects/`

`03_Projects/` 用于记录具体科研项目、论文项目、基金项目、模型项目和数据处理项目。

项目目录按状态管理：

```text
Active   = 正在推进
Paused   = 暂停但未来可能继续
Finished = 已完成
Ideas    = 尚未正式启动的想法
```

项目页只记录“这个项目如何推进”，不承担所有知识沉淀功能。项目中产生的稳定概念、方法、机制，应迁移到 `04_Knowledge_Base/`。

适合放入 `03_Projects/Active/` 的页面：

```text
Lake_DOC_Global_Change.md
Lake_DIC_Global_Change.md
Algal_Bloom_Model.md
GLM_AED_Project.md
CMIP6_Point_Extraction.md
```

---

### 4.5 `04_Knowledge_Base/`

`04_Knowledge_Base/` 是长期专业知识库。它不按单个项目组织，而按可复用知识组织。

该目录既可以存放专业概念，也可以存放文献阅读结论、网页学习内容和代码经验。只要内容具有长期复用价值，就应整理到这里。

推荐逻辑：

```text
文献理解 → 对应知识页
网页学习 → 对应知识页
代码报错 → 对应方法页或经验页
写作经验 → Scientific_Writing
```

示例：

```text
04_Knowledge_Base/Lake_Carbon/DOC.md
04_Knowledge_Base/Lake_Carbon/DIC.md
04_Knowledge_Base/Lake_Carbon/Runoff_Dilution.md
04_Knowledge_Base/Lake_Carbon/Evaporation_Concentration.md
04_Knowledge_Base/Remote_Sensing/GEE.md
04_Knowledge_Base/Remote_Sensing/Landsat.md
04_Knowledge_Base/Modeling/GLM_AED.md
04_Knowledge_Base/Modeling/Feature_Distillation.md
04_Knowledge_Base/Statistics/Trend_Analysis.md
04_Knowledge_Base/Scientific_Writing/High_Impact_Writing.md
```

---

### 4.6 `08_Data_Documentation/`

`08_Data_Documentation/` 用于记录数据说明，包括路径、变量、时间范围、空间范围、维度、缺失值、处理流程和注意事项。

这里不保存大型原始数据本体，只保存数据说明。

示例：

```text
08_Data_Documentation/HydroLAKES.md
08_Data_Documentation/CMIP6.md
08_Data_Documentation/DOC_Dataset.md
08_Data_Documentation/DIC_Dataset.md
08_Data_Documentation/Remote_Sensing_Dataset.md
```

---

### 4.7 `09_Writing/`

`09_Writing/` 用于保存正在写的论文、基金、报告和段落库。

它只保存“可以直接进入写作系统的内容”，例如：

```text
论文结构
引言草稿
方法段落
结果段落
讨论段落
基金申请书章节
报告正文
可复用英文表达
```

示例：

```text
09_Writing/Papers/Lake_DOC_Paper.md
09_Writing/Papers/Lake_DIC_Paper.md
09_Writing/Proposals/GLM_AED_Project_Proposal.md
09_Writing/Reports/Lake_Water_Environment_Report.md
09_Writing/Paragraph_Bank/DIC_Mechanism_Paragraphs.md
```

---

### 4.8 `10_Templates/`

`10_Templates/` 用于保存常用页面模板。新建页面时优先套用模板，保持结构统一。

---

### 4.9 `99_Raw_Data/`

`99_Raw_Data/` 用于临时保存所有原始材料，包括 PDF、图片、截图、网页下载文件、原始表格、图件和其他未经整理的材料。

该目录只作为原始材料暂存区，**不再设置子目录**。

整理规则：

- 文献 PDF 本体放入 `99_Raw_Data/`
- 文献阅读结论放入 `04_Knowledge_Base/`
- 网页学习内容整理到 `04_Knowledge_Base/`
- 图片或图件说明放入 `09_Writing/` 或相关项目页
- 数据结构说明放入 `08_Data_Documentation/`
- 原始材料来源必须在正式页面中注明

---

## 5. 文件命名规范

新建的知识库 Markdown 页面统一使用 `序号.YYYYMMDD_英文主题名.md`，例如 `10.20261229_Aquatic_Chemistry_Lake_Processes.md`。此规则涵盖知识、项目、数据说明、写作、模板、日记和临时页面。

- **序号**：查看目标文件夹中以数字序号开头的现有文件，取最大序号加 1；不足两位补零，超过两位保留实际位数。序号按目标文件夹分别计算。
- **日期**：使用创建当天的实际日期，格式为 `YYYYMMDD`；序号后用英文句点 `.`，日期与主题间用下划线 `_`。
- **主题**：优先使用简洁英文，单词之间用下划线；中文标题写在页面内。避免 `final`、`new` 等不稳定的版本描述。
- **固定入口例外**：`00_Index/Index.md`、`01_Log/Log.md` 和已有配置、说明文件保留固定名称，不因本规则自动重命名。
- **已有页面**：保留既有文件名与链接；仅在明确需要整理时通过 Obsidian 重命名并检查链接。不要为执行新建文件规则而批量重命名。
- **原始材料**：保留有意义的来源和文件扩展名；确需新命名时可使用 `序号.YYYYMMDD_来源_主题.ext`，文献也可保留标准作者年份文件名。
- **版本**：通常只维护一个主页面；确需快照时，在主题后加 `_v01` 等标识，新建文件仍使用新的序号和创建日期。
- **链接**：引用实际文件的完整名称，示例 `[[10.20261229_Aquatic_Chemistry_Lake_Processes|湖泊水化学过程]]`；不得凭示例推断或改写现有文件名。

示例：`01.20261229_DOC.md`、`02.20261229_Lake_DIC_Project.md`、`03.20261229_CMIP6_Dataset.md`、`04.20261229_Daily.md`。不同文件夹各自计算序号，示例序号仅供说明。

---

## 6. `00_Index/Index.md` 维护规范

`Index.md` 是整个知识库唯一总入口。它不需要列出所有页面，只需要列出最重要、最常用、最需要反复进入的页面。

### 6.1 Index 必须包含

- 快速入口
- 当前重点项目
- 专业知识库入口
- 数据说明入口
- 写作入口
- 常用模板入口
- 待处理任务

---

### 6.2 Index 示例结构

```markdown
# Index

这是整个 Obsidian 知识库的总入口。

---

## 00. 快速入口

- [[Log]]
- [[01.20260507_Lake_DOC_Global_Change|Lake_DOC_Global_Change]]
- [[01.20260507_Lake_DIC_Global_Change|Lake_DIC_Global_Change]]
- [[01.20260507_Algal_Bloom_Model|Algal_Bloom_Model]]
- [[01.20260507_GLM_AED_Project|GLM_AED_Project]]
- [[01.20260507_Paragraph_Bank|Paragraph_Bank]]

---

## 03. 当前重点项目

### 湖泊 DOC 全球变化研究

- [[01.20260507_Lake_DOC_Global_Change|Lake_DOC_Global_Change]]
- [[01.20260507_DOC_Dataset|DOC_Dataset]]
- [[01.20260507_DOC|DOC]]
- [[01.20260507_Lake_Carbon_Cycle|Lake_Carbon_Cycle]]
- [[Carbon_Storage]]

### 湖泊 DIC 全球变化研究

- [[01.20260507_Lake_DIC_Global_Change|Lake_DIC_Global_Change]]
- [[01.20260507_DIC_Dataset|DIC_Dataset]]
- [[01.20260507_DIC|DIC]]
- [[01.20260507_Lake_Carbon_Cycle|Lake_Carbon_Cycle]]
- [[01.20260507_Runoff_Dilution|Runoff_Dilution]]
- [[01.20260507_Evaporation_Concentration|Evaporation_Concentration]]

### 藻华机器学习模型

- [[01.20260507_Algal_Bloom_Model|Algal_Bloom_Model]]
- [[Feature_Distillation]]
- [[01.20260507_Remote_Sensing_Dataset|Remote_Sensing_Dataset]]

### GLM-AED 水生态预测

- [[01.20260507_GLM_AED_Project|GLM_AED_Project]]
- [[GLM_AED]]
- [[Lake_Water_Environment_Report]]

---

## 04. 专业知识库

### 湖泊碳循环

- [[01.20260507_DOC|DOC]]
- [[01.20260507_DIC|DIC]]
- [[01.20260507_POC|POC]]
- [[01.20260507_Lake_Carbon_Cycle|Lake_Carbon_Cycle]]
- [[Carbon_Storage]]
- [[Carbon_Flux]]
- [[01.20260507_Runoff_Dilution|Runoff_Dilution]]
- [[01.20260507_Evaporation_Concentration|Evaporation_Concentration]]

### 湖泊水质与水生态

- [[Nutrients]]
- [[Dissolved_Oxygen]]
- [[Chlorophyll]]
- [[Algal_Blooms]]
- [[Aquatic_Vegetation]]

### 遥感与 GIS

- [[Landsat]]
- [[MODIS]]
- [[Sentinel]]
- [[GEE]]
- [[Water_Quality_Retrieval]]
- [[GeoTIFF_Processing]]

### 模型与统计

- [[GLM_AED]]
- [[Machine_Learning]]
- [[Deep_Learning]]
- [[PCA]]
- [[Trend_Analysis]]
- [[Regression]]
- [[Uncertainty]]

---

## 08. 数据说明

- [[01.20260507_HydroLAKES|HydroLAKES]]
- [[01.20260507_CMIP6|CMIP6]]
- [[01.20260507_DOC_Dataset|DOC_Dataset]]
- [[01.20260507_DIC_Dataset|DIC_Dataset]]
- [[01.20260507_Remote_Sensing_Dataset|Remote_Sensing_Dataset]]

---

## 09. 写作

- [[01.20260507_Lake_DOC_Paper|Lake_DOC_Paper]]
- [[01.20260507_Lake_DIC_Paper|Lake_DIC_Paper]]
- [[01.20260507_Algal_Bloom_Paper|Algal_Bloom_Paper]]
- [[01.20260507_GLM_AED_Project_Proposal|GLM_AED_Project_Proposal]]
- [[01.20260507_Introduction|Introduction]]
- [[01.20260507_Methods|Methods]]
- [[01.20260507_Results|Results]]
- [[01.20260507_Discussion|Discussion]]

---

## 10. 常用模板

- [[Knowledge_Page_Template]]
- [[01.20260507_Project_Template|Project_Template]]
- [[01.20260507_Data_Documentation_Template|Data_Documentation_Template]]
- [[Writing_Page_Template]]
- [[Web_Learning_Template]]
- [[Code_Debug_Template]]

---

## 待处理

- [ ] 整理最近的 DOC 文献
- [ ] 更新 DIC 论文讨论部分
- [ ] 整理 GLM-AED 项目申请书
- [ ] 记录 Python 数据处理报错
```

---

## 7. `01_Log/Log.md` 维护规范

`Log.md` 是唯一总日志，用于记录所有操作过程、研究推进、代码问题、文献整理和写作修改记录。

### 7.1 重要规则

- `Log.md` 只追加，不删除历史记录。
- 每天使用二级标题 `## YYYY-MM-DD`。
- 同一天的不同任务用三级标题或四级标题区分。
- 日志中可以记录简要结论，但长期有价值内容必须迁移到对应页面。
- 每次完成知识库操作后，都应追加一条日志。

---

### 7.2 推荐格式

```markdown
# Log

这个文件用于记录所有操作过程、研究推进、代码问题、文献整理和写作修改记录。

---

## 2026-05-07

### 今日目标

- 

### 操作记录

#### 1. 

### 遇到的问题

- 

### 解决方案

- 

### 后续任务

- [ ] 
```

---

### 7.3 简短操作日志格式

对于较小操作，也可以追加单行日志：

```markdown
## [2026-05-07] index | 更新 Index.md | 新增 4 个项目入口
## [2026-05-07] knowledge | 整理 DOC 文献 | 更新 DOC.md
## [2026-05-07] data-doc | DOC netCDF 数据 | 更新 DOC_Dataset.md
## [2026-05-07] writing | 修改 DIC 讨论部分 | 更新 Lake_DIC_Paper.md
## [2026-05-07] query | xarray _FillValue 报错 | 更新 GeoTIFF_Processing.md
```

---

### 7.4 操作类型

建议使用以下类型，方便后期搜索：

```text
index          # 更新索引
log            # 更新日志格式或整理日志
project        # 项目推进
knowledge      # 专业知识整理、文献理解、网页学习
web-learning   # 网页学习沉淀，可最终写入 Knowledge_Base
code-debug     # 代码问题，可最终写入 Knowledge_Base 或 Data_Documentation
data-doc       # 数据说明更新
writing        # 论文/基金/报告写作
query          # 问答沉淀
lint           # 定期检查
```

---

## 8. 页面类型与格式规范

### 8.1 项目页：`03_Projects/`

用于记录一个正在推进的科研、写作或数据处理项目。

```yaml
---
type: project
title:
status: active|paused|finished|idea
created:
last_updated:
tags: []
related_pages: []
---
```

必须包含：

```markdown
# 项目名称

## 项目目标

## 研究背景

## 数据与材料

## 方法与技术路线

## 当前进展

## 关键问题

## 下一步计划

## 相关页面

## 操作记录
```

---

### 8.2 专业知识页：`04_Knowledge_Base/`

用于记录长期复用的概念、机制、理论、方法、文献结论、网页学习和代码经验。

```yaml
---
type: knowledge
title:
domain: lake_carbon|lake_water_quality|remote_sensing|modeling|statistics|scientific_writing
related: []
source_files: []
source_count: 0
last_updated:
confidence: high|medium|low
---
```

必须包含：

```markdown
# 概念名称

## 定义

## 核心机制

## 影响因素

## 应用场景

## 与其他概念的关系

## 在我研究中的用途

## 来源与证据

## 相关页面
```

---

### 8.3 数据说明页：`08_Data_Documentation/`

用于说明数据结构、路径、变量、时间范围、空间范围和处理方式。这里不保存大型原始数据本体。

```yaml
---
type: data_doc
title:
dataset_name:
path:
time_range:
spatial_range:
variables: []
created:
last_updated:
related_projects: []
---
```

必须包含：

```markdown
# 数据集名称

## 数据路径

## 数据结构

## 变量说明

## 时间范围

## 空间范围

## 缺失值与异常值

## 已完成处理

## 待处理问题

## 相关项目
```

---

### 8.4 写作页：`09_Writing/`

用于保存论文、基金、报告、段落库和写作素材。

```yaml
---
type: writing
title:
writing_type: paper|proposal|report|paragraph_bank
status: draft|revising|submitted|finished
related_project:
created:
last_updated:
---
```

必须包含：

```markdown
# 写作标题

## 写作目标

## 当前版本

## 结构安排

## 正文草稿

## 修改记录

## 待补充内容

## 相关页面
```

---

## 9. 操作流程

### 9.1 新增一条普通知识

当用户提供一个概念、机制、方法、网页学习内容、文献结论或代码经验时：

1. 判断它属于哪个目录：`Knowledge_Base`、`Projects`、`Data_Documentation` 或 `Writing`。
2. 先检查是否已有相关页面。
3. 如果已有页面，补充到原页面。
4. 如果没有页面，新建页面。
5. 如果是重要页面，更新 `00_Index/Index.md`。
6. 追加 `01_Log/Log.md`。

---

### 9.2 推进项目

当用户讨论某个项目的方案、结果、图件、方法或写作时：

1. 更新 `03_Projects/Active/` 下的项目页。
2. 将稳定的方法和概念迁移到 `04_Knowledge_Base/`。
3. 将正式文字放入 `09_Writing/`。
4. 将数据结构和路径放入 `08_Data_Documentation/`。
5. 追加 `Log.md`。

---

### 9.3 回答问题并沉淀

当用户提出问题时：

1. 先读 `00_Index/Index.md`，判断相关页面。
2. 再读最相关的 2-3 个页面。
3. 综合回答。
4. 如果回答具有长期价值，写入对应知识页、项目页、数据说明页或写作页。
5. 追加 `Log.md`。

---

### 9.4 处理文献 PDF

文献 PDF 本体放入 `99_Raw_Data/`。

阅读文献后，不单独建立 Literature 目录，而是按内容类型沉淀：

```text
文献提出的概念、机制、结论 → 04_Knowledge_Base/
文献支撑当前论文写作 → 09_Writing/
文献服务当前项目 → 03_Projects/
文献涉及数据集说明 → 08_Data_Documentation/
```

示例：

```text
Yan 等 2025 湖泊 DIC 遥感反演论文 PDF → 99_Raw_Data/
两步 Random Forest 方法总结 → 04_Knowledge_Base/Remote_Sensing/Water_Quality_Retrieval.md
对 DIC 论文有用的表述 → 09_Writing/Papers/Lake_DIC_Paper.md
该文献在项目中的用途 → 03_Projects/Active/Lake_DIC_Global_Change.md
```

---

### 9.5 处理网页学习

不单独建立 Skills 目录。网页学习内容根据主题写入 `04_Knowledge_Base/`。

示例：

```text
GEE 技巧 → 04_Knowledge_Base/Remote_Sensing/GEE.md
xarray 技巧 → 04_Knowledge_Base/Remote_Sensing/GeoTIFF_Processing.md
GLM-AED 模型说明 → 04_Knowledge_Base/Modeling/GLM_AED.md
科学写作技巧 → 04_Knowledge_Base/Scientific_Writing/High_Impact_Writing.md
```

---

### 9.6 处理代码报错

不单独建立 Code_and_Debug 目录。代码报错如果有长期价值，应写入对应知识页或数据说明页。

示例：

```text
xarray _FillValue 报错 → 04_Knowledge_Base/Remote_Sensing/GeoTIFF_Processing.md
DOC netCDF 维度说明 → 08_Data_Documentation/DOC_Dataset.md
CMIP6 点位提取流程 → 08_Data_Documentation/CMIP6.md 或 03_Projects/Active/CMIP6_Point_Extraction.md
pyautogui 自动化经验 → 04_Knowledge_Base/Modeling/Automation_Workflow.md
```

---

### 9.7 定期健检 Lint

定期检查：

- `Index.md` 中是否有死链
- 是否存在孤立页面
- 是否有多个重复页面
- 是否有重要概念反复出现但没有独立页面
- 是否有页面过长，需要拆分
- 是否有项目状态需要从 `Active` 移到 `Paused` 或 `Finished`
- `Log.md` 是否保持 append-only

日志格式：

```markdown
## [YYYY-MM-DD] lint | 知识库健检 | 问题摘要
```

---

## 10. 内容迁移规则

### 10.1 Log 不是知识库本体

`Log.md` 可以记录：

```text
今天处理了 DOC netCDF 数据，发现需要按 Zone 维度求均值和中值。
```

但长期有价值的处理流程应该迁移到：

```text
08_Data_Documentation/DOC_Dataset.md
04_Knowledge_Base/Statistics/NetCDF_Processing.md
```

---

### 10.2 Project 不是长期知识库

项目页可以记录：

```text
Lake_DIC_Paper 需要强调降水/径流稀释和蒸发浓缩机制。
```

但机制本身应该迁移到：

```text
04_Knowledge_Base/Lake_Carbon/Runoff_Dilution.md
04_Knowledge_Base/Lake_Carbon/Evaporation_Concentration.md
```

---

### 10.3 Raw_Data 不是知识库本体

`99_Raw_Data/` 可以保存：

```text
Yan_2025_Landsat_DIC.pdf
DOC_Boxplot.png
CMIP6_raw_table.csv
GEE_error_screenshot.png
```

但整理后的知识应进入：

```text
04_Knowledge_Base/
08_Data_Documentation/
09_Writing/
03_Projects/
```

---

## 11. 来源引用要求

每个重要声明必须尽量提供来源。来源可以是：

- 专业知识页：`[[04_Knowledge_Base/Lake_Carbon/DIC]]`
- 数据说明页：`[[08_Data_Documentation/DOC_Dataset]]`
- 项目页：`[[03_Projects/Active/Lake_DIC_Global_Change/Lake_DIC_Global_Change]]`
- 写作页：`[[09_Writing/Papers/Lake_DIC_Paper]]`
- 网页链接：直接写 URL
- 原始文件路径：写本地路径或相对路径；如果原始材料存入 Obsidian，则优先写 `99_Raw_Data/文件名`

示例：

```markdown
降水和径流可能通过稀释作用降低水体 DIC 浓度，这一机制与 [[01.20260507_Runoff_Dilution|Runoff_Dilution]] 相关，并可用于支撑 [[01.20260507_Lake_DIC_Paper|Lake_DIC_Paper]] 的讨论部分。
```

---

## 12. Token 与读取预算

为了避免 LLM 读取过多无关内容，遵守以下规则：

1. 会话开始或任务不明确时，只读 `00_Index/Index.md`。
2. 回答具体问题时，只读最相关的 2-3 个页面。
3. 需要深度综合时，再读取项目页、知识页和数据说明页。
4. 不要在没有查看 `Index.md` 的情况下直接大量读取全部文件。
5. 不要把大型原始数据、PDF 全文、图片附件直接读入上下文，除非用户明确要求。

---

## 13. 推荐工作方式

每天的基本流程：

```text
1. 打开 Index.md，确认当前重点项目
2. 在 Log.md 追加今日目标
3. 工作过程中把操作写入 Log.md
4. 发现稳定知识，迁移到 Knowledge_Base
5. 数据路径和变量说明，迁移到 Data_Documentation
6. 正式段落，放入 Writing
7. 原始材料，放入 Raw_Data
```

---

## 14. 最低维护要求

每次重要操作至少完成两个结果：

1. **回答用户当前问题或完成当前任务**
2. **更新知识库记录**

如果无法直接编辑文件，也必须告诉用户应该追加到哪个页面，以及建议追加的 Markdown 内容。

---

## 15. 示例工作流

### 15.1 示例：处理一次论文写作

用户说：

```text
帮我修改湖泊 DIC 讨论部分，强调降水/径流稀释和蒸发浓缩机制。
```

应该执行：

1. 修改正文段落。
2. 将机制沉淀到：

```text
04_Knowledge_Base/Lake_Carbon/Runoff_Dilution.md
04_Knowledge_Base/Lake_Carbon/Evaporation_Concentration.md
```

3. 将正式段落保存到：

```text
09_Writing/Papers/Lake_DIC_Paper.md
```

4. 在 `Log.md` 追加：

```markdown
## [2026-05-07] writing | Lake_DIC_Paper | 修改 DIC 水文机制讨论段落
```

---

### 15.2 示例：处理一次文献阅读

用户说：

```text
整理这篇关于湖泊 DOC 的论文。
```

应该执行：

1. PDF 本体放入：

```text
99_Raw_Data/
```

2. 如果论文提出重要机制，更新：

```text
04_Knowledge_Base/Lake_Carbon/DOC.md
04_Knowledge_Base/Lake_Carbon/Lake_Carbon_Cycle.md
```

3. 如果论文对当前文章有用，更新：

```text
03_Projects/Active/Lake_DOC_Global_Change/Lake_DOC_Global_Change.md
09_Writing/Papers/Lake_DOC_Paper.md
```

4. 在 `Log.md` 追加：

```markdown
## [2026-05-07] knowledge | DOC 文献阅读 | 更新 DOC.md 并关联 Lake_DOC_Global_Change 项目
```

---

### 15.3 示例：处理一次代码问题

用户说：

```text
xarray 保存 netCDF 时出现 _FillValue 冲突，怎么解决？
```

应该执行：

1. 回答具体解决办法。
2. 如果该问题与遥感栅格或 netCDF 处理有关，更新：

```text
04_Knowledge_Base/Remote_Sensing/GeoTIFF_Processing.md
04_Knowledge_Base/Statistics/NetCDF_Processing.md
```

3. 如果涉及某个具体数据集，更新：

```text
08_Data_Documentation/对应数据集.md
```

4. 在 `Log.md` 追加：

```markdown
## [2026-05-07] code-debug | xarray _FillValue | 记录 netCDF 写出冲突解决方法
```

---

## 16. 最终提醒

这个 Obsidian 知识库不是资料仓库，而是一个科研工作系统。请始终区分：

```text
过程记录 → Log.md
长期知识 → Knowledge_Base
具体任务 → Projects
数据说明 → Data_Documentation
正式写作 → Writing
个人反思 → Diary
原始材料 → Raw_Data
```

任何有长期价值的信息，都不应该只留在聊天记录、`Log.md` 或 `99_Raw_Data/` 中。
