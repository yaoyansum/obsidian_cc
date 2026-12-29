---
type: knowledge
title: 湖泊碳酸盐体系：碱度、pH 与溶解无机碳
domain: lake_carbon
created: 2026-12-29
last_updated: 2026-12-29
confidence: high
related:
  - "[[04_Knowledge_Base/Lake_Carbon/01.20260504.湖泊DIC研究总结.md]]"
  - "[[04_Knowledge_Base/Lake_Carbon/07.20260918.温室气体计算表.md]]"
source_files: []
source_count: 4
---

# 湖泊碳酸盐体系：碱度、pH 与溶解无机碳

> **pH** 描述当前的酸碱状态，**总碱度（TA）**描述水样能中和多少强酸，**溶解无机碳（DIC）**描述水中有多少碳酸体系无机碳。三者相互约束，但不可互换。仅有 CO₂ 进出时，pH 和 DIC 可以显著变化，TA 却不必改变。

**阅读范围**：以 Stumm & Morgan《Aquatic Chemistry》第 3 版的酸碱平衡、溶解 CO₂ 和碳酸盐矿物章节为框架。本次核对了版本与章节目录，未逐页核读相关原章；下文是理论综合，非原文摘录。测量规范及湖泊应用另引 USGS 和实测研究。

## 定义

| 量 | 含义 | 常用表达 |
| --- | --- | --- |
| pH | 氢离子活度的负对数，$\mathrm{pH}=-\log_{10}a_{\mathrm H^+}$。pH 下降 1 单位，氢离子活度增大 10 倍 | 无量纲；记录测量温度，必要时注明 pH 标度 |
| 总碱度 $\mathrm{TA}$ | 相对于规定质子参考态的净受质子能力，通过强酸滴定估计；不是 pH，也不等于碳酸氢根浓度 | meq/L、µeq/L 或 mg/L as CaCO₃；1 meq/L ≈ 50.04 mg/L as CaCO₃ |
| DIC（$C_T$） | $[\mathrm{CO_2^*}]+[\mathrm{HCO_3^-}]+[\mathrm{CO_3^{2-}}]$。其中 $\mathrm{CO_2^*}=\mathrm{CO_2(aq)}+\mathrm{H_2CO_3}$ | mmol C/L 或 mg C/L；1 mmol C/L ≈ 12.01 mg C/L |
| $p\mathrm{CO_2}$ | 与水中分子态 CO₂ 平衡的气相分压；水体在采样时不一定与实际大气达到该平衡 | µatm、Pa 或 atm；注意 ppm（摩尔分数）与 µatm（分压）不是同一量 |

## 核心机制

### 1. 酸碱平衡决定 DIC 的形态，不单独决定总量

$$
\mathrm{CO_2^*\rightleftharpoons H^++HCO_3^-},\qquad
\mathrm{HCO_3^-\rightleftharpoons H^++CO_3^{2-}}
$$

令 $h=10^{-\mathrm{pH}}$，$K_1,K_2$ 取与温度、水样基质和 pH 标度相匹配的解离常数。在稀淡水、活度系数近似为 1 的条件下，各形态占 DIC 的比例为：

$$
D=h^2+K_1h+K_1K_2,\qquad
\alpha_0=\frac{h^2}{D},\quad
\alpha_1=\frac{K_1h}{D},\quad
\alpha_2=\frac{K_1K_2}{D}
$$

每种形态的浓度为 $\alpha_i C_T$。25 °C 稀淡水中，$pK_1\approx6.35$、$pK_2\approx10.33$：低于 $pK_1$ 时 $\mathrm{CO_2^*}$ 占优，两者之间通常以 $\mathrm{HCO_3^-}$ 为主，高于 $pK_2$ 时 $\mathrm{CO_3^{2-}}$ 占优；在各 $pK$ 处，对应的两个相邻形态浓度近似相等。**pH 可以用来算比例，但测了 pH 不等于测了 DIC。**

### 2. 总碱度是质子收支，不是缓冲强度

$$
\mathrm{TA}=[\mathrm{HCO_3^-}]+2[\mathrm{CO_3^{2-}}]+[\mathrm{OH^-}]-[\mathrm{H^+}]+A_{\mathrm{other}}
$$

$A_{\mathrm{other}}$ 表示同一参考态下有机酸盐、磷酸盐、硅酸盐、氨、硫化物等的净贡献，实际要看水样组成。以 $\mathrm{CO_2^*}$ 为碳酸体系的质子参考态，1 mol $\mathrm{HCO_3^-}$ 可接受 1 mol $\mathrm{H^+}$，1 mol $\mathrm{CO_3^{2-}}$ 可接受 2 mol，因此系数分别为 1 和 2；$\mathrm{CO_2^*}$ 不直接贡献碱度。仅当 $\mathrm{HCO_3^-}$ 占主导，且其他项相对较小时，TA（meq/L）与 DIC（mmol C/L）的**数值**才可近似相等。

**缓冲强度**是给定条件下使 pH 改变一个单位所需添加的强酸或强碱当量，是随 pH 变化的局部量。TA 则是相对于参考态的容量。比较缓冲强度时，需说明是否允许 CO₂ 交换；不能仅凭 TA 把开放体系和封闭体系的 pH 响应视为相同。

### 3. 先定边界条件，再解 pH、DIC 和分压

- **对 CO₂ 封闭**：不与外界交换碳，且无生物反应和碳酸盐相变时，$C_T$ 固定。加少量强酸使 TA 降低、pH 下降，但 DIC 在重新分配形态时不变；这里忽略加液稀释。密闭瓶若有顶空，则守恒的是**液相与顶空气相的总无机碳**，而非水相 DIC 单独守恒。
- **对 CO₂ 开放**：单纯溶入或逸出 CO₂ 改变 $C_T$ 和 pH，不改变 TA。只有在假定水气达到平衡时，才能用大气 $p\mathrm{CO_2}$ 作边界；湖水存在过饱和或欠饱和时，不应用大气值替代水体分压。
- **与碳酸盐矿物交换**：$\mathrm{CaCO_3(s)\rightleftharpoons Ca^{2+}+CO_3^{2-}}$。每溶解 1 mol 方解石，矿物反应本身向水相增加 1 mol DIC 和 2 eq TA；沉淀相反。若同时发生 CO₂ 进入或逸出，还要单独计入气体碳收支。

亨利定律在低压近似下给出 $[\mathrm{CO_2^*}]=K_0\,p\mathrm{CO_2}$，25 °C 稀淡水中 $K_0\approx0.034$ mol L⁻¹ atm⁻¹。方解石饱和度可用 $\Omega=a_{\mathrm{Ca^{2+}}}a_{\mathrm{CO_3^{2-}}}/K_{sp}$ 表示：$\Omega>1$ 为过饱和，$\Omega<1$ 为欠饱和，$\Omega=1$ 为平衡。但有沉淀或溶解的热力学趋势，不等于已经发生或知道其速率；成核、矿物表面和水体停留时间都重要。

## 影响因素

以下为体积近似不变、其他过程相互分离时的方向。在真实湖泊中，多种过程可能同时发生。

| 过程 | DIC | TA | 判读线索 |
| --- | --- | --- | --- |
| CO₂ 溶入水体或逸出 | 溶入增加；逸出减少 | 不变 | 溶入使 pH 降低，逸出使 pH 升高 |
| 光合固定 / 呼吸矿化 | 光合减少；呼吸增加 | 只计碳转化时近似不变 | 营养盐吸收、硝化及其他氧化还原反应可额外改变 TA |
| 方解石溶解 / 沉淀 | 每 mol 矿物 +1 / −1 mol C | 每 mol 矿物 +2 / −2 eq | 联合看 Ca²⁺、DIC、TA 与饱和度，不用 pH 单独归因 |
| 强酸加入 / 硝化 | 封闭条件下，强酸加入不直接改变 DIC；后续逸气可降低 DIC | 消耗 | 完全硝化每氧化 1 mol $\mathrm{NH_4^+}$ 净生成约 2 mol $\mathrm{H^+}$，其他反应另计 |
| 蒸发、稀释与混合 | 可能浓缩或稀释 | 可能浓缩或稀释 | 无反应时按质量与体积做收支；pH 和分压不能直接作线性混合 |

**流域风化和湖内溶解应分开记账。** 对于由 CO₂ 驱动的方解石溶解，净式为 $\mathrm{CaCO_3+CO_2+H_2O\rightarrow Ca^{2+}+2HCO_3^-}$。生成的两份碳酸氢根碳中，一份来自矿物，另一份来自参与反应的 CO₂；如果这份 CO₂ 原本已在水中，水相净增的 DIC 仍只有 1 份。仅凭高 DIC 或高 TA，不能判断湖泊是碳汇还是碳源。

## 应用场景

### 用 pH + TA 估算 DIC 和 CO₂

当非碳酸盐碱度可以忽略，或已独立估计时，可将上式重排为：

$$
C_T=\frac{\mathrm{TA}-A_{\mathrm{other}}-[\mathrm{OH^-}]+[\mathrm{H^+}]}{\alpha_1+2\alpha_2},\qquad
p\mathrm{CO_2}=\frac{\alpha_0 C_T}{K_0}
$$

计算时 TA 用 eq/L、浓度用 mol/L、$K_0$ 用 mol L⁻¹ atm⁻¹，则 $p\mathrm{CO_2}$ 得到 atm。在稀淡水近似下，用 $[\mathrm{H^+}]\simeq h$、$[\mathrm{OH^-}]\simeq K_w/h$。酸性水中 $\alpha_1+2\alpha_2$ 较小，将非碳酸盐碱度误当作碳酸盐碱度，容易把 DIC 和分压推高。Abril 等（2015）用直接测量证实了这一问题在酸性、富有机质淡水中的重要性。

#### 从总碱度式推到计算式

先把 $[\mathrm{HCO_3^-}]=\alpha_1 C_T$ 和 $[\mathrm{CO_3^{2-}}]=\alpha_2 C_T$ 代入总碱度式，再合并并移项：

$$
\begin{aligned}
\mathrm{TA}
&=\alpha_1 C_T+2\alpha_2 C_T+[\mathrm{OH^-}]-[\mathrm{H^+}]+A_{\mathrm{other}}\\
&=(\alpha_1+2\alpha_2)C_T+[\mathrm{OH^-}]-[\mathrm{H^+}]+A_{\mathrm{other}}\\
\mathrm{TA}-A_{\mathrm{other}}-[\mathrm{OH^-}]+[\mathrm{H^+}]
&=(\alpha_1+2\alpha_2)C_T
\end{aligned}
$$

因此先从 TA 中扣除非碳酸盐碱度和水的净贡献，再除以每摩尔 DIC 对应的碳酸盐碱度 $\alpha_1+2\alpha_2$。分母中的系数 1 和 2 分别对应 $\mathrm{HCO_3^-}$ 和 $\mathrm{CO_3^{2-}}$ 的质子当量；$\mathrm{CO_2^*}$ 不直接提供碱度。最后由 $[\mathrm{CO_2^*}]=\alpha_0 C_T$ 和亨利定律求分压。

#### 单位为什么能换算？

- **分子全部换成 eq/L 后才相加减。** $1\ \mathrm{eq}$ 在这里表示 $1\ \mathrm{mol}$ 的质子当量。$1\ \mathrm{mol}$ 的 $\mathrm{OH^-}$ 可中和 $1\ \mathrm{mol}$ 的 $\mathrm{H^+}$，故其碱度贡献为正；$\mathrm{H^+}$ 本身消耗碱度，贡献为负。原式中的 $+[\mathrm{OH^-}]-[\mathrm{H^+}]$ 省略了两项各自乘以 $1\ \mathrm{eq/mol}$ 的步骤。例：$1.9953\times10^{-7}\ \mathrm{mol/L}\times1\ \mathrm{eq/mol}=1.9953\times10^{-7}\ \mathrm{eq/L}$。数字不变，但计量含义变了。
- **分母把当量换回碳的物质的量。** $\alpha_i$ 本身无量纲，但在 $\alpha_1+2\alpha_2$ 中，隐含的系数分别是 $1\ \mathrm{eq/mol\ C}$ 和 $2\ \mathrm{eq/mol\ C}$。因此整个分母表示每摩尔 DIC 提供的碳酸盐碱度，按 $\mathrm{eq/mol\ C}$ 计。

$$
\frac{\mathrm{eq/L}}{\mathrm{eq/(mol\ C)}}=\mathrm{mol\ C/L},\qquad
2.22196\times10^{-3}\ \mathrm{mol\ C/L}=2.22196\ \mathrm{mmol\ C/L}
$$

若分子各项从一开始就**统一**用 meq/L（包括把两种离子的浓度先换为 mmol/L，再按 $1\ \mathrm{meq/mmol}$ 折算），用同一个分母数值即可直接得到 mmol C/L，因为 $1\ \mathrm{eq/mol\ C}=1\ \mathrm{meq/mmol\ C}$。不能把 TA 的 meq/L 数值直接与离子的 mol/L 数值相减。

**TA 也可写成 mol/L，但应注明是每升的质子当量。** $1\ \mathrm{eq/L}=1\ \mathrm{mol\ H^+\ equivalent/L}$，所以 $2.00\ \mathrm{meq/L}$ 可写成 $2.00\ \mathrm{mmol\ H^+\ equivalent/L}$。这既不是水中游离 $\mathrm{H^+}$ 的浓度，也不是碳酸盐组分的浓度。比如 $1\ \mathrm{mmol/L}$ 的 $\mathrm{CO_3^{2-}}$ 对 TA 的贡献是 $2\ \mathrm{meq/L}$，但它对 DIC 的贡献只有 $1\ \mathrm{mmol\ C/L}$。表头或数据字典宜保留 `TA (meq/L)`，或明确写 `TA (mmol H⁺ equivalents/L)`。

#### 算例：同样的 TA，比较 pH 7.30 与 8.30

**已知条件（非实测）**：25 °C 稀淡水，$\mathrm{TA}=2.00\ \mathrm{meq/L}=2.00\times10^{-3}\ \mathrm{eq/L}$，$A_{\mathrm{other}}=0$。计算沿用上文单位：TA 用 eq/L，溶解组分用 mol/L（$C_T$ 为 mol C/L），$K_0$ 用 mol L⁻¹ atm⁻¹，所得 $p\mathrm{CO_2}$ 为 atm。中间量保留多位，最后才四舍五入。

$$
K_1=10^{-6.35}\approx4.467\times10^{-7},\quad
K_2=10^{-10.33}\approx4.677\times10^{-11},\quad
K_w=10^{-14.00},\quad
K_0=0.034\ \mathrm{mol\,L^{-1}\,atm^{-1}}
$$

**第 1 步｜由 pH 求 $h$、$[\mathrm{H^+}]$ 和 $[\mathrm{OH^-}]$。** $h=10^{-\mathrm{pH}}$ 为无量纲活度；在此稀淡水近似下，$[\mathrm{H^+}]$ 以 mol/L 表示时数值约为 $h$，$[\mathrm{OH^-}]$ 数值约为 $K_w/h$。

| 量 | pH 7.30 | pH 8.30 |
| --- | ---: | ---: |
| $h=10^{-\mathrm{pH}}$ | $10^{-7.30}=5.0119\times10^{-8}$ | $10^{-8.30}=5.0119\times10^{-9}$ |
| $[\mathrm{H^+}]$（mol/L） | $5.0119\times10^{-8}$ | $5.0119\times10^{-9}$ |
| $[\mathrm{OH^-}]$（mol/L） | $10^{-14}/(5.0119\times10^{-8})=1.9953\times10^{-7}$ | $10^{-14}/(5.0119\times10^{-9})=1.9953\times10^{-6}$ |

**第 2 步｜计算 $D$ 和三种形态的比例。** 前三项相加得到 $D$，每一项再除以 $D$ 得到对应的 $\alpha_i$。以 pH 7.30 的 $\alpha_0$ 为例，$\alpha_0=(2.51189\times10^{-15})/(2.49200\times10^{-14})=0.10079805$，即约 10.1%。

| 量 | pH 7.30 | pH 8.30 |
| --- | ---: | ---: |
| $h^2$ | $2.51189\times10^{-15}$ | $2.51189\times10^{-17}$ |
| $K_1h$ | $2.23872\times10^{-14}$ | $2.23872\times10^{-15}$ |
| $K_1K_2$ | $2.08930\times10^{-17}$ | $2.08930\times10^{-17}$ |
| $D=h^2+K_1h+K_1K_2$ | $2.49200\times10^{-14}$ | $2.28473\times10^{-15}$ |
| $\alpha_0=h^2/D$ | 0.10079805 | 0.01099422 |
| $\alpha_1=K_1h/D$ | 0.89836355 | 0.97986118 |
| $\alpha_2=K_1K_2/D$ | 0.00083840 | 0.00914460 |

**第 3 步｜代入总碱度，求 $C_T$。** 分子各项按质子当量计为 eq/L；这里的 $[\mathrm{OH^-}]$ 与 $[\mathrm{H^+}]$ 每摩尔均对应 1 eq。以下只省略了为零的 $A_{\mathrm{other}}$ 项：

$$
\begin{aligned}
C_T\ (\mathrm{pH}\ 7.30)
&=\frac{2.00\times10^{-3}-1.9953\times10^{-7}+5.0119\times10^{-8}}
{0.89836355+2(0.00083840)}\\
&\approx\frac{1.9998506\times10^{-3}}{0.90004035}
=2.22196\times10^{-3}\ \mathrm{mol\,C/L}
\approx2.22\ \mathrm{mmol\,C/L}\\[4pt]
C_T\ (\mathrm{pH}\ 8.30)
&=\frac{2.00\times10^{-3}-1.9953\times10^{-6}+5.0119\times10^{-9}}
{0.97986118+2(0.00914460)}\\
&\approx\frac{1.9980097\times10^{-3}}{0.99815037}
=2.00171\times10^{-3}\ \mathrm{mol\,C/L}
\approx2.00\ \mathrm{mmol\,C/L}
\end{aligned}
$$

**第 4 步｜计算三种组分，再用 $[\mathrm{CO_2^*}]$ 求分压。** 每一组分的浓度都用 $\alpha_i C_T$；分压只取 $[\mathrm{CO_2^*}]$，不能把 $C_T$ 直接除以 $K_0$。

| 量 | pH 7.30 | pH 8.30 |
| --- | ---: | ---: |
| $[\mathrm{CO_2^*}]=\alpha_0 C_T$（mol/L） | $2.23969\times10^{-4}$ | $2.20073\times10^{-5}$ |
| $[\mathrm{HCO_3^-}]=\alpha_1 C_T$（mol/L） | $1.99612\times10^{-3}$ | $1.96140\times10^{-3}$ |
| $[\mathrm{CO_3^{2-}}]=\alpha_2 C_T$（mol/L） | $1.86289\times10^{-6}$ | $1.83049\times10^{-5}$ |
| $p\mathrm{CO_2}=[\mathrm{CO_2^*}]/K_0$（atm） | $(2.23969\times10^{-4})/0.034\approx6.58732\times10^{-3}$ | $(2.20073\times10^{-5})/0.034\approx6.47273\times10^{-4}$ |
| $p\mathrm{CO_2}$（µatm，atm 数值乘 $10^6$） | 约 6,590 | 约 647 |

**回代检查**：两组均有 $\alpha_0+\alpha_1+\alpha_2\approx1$，三种组分浓度之和等于 $C_T$。以 pH 8.30 为例，按原式回算碱度：

$$
\mathrm{TA}\approx1.96140\times10^{-3}+2(1.83049\times10^{-5})+1.9953\times10^{-6}-5.0119\times10^{-9}
\approx2.00\times10^{-3}\ \mathrm{eq/L}=2.00\ \mathrm{meq/L}
$$

在这个算例中，**以 pH 8.30 时的 DIC 为基准，两种状态的 DIC 相差约 11%，但分压相差约 10 倍**。差别主要来自溶解态 $\mathrm{CO_2^*}$ 的比例从约 1.10% 变为约 10.1%，而不是 DIC 总量变化了 10 倍。

## 与其他概念的关系

- **DIC 与 DOC、POC、CH₄**：DOC 和 POC 是有机碳库，CH₄ 是独立的溶解或气相碳组分；都不直接计入这里定义的 DIC。光合作用、矿化及 CH₄ 氧化可以在这些碳库之间转移碳，所以湖泊碳收支不能只看 DIC。
- **分压与通量**：以水向大气释放为正，扩散 CO₂ 通量可写为 $F=kK_0(p_{\mathrm{water}}-p_{\mathrm{air}})$。分压差只决定该近似下的方向；速率还受气体传输速度 $k$ 控制。换算通量时须统一体积和面积单位。
- **碳同位素**：$\delta^{13}\mathrm C_{\mathrm{DIC}}$ 可辅助追踪来源和过程；不同无机碳形态之间存在同位素分馏，气体交换、光合与呼吸也会改变信号。不能只凭一个同位素值把变化归因于某一碳源（原书 §4.9 为延伸阅读）。

## 在我研究中的用途

1. **测量和质控**：同深度、同时间记录原位 pH、水温、电导率或盐度。滴定记录样品是否过滤、滴定方法及单位。USGS 口径下，碱度为过滤样品测值，酸中和容量（ANC）为未过滤样品测值；跨数据集不要默认二者可互换。低碱度样品宜参考 Gran 滴定方法，不把固定 pH 终点当成通用方案。
2. **选择反演方法**：在碳酸盐碱度占优、pH 测量可靠的稀淡水，才用 pH + TA 估算，并用少量实测 DIC 或 $p\mathrm{CO_2}$ 交叉核查。酸性、高 DOC、低碱度湖泊，优先直接测 $p\mathrm{CO_2}$ 或 DIC（按目标变量选择）；盐湖或高离子强度水样应使用匹配的活度模型、平衡常数和 pH 标度，避免套用本页常数。
3. **解释剖面和时间序列**：例如底层 DIC 和 CO₂ 增加、pH 下降而 TA 近似稳定，符合呼吸积累或 CO₂ 富集；若 TA 与 Ca²⁺同步变化，再检查矿物反应及水源混合。配合温度、溶氧和水文信息判断，不把单一信号当成成因证据。

## 来源与证据

1. Stumm, W. & Morgan, J. J. (1996). *Aquatic Chemistry: Chemical Equilibria and Rates in Natural Waters*, 3rd ed., Wiley. ISBN 978-0-471-51185-4。[出版社版本信息](https://www.wiley.com/en-us/aquatic-chemistry-chemical-equilibria-and-rates-in-natural-waters-3rd-edition-p-9780471511854) · [详细目录](https://earthresources.sakura.ne.jp/er/Book_Index/Rmin_AC.html)。按印刷页定位：第 3 章 §3.4 活度与 pH（p. 97 起）、§§3.6–3.9 形态分布、滴定和缓冲（p. 118 起）；第 4 章 §§4.2–4.6 封闭和开放体系、碱度及 Gran 法（p. 150 起）、§§4.7–4.9 固相、动力学和同位素（p. 186 起）；第 7 章 §7.4 碳酸盐矿物（p. 370 起）。
2. USGS. [Alkalinity and Acid Neutralizing Capacity, National Field Manual A6.6](https://pubs.usgs.gov/publication/twri09A6.6)；配套[碱度形态计算说明](https://water.usgs.gov/water-resources/memos/memo.php?id=2098)。用于滴定口径、计算方法和淡水解离常数。
3. University of Hawai‘i. [Geochemistry, Chapter 6: carbonate equilibria](https://www.soest.hawaii.edu/krubin/GG325/textbook/Chapter06.pdf#page=6)。用于 25 °C 稀水体系的平衡常数与亨利系数。
4. Abril, G. et al. (2015). [Large overestimation of pCO₂ calculated from pH and alkalinity in acidic, organic-rich freshwaters](https://doi.org/10.5194/bg-12-67-2015). *Biogeosciences*, 12, 67–78。用于说明酸性、富有机质淡水中由 pH 与 TA 推算分压的偏差。

## 相关页面

- [[04_Knowledge_Base/Lake_Carbon/01.20260504.湖泊DIC研究总结.md|湖泊 DIC 研究总结]]：空间格局、时间变化及驱动研究。
- [[04_Knowledge_Base/Lake_Carbon/07.20260918.温室气体计算表.md|温室气体计算表]]：顶空法、溶解浓度与分压换算；现场温度和瓶内平衡温度须区分。
