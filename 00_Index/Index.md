---
title: 科研工作首页
type: index
last_updated: 2026-12-29
---

# Index

以湖泊碳循环、水质遥感和水生态研究为主线的唯一总入口。这里导航重要内容，不罗列全部文件。

> [!info] 入口说明
> 未标注状态的入口已有正文，但不代表内容已完成学术核验；**待完善**表示空白页或仅有模板。研究主题不等同于已启动的项目，具体推进过程统一记录在 [[01_Log/Log.md|总日志]]。

## 00. 快速入口

| 我想做什么 | 从这里进入 |
| --- | --- |
| 查看工作记录 | [[01_Log/Log.md\|总日志]] |
| 找到研究切入点 | [[#01. 当前研究与项目\|研究主题与项目状态]] |
| 查概念、机制与方法 | [[#02. 专业知识库\|湖泊碳循环、遥感与模型方法]] |
| 查数据来源和路径 | [[08_Data_Documentation/WaterQuality_Dataset.md\|WaterQuality 数据仓库总览]] |
| 推进论文表达 | [[#04. 写作入口\|科学问题、结果组织与证据边界]] |
| 查 GEE 示例 | [[07_Skills/GEE/_index.md\|GEE 代码参考]] |
| 查下一步工作 | [[#07. 待处理任务\|研究任务与知识库维护]] |

## 01. 当前研究与项目

> 当前未设置 `03_Projects/` 项目目录。下表依据已有笔记组织研究主题，不据此推断项目的启动、完成状态或优先级。

| 研究主题         | 首选阅读入口                                                                                 | 项目管理状态         |
| ------------ | -------------------------------------------------------------------------------------- | -------------- |
| 湖泊 DOC 全球变化  | [[04_Knowledge_Base/Lake_Carbon/05.20260527.global_lake_doc_review.md\|全球湖泊 DOC 综述]]   | 尚无独立项目页        |
| 湖泊 DIC 研究    | [[04_Knowledge_Base/Lake_Carbon/01.20260504.湖泊DIC研究总结.md\|湖泊 DIC 研究总结]]                | 尚无独立项目页        |
| 湖泊 POC 遥感与变化 | [[04_Knowledge_Base/Lake_Carbon/06.20260602.湖泊POC遥感反演方法_基于分类视角的文献综述.md\|POC 遥感反演方法综述]] | 尚无独立项目页        |
| 碳埋藏与温室气体     | [[04_Knowledge_Base/Lake_Carbon/08.20261228.湖泊碳埋藏.md\|湖泊碳埋藏]]                          | 已有知识笔记，项目状态待确认 |

原索引中的**藻华机器学习模型**与 **GLM-AED 水生态预测**方向保留为待确认事项，暂不展示不存在的项目入口。后续有明确任务时，再按实际状态建立项目页。 

## 02. 专业知识库

### 湖泊碳循环

**碳库与变化机制**

- [[09.20261229_Aquatic_Chemistry_Carbonate_System|碳酸盐体系：碱度、pH 与 DIC]]：形态分配、开闭体系与 CO₂ 分压估算。
- [[04_Knowledge_Base/Lake_Carbon/01.20260504.湖泊DIC研究总结.md|DIC：研究进展与方法]]
- [[04_Knowledge_Base/Lake_Carbon/02.20260429.湖泊溶解有机碳（DOC）研究综述.md|DOC：概念与研究综述]]
- [[04_Knowledge_Base/Lake_Carbon/05.20260527.global_lake_doc_review.md|DOC：全球湖泊研究综述]]
- [[04_Knowledge_Base/Lake_Carbon/04.20260507.DOC变化趋势及其机理.md|DOC：变化趋势及机理]]
- [[04_Knowledge_Base/Lake_Carbon/05.20260527.research_report_lake_ocean_POC.md|POC：湖泊与海洋研究综述]]
- [[04_Knowledge_Base/Lake_Carbon/06.20260602.湖泊POC遥感反演方法_基于分类视角的文献综述.md|POC：分类视角下的遥感反演方法]]

**碳循环过程与计算**

- [[10.20261229_Aquatic_Chemistry_Lake_Processes|Aquatic Chemistry：湖泊水化学重点理论]]：氧化还原、气–水交换、颗粒界面、光化学与质量平衡。

- [[04_Knowledge_Base/Lake_Carbon/03.20260507.内陆水体活性管道模型——Cole2007与Tranvik2009综述.md|内陆水体活性管道：Cole 与 Tranvik 综述]]
- [[04_Knowledge_Base/Lake_Carbon/08.20261228.湖泊碳埋藏.md|有机碳沉降、埋藏速率与储量计算]]
- [[04_Knowledge_Base/Lake_Carbon/07.20260918.温室气体计算表.md|温室气体：顶空法、溶解浓度与分压计算]]

### 遥感与 GIS

- [[04_Knowledge_Base/Remote_Sensing/01_20260503_大气校正原理.md|大气校正原理]]
- [[04_Knowledge_Base/Remote_Sensing/02_20260503_大气校正方法总述与工具.md|大气校正方法与工具]]
- [[04_Knowledge_Base/Remote_Sensing/03_20260503_6SV模型参数详解.md|6SV 模型参数详解]]
- [[04_Knowledge_Base/Remote_Sensing/05_20260520_QAA_Landsat.md|QAA 在 Landsat 上的应用]]
- [[04_Knowledge_Base/Lake_Carbon/05.20260527.QAA_Landsat算法发展综述_中文版.md|QAA–Landsat 算法发展综述]]
- [[04_Knowledge_Base/Remote_Sensing/04.20260507.Spaceborne_Airborne_LiDAR_Ocean_Methods.md|星载与机载 LiDAR 海洋观测方法]]
- [[07_Skills/GEE/_index.md|GEE 代码参考与教程入口]]

### 模型与统计方法

- [[04_Knowledge_Base/Modeling/01.20260507.Bayesian_Data_Fusion_HIOBF.md|HIOBF 贝叶斯数据融合]]
- [[04_Knowledge_Base/meathod/核函数：Reconstructing all-weather remotely sensed air temperature via a kernel-based temporal filling and bias correction (KTF-BC) framework.md|KTF-BC：核函数、时序填补与偏差校正]]
- **待完善 · 空白页**：[[04_Knowledge_Base/Modeling/GLM_AED.md|GLM-AED]]。

### 水质与水生态

- **待完善 · 空白页**：[[04_Knowledge_Base/Lake_Water_Quality/Nutrients.md|营养盐]]。
- 溶解氧、叶绿素、藻华及水生植被等独立专题尚未建立；相关数据先从 [[#03. 数据说明|数据说明]] 查找。

科学写作方法统一见 [[#04. 写作入口|写作入口]]，不与论文草稿混列。

## 03. 数据说明

### 已有说明

- [[08_Data_Documentation/WaterQuality_Dataset.md|WaterQuality 数据仓库总览]]：数据来源、目录、变量与本地路径说明；内容更新截至该页记录日期，使用前核对实际数据版本。

### 待完善的数据说明页

以下页面目前只有说明框架，尚不能作为完整的数据使用指南。

| 数据说明 | 需要补充 |
| --- | --- |
| [[08_Data_Documentation/HydroLAKES.md\|HydroLAKES]] | 数据路径、版本、湖泊标识与属性字段 |
| [[08_Data_Documentation/CMIP6.md\|CMIP6]] | 模式、情景、变量、时空范围与提取流程 |
| [[08_Data_Documentation/DOC_Dataset.md\|DOC 数据集]] | 来源、变量单位、时空覆盖与质控流程 |
| [[08_Data_Documentation/DIC_Dataset.md\|DIC 数据集]] | 来源、变量单位、时空覆盖与质控流程 |
| [[08_Data_Documentation/Remote_Sensing_Dataset.md\|遥感数据集]] | 传感器、产品、波段、预处理与匹配规则 |

## 04. 写作入口

### 科学问题与论文论证

- [[04_Knowledge_Base/Writing/20261105-把“获得了什么数据”，写成“这些数据解决了什么问题、改变了什么认识”.md|从“获得数据”到“回答科学问题”]]：组织论文贡献、结果与讨论。
- [[04_Knowledge_Base/Writing/20261106-驱动解释大多依赖观测关联.md|驱动解释：观测关联与因果证据的边界]]：区分变化发现、统计关联与机制归因。

### 论文、基金与报告正文

当前未设置 `09_Writing/` 目录，不保留 DOC/DIC 论文、GLM-AED 申请书等不存在的草稿链接。已有写作经验继续放在知识页；正式正文产生后再建立对应写作页。

起草时可使用 [[10_Templates/Paper_Section_Template.md|论文与写作页面模板]]。

## 05. 常用工具

- **GEE**：[[07_Skills/GEE/Developer_Guides.md|开发指南]] · [[07_Skills/GEE/Tutorials.md|完整教程]] · [[07_Skills/GEE/Python_Notes.md|Python 使用笔记]]
- **Git**：[[07_Skills/Git/01.20260522.Git_Commands.md|常用命令]] · [[07_Skills/Git/20260828_GitHub_CLI_Gh_Usage.md|GitHub CLI 使用与 push 实践]] · [[07_Skills/Git/20260915git冲突解决.md|冲突处理笔记]]
- **Python 环境**：[[07_Skills/Python/20260828_Uv_CLI_Project_Env_Management.md|uv 项目与环境管理]]
- **Linux 与远程计算**：[[07_Skills/Linux/20260909Linux基本知识.md|Linux 基础]] · [[07_Skills/Linux/20260908_Linux_Command_Line.md|命令行速查]] · [[07_Skills/Linux/20260910连接jupyter内核.md|连接 Jupyter 内核]]
- **知识库维护**：[[07_Skills/MD/20260508_Markdown_Obsidian_Rules.md|Markdown 与 Obsidian 使用规则]]
- **其他工具参考**：[[07_Skills/Opencode/01.20260525.OpenCode_Skills.md|OpenCode 技能笔记]]

## 06. 常用模板

- **科研项目**：[[10_Templates/Project_Template.md|项目模板]]
- **文献阅读**：[[10_Templates/Literature_Note_Template.md|文献整理模板]] · [[10_Templates/读书笔记模板.md|读书笔记模板]]
- **科学写作**：[[10_Templates/Paper_Section_Template.md|论文与写作页面模板]]
- **方法与经验**：[[10_Templates/Web_Learning_Template.md|网页学习模板]] · [[10_Templates/Code_Debug_Template.md|代码问题模板]] · [[10_Templates/学习笔记模板系统.md|学习笔记模板]]
- **阶段复盘**：[[10_Templates/周报模板.md|周报模板]] · [[10_Templates/每日笔记模板.md|每日笔记模板]]

> 文献结论与方法经验整理进对应知识页；研究推进写入项目页；操作过程只追加到总日志。日记用于个人反思，不替代总日志。

## 07. 待处理任务

### 原有研究与整理任务

保留原 Index 的全部未完成任务；是否仍需推进、优先级如何，待实际工作时确认。

- [ ] 整理最近的 DOC 文献
- [ ] 完善 DIC 论文讨论部分
- [ ] 整理 GLM-AED 项目申请书
- [ ] 记录 Python 数据处理报错
- [ ] 完善 03_Projects 下项目页面
- [ ] 完善 09_Writing 下论文和段落
- [ ] 完善 04_Knowledge_Base 下其他主题（水质、统计等）

### 知识库维护

- [ ] 确认实际在研项目及状态，需要时再建立独立项目页。
- [ ] 按实际使用顺序补充 5 个仅有框架的数据说明页。
- [ ] 补充营养盐、GLM-AED 空白页，再将其作为正式知识入口。
- [ ] 核实旧索引中 Liu 等（2024）湖泊有机碳储量论文 PDF 的实际位置，再补回原始材料链接。

## 08. 兴趣与其他

- [[07_Skills/SAN14/01.20260601_RTK14_Hero_Analysis.md|三国志14：武将分析]]
- [[07_Skills/SAN14/02.20260601_RTK14_LianXie_Team_Building.md|三国志14：连携与组队]]

## 09. 索引维护

- **只链接已有文件**：未建页面用文字说明，不用失效链接占位。
- **主题导航不等于文件目录**：允许按研究用途归类，保留文件的实际路径。
- **状态明确**：空白页、模板框架与已有正文分开；不凭笔记标题推断项目进度。
- **原始材料按来源进入**：通过正式笔记中的来源与证据查找附件，不在首页堆砌 PDF。
- **更新范围**：重要页面新增或变更时更新本页；具体操作统一追加到 [[01_Log/Log.md|总日志]]。

### 修改记录

- 2026-12-29：新增湖泊碳酸盐体系（碱度、pH 与 DIC）入口。
- 2026-12-28：按“科研工作首页”重构；移除或替换 38 个无法解析的旧链接目标，补充已有重要笔记，区分正文、空白页与数据说明框架，保留原有未完成任务；未移动或重命名文件。
- 2026-05-08：重构 Index.md，使其与当时文件结构一致。
- 2026-05-07：创建初始索引。
