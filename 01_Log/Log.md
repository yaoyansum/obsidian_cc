# Log

这个文件用于记录所有操作过程、研究推进、代码问题、文献整理和写作修改记录。

---

## 2026-05-07

### 今日目标

- 根据 CLAUDE.zh-CN.md 创建知识库目录结构

### 操作记录

#### 1. 创建知识库目录结构

根据 `CLAUDE.zh-CN.md` 中的目录结构定义，创建了完整的 Obsidian 知识库目录体系，包括 00_Index 到 99_Raw_Data 共 12 个顶层目录及其子目录，并创建了初始的 Index.md 入口页面。

### 后续任务

- [ ] 完善各目录下的初始页面内容

---

## [2026-05-25] data-doc | 新建 WaterQuality 数据仓库总览 | 探索 K:\WaterQuality 全目录结构并写入 08_Data_Documentation

## [2026-05-07]  knowledge | cole2007 vs Tran2009
## [2026-05-07] index | 创建 Index.md | 初始化总索引入口

## [2026-05-07] knowledge | 湖泊DIC研究总结 | 从旧库迁移到 04_Knowledge_Base/Lake_Carbon/

## [2026-05-07] literature | 全球湖泊DOC系统文献梳理 | 从旧库迁移到 05_Literature/By_Topic/Lake_Carbon/DOC/

## [2026-05-07] knowledge | 湖泊溶解有机碳研究综述 | 从旧库迁移到 04_Knowledge_Base/Lake_Carbon/

## [2026-05-07] knowledge | 大气校正原理、方法总述、6SV参数 | 从旧库迁移到 04_Knowledge_Base/Remote_Sensing/

## [2026-05-07] skill | ENVI-SNAP-SEADAS大气校正、OLCI大气校正实践 | 从旧库迁移到 06_Skills/GIS_RS/

## [2026-05-07] skill | Markdown基础语法与Obsidian技巧 | 从旧库迁移到 06_Skills/AI_Tools/Obsidian/

## [2026-05-07] archive | 亲密关系课外书 | 迁移到 11_Archive/Old_Notes/

## [2026-05-07] lint | 旧目录迁移完成 | 已将 01-TP、02-记录、03-知识库、04-课外书 的内容迁移到新目录结构，删除旧目录冗余文件

## [2026-05-20] knowledge | QAA_Landsat | 创建 QAA 在 Landsat 上的应用知识页（Lee 2016 vs Wei 2019 对比），含详细公式 + 数值示例
## [2026-05-20] knowledge | QAA_Landsat | 应要求重写为逐步骤详细流程 + 数值示例
## [2026-05-20] knowledge | QAA_Landsat | 创建 QAA_Landsat_Lee_vs_Wei.pptx (18页, 浅蓝色系)
## [2026-05-20] index | 更新 Index.md | 添加 QAA_Landsat 入口

## [2026-05-08] index | 重构 Index.md | 使索引与实际文件结构一致

**重构内容：**

1. **简化快速入口**：只保留最重要的页面，移除了不存在的项目、写作、技能等链接

2. **统一页面链接格式**：所有链接使用完整文件名，确保 Obsidian 能正确识别

3. **重新组织分类结构**：
   - 当前重点项目 → 只列出实际存在的项目
   - 专业知识库 → 按领域分类，只列出实际存在的页面
   - 数据说明 → 只列出实际存在的数据说明页
   - 写作 → 只列出实际存在的写作页
   - 常用模板 → 只列出实际存在的模板

4. **移除不存在的内容**：
   - 删除了 05_Literature、06_Skills、07_Code_and_Debug 等不存在或为空的目录
   - 删除了未实际创建的项目（Lake_DOC_Global_Change、Lake_DIC_Global_Change 等）
   - 删除了不存在的写作页和技能页

5. **添加原始材料入口**：在待处理前添加 99_Raw_Data 入口

6. **添加更新日志**：记录本次重构的时间线

**实际存在的页面统计：**
- 知识库：9 个文件
- 数据说明：5 个文件
- 模板：9 个文件
- 日记：3 个文件
- 原始材料：1 个 PDF

**待完善：**
- [ ] 创建实际的项目页面（Lake_DOC_Global_Change、Lake_DIC_Global_Change 等）
- [ ] 创建实际的论文和段落库页面
- [ ] 创建其他知识领域的页面（水质、统计等）
- [ ] 填充数据说明页的具体内容

---

## [2026-05-22] skill | 创建 07_Skills/Git | 记录 Git 常用命令与技巧，更新 Index.md

## [2026-05-25] skill | 创建 07_Skills 技能索引 | 汇总 27 项 OpenCode 技能并更新 Index.md

## [2026-06-01] knowledge | 三国志14 连携关系 | 创建 07_Skills/20260601_RTK14_LianXie_Team_Building.md，覆盖蜀/魏/吴/他势力连携关系与组队推荐，更新 Index.md

## [2026-06-01] knowledge | 三国志14 武将个人分析 | 创建 07_Skills/20260601_RTK14_Hero_Analysis.md，涵盖 S/A/B 级主力战将的五维、个性、战法、连携网及优势总结，更新 Index.md

## [2026-08-28] skill | GitHub CLI (gh) 使用与 push 实践 | 新建 07_Skills/Git/20260828_GitHub_CLI_Gh_Usage.md，覆盖 gh v2.98.0 安装/认证/repo/issue/PR/clone/fork/search/release/workflow/api 全流程及与 git push 关系辨析，更新 Index.md 并推送至 origin/main

## [2026-08-28] skill | uv 命令行与项目/环境管理技巧 | 新建 07_Skills/Python/20260828_Uv_CLI_Project_Env_Management.md，覆盖 uv 0.11.21 的 python/venv/pip/tool/init/add/sync/lock/run/build/workspace/cache 全流程、镜像/配置、科研实战与 Cheatsheet，更新 Index.md 并推送至 origin/main

## [2026-05-08] knowledge | Markdown 与 Obsidian 使用规则 | 创建 20260508_Markdown_Obsidian_Rules.md，包含 Markdown 语法、Obsidian 专用语法、文件命名、文档结构、链接引用、日志更新等规范

## 2026-12-23

### query | 当前文档 API Key 上传核查

- 检查对象：[[02_Diary/Weekly/2026-09-07-W37.md]]，由 Obsidian 当前打开的文档确定。
- GitHub API 确认 `yaoyansum/obsidian_cc` 为公开仓库；成功 fetch 后，确认该文档提交 `a1cb4746fece92ebc25a5ab9fd28789affd36403` 已包含于 `origin/main`。
- GitHub `main` 文档内容与本地一致，文件 blob 为 `559b3f65b636656bb90a3200f3e0f3c9552f71e3`。
- 当前文本、可达历史中该路径跟随重命名查得的唯一修改提交版本、GitHub 当前版本均未发现 API Key 字段、常见密钥格式或长度至少 32 字符的连续令牌。结论仅适用于本次文档文本检查，不覆盖嵌入图片、链接文件、其他配置及不可达/已删除远端历史。
- 本次未输出密钥，未提交或推送任何修改；仅追加本地核查日志。

## 2026-12-28

### knowledge | 修正湖泊碳埋藏文档公式

- 修改文档：[[08.20261228.湖泊碳埋藏]]。
- 将行内与独立公式分别统一为 Obsidian 支持的 `$...$` 与 `$$...$$` 格式。
- 按原文给定单位校正 OCBR、MAR、沉积物有机碳储量及分层求和公式，补充面积换算系数 $10^{4}$，统一使用小数形式的有机碳质量分数。
- 复算储量示例，结果为 $2.5\times10^{11}$ g C，即 $2.5\times10^{8}$ kg C、250,000 t C；明确全湖与全球估算使用面积加权平均埋藏速率及匹配的面积单位。
- 本次为原文公式排版、量纲及算术修正，未新增文献结论，未更改文档名称或位置。

### index | 重构科研工作首页

- 更新 [[00_Index/Index.md|唯一总索引]]，按快速入口、研究与项目、专业知识、数据、写作、工具、模板、任务、兴趣与索引维护组织导航。
- 原索引包含 38 个无法解析的不同链接目标；已移除或替换失效入口，原缺失 PDF 转入待核实任务，未创建占位文件。
- 补入已有的 POC 遥感、碳埋藏、温室气体计算、GEE、核函数方法及科学写作笔记；按实际用途归类，保留原文件路径。
- 明确区分已有正文、5 个仅有框架的数据说明页，以及营养盐、GLM-AED 两个空白页；不将研究主题误标为已启动项目。
- 保留原 Index 的全部 7 个未完成任务，新增 4 项维护任务；保留原有索引修改记录。
- 通过 Obsidian 元数据检查全部 67 处链接及页内锚点，无失效入口，二级标题无重复；索引共有 11 项未完成任务。
- 本次仅重写 Index 并追加总日志，未移动、重命名或删除其他文件，未提交或推送 Git。

## 2026-12-29

### knowledge | 整理湖泊碳酸盐体系理论

- 新建 [[09.20261229_Aquatic_Chemistry_Carbonate_System|湖泊碳酸盐体系：碱度、pH 与 DIC]]，按《Aquatic Chemistry》第 3 版目录组织理论，补充淡水分压估算公式、数值算例与适用边界；已核对章节目录，未逐页核读原章。
- 将笔记加入 [[00_Index/Index.md|总索引]]，关联湖泊 DIC 研究总结和温室气体计算表。

### knowledge | 补全碳酸盐平衡算例

- 在 [[09.20261229_Aquatic_Chemistry_Carbonate_System|湖泊碳酸盐体系：碱度、pH 与 DIC]] 中保留原计算公式、符号和单位，补全 pH 7.30 与 8.30 两组的碱度方程推导、代入、单位换算及回代验算。
- 补充总碱度公式中隐含的质子当量换算，明确 eq/L 与 mol C/L 的量纲关系及毫单位换算。
- 补明总碱度可按 mol/L 表示，但须注明计量对象为质子当量。

### knowledge | 整理《Aquatic Chemistry》其他湖泊水化学理论

- 新建 [[10.20261229_Aquatic_Chemistry_Lake_Processes|湖泊水化学重点理论]]，整理七项理论的章节定位、关键公式与单位、湖泊观测判据，并复算气体通量、饱和指数和混合算例；已核对章节目录，未逐页核读原章。
- 与碳酸盐体系笔记交叉链接，并添加到 [[00_Index/Index.md|总索引]]。

## [2026-12-29] log | 更新命名说明 | 新建 Markdown 页面采用序号.日期_主题格式
