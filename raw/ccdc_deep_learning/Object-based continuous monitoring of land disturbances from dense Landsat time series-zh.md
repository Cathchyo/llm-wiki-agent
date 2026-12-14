# 利用稠密 Landsat 时间序列开展面向对象的土地扰动连续监测

**作者** Su Ye<sup>a,*</sup>、Zhe Zhu<sup>a</sup>、Guofeng Cao<sup>b</sup>

**作者单位**

- <sup>a</sup> 康涅狄格大学自然资源与环境系，美国康涅狄格州斯托尔斯。
- <sup>b</sup> 科罗拉多大学博尔德分校地理系，美国科罗拉多州博尔德。

**通信作者** Su Ye（remotesensingsuy@gmail.com）。

**发表信息** *Remote Sensing of Environment*，287（2023），113462。<https://doi.org/10.1016/j.rse.2023.113462>

编辑 Marie Weiss。

2022 年 7 月 19 日收稿，2023 年 1 月 13 日收到修订稿，2023 年 1 月 16 日录用，2023 年 1 月 27 日在线发表。

0034-4257／© 2023 Elsevier Inc. 保留所有权利。

## 摘要

准确绘制土地扰动发生的时间和位置，是后续扰动表征的前提。本文提出并测试一种将空间视角纳入稠密 Landsat 时间序列分析的新方法，称为「面向对象的土地扰动连续监测」（OB-COLD）。该算法基于这样一个观察：同一扰动事件影响的像元通常在较短时间内同步出现相似的光谱变化。因此，可以将这些同步变化的像元组合成一个空间分析单元，即「变化对象」。OB-COLD 先用逐像元时间序列分析度量历史光谱变化，每隔 60 天生成一张变化幅度快照。然后对每张带时间标记的快照进行面向对象分析，通过过分割和区域合并生成两个层级的变化对象，再根据不同尺度的三个对象级属性判定变化区域，即平均变化幅度、变化前土地覆盖类型和对象大小。最后，依据快照变化图指示的断点，重建各时间分段的模型系数。研究采用美国本土随机抽取的 3000 个参考样地及 8 个 Landsat ARD 瓦片测试算法。精度评估表明，OB-COLD 的生产者精度达到 76.9%，比逐像元时间序列算法 COLD 高 16.3 个百分点，用户精度相近（58.7% 对 57.8%）。定量和定性结果均表明，OB-COLD 能明显减少漏检，尤其是胁迫类扰动。大多数误检（73%）归因于农业活动和气候变率。借助先进的计算基础设施，该算法可以扩展到大规模时空数据集，有潜力作为下一代土地扰动产品的基础检测算法。

**关键词** 土地扰动监测、变化检测、时间序列、面向对象、多尺度影像分析、时空。

## 1. 引言

土地扰动可以定义为在时空上相对离散、破坏生态系统、群落或种群结构的事件，其范围不限于森林（Newman, 2019；White and Pickett, 1985）。据认为，受人类活动和近期气候变暖驱动，全球许多地区记录到土地扰动频率及严重程度上升（Dale et al., 2001；Seidl et al., 2017），对碳循环（Liang et al., 2014；Seidl et al., 2014）、生物多样性（Martínez-Ramos et al., 2016）、水质（Carey et al., 2011）和景观组成（Danneyrolles et al., 2019）造成显著影响。及时、准确地绘制土地扰动事件，对生态学家和森林管理者很重要，有助于认识生态系统与气候的相互作用，改善土地资源管理（Cohen et al., 2016；Rogan and Miller, 2006；Senf et al., 2017；Senf and Seidl, 2021）。遥感技术，尤其是中等分辨率时间序列分析，已广泛用于通过识别偏离自然变率的光谱异常时段来检测多种土地扰动（Coops et al., 2020；Hermosilla et al., 2019；Schug et al., 2018；Villarreal et al., 2016；Yin et al., 2020；Zhu et al., 2019）。基于卫星的扰动调查通常包含两个环节：绘制扰动范围与时间（Cohen et al., 2018；Huang et al., 2010；Zhu et al., 2020），以及表征扰动成因（Baumann et al., 2014；Kennedy et al., 2015；Zhang et al., 2022）、严重程度（Rodman et al., 2021）或恢复（White et al., 2022）。本文关注扰动检测，为后续扰动表征提供基础地图。

已有许多算法利用 Landsat 时间序列绘制扰动（Zhu, 2017）。土地扰动连续监测（COLD）是连续变化检测与分类（CCDC）针对土地扰动制图的一个版本，可用全部可用的 Landsat 4–8 数据（本文称为「稠密时间序列」，Zhu et al., 2020）检测多种土地扰动。COLD 等 CCDC 类算法持续比较模型预测与实测值，当新观测与预测之间的差异持续存在时识别断点（Zhu et al., 2020；Zhu and Woodcock, 2014a）。这些算法已广泛用于制图，包括沿海潮汐湿地动态（Yang et al., 2022）、土地扰动成因（Qiu et al., 2022）、夜间灯光变化（Li et al., 2022）和森林动态（Healey et al., 2018）。

COLD 和 LandTrendr（Kennedy et al., 2010）、BFAST（Verbesselt et al., 2010）、VCT（Huang et al., 2010）等时间序列方法大幅提高了土地变化制图能力。它们以单个像元为独立空间单元，从单像元时间序列捕捉明显的时间异常或断点。其主要缺点是，许多虫害、干旱等细微扰动的光谱变化不明显，低于预设幅度阈值，因而漏检率较高（Cohen et al., 2017；Ye et al., 2021b；Zhu et al., 2019）。就连农业扩张、城市化等造成土地覆盖转变的剧烈扰动，逐像元方法也可能无法完整划出受影响范围。扰动强度、扰动前状况和地形等因素随位置变化，使受扰区域内部的变化不均一。斑块面积和变化相邻性等空间上下文信息可用于辨别细微扰动，并可通过考虑事件引起的光谱变化的空间自相关，提高检测完整性。为将空间信息纳入时间分析，有研究对扰动图做简单空间滤波（Pasquarella et al., 2017；Ye et al., 2021b），但通常只带来小幅改善（Ye et al., 2021b）。更复杂的空间窗口技术先对每幅卫星影像执行邻域运算，再对预处理后的影像运行时间序列算法（Hamunyela et al., 2016；Meng et al., 2021）。例如，Hamunyela 等人（2016）在空间窗口内取植被指数高于第 90 百分位数的邻近像元，用其数值中位数归一化各像元。这种空间归一化可明显减弱后续时间序列中的植被物候噪声，使森林砍伐信号更早可见。该研究面向森林扰动，通过敏感性分析确定窗口大小（Hamunyela et al., 2016）。国家或大陆尺度的通用土地扰动涉及多种覆盖类型、空间格局和范围，单一固定尺寸的窗口可能不足以应对。

面向对象影像分析（OBIA）是按光谱相似性将相邻像元聚为影像对象（IO）、再以对象为分析单元的影像处理框架（Blaschke, 2010）。它可用于影像分类（Dronova et al., 2015；Gudex-Cross et al., 2017；Zhang et al., 2014, 2018）、连续地表参数估计（Laurent et al., 2013；Roelfsema et al., 2014）和全色锐化（Zhang et al., 2021）。影像对象可以表达从有明确含义的景观实体到由相似光谱像元构成的超像元等低层级对象在内的多种现象（Bian, 2007；Csillik, 2017），因此比空间窗口方法更灵活。OBIA 首先在高分辨率（< 5 m）的应用中流行，处于 H 分辨率情形，即目标景观单元远大于分辨单元（Cleve et al., 2008；Holt et al., 2009；Strahler et al., 1986）。由于能够纳入对象大小和纹理等空间属性，后来也用于 Landsat（Duveiller et al., 2008；Jobin et al., 2008；Vieira et al., 2012）及 Sentinel-2（Belgiu and Csillik, 2018；Djerriri et al., 2020）等中等分辨率影像。这些研究主要进行土地覆盖分类，把对象定义为景观实体。土地扰动既改变景观单元的生物物理属性，也经常改变空间边界。因此，除非目标景观在变化过程中边界保持不变（如 Yin et al., 2018），以土地覆盖对象为基础的面向对象方法很难直接用于土地扰动制图。

另一种做法是以「变化对象」为分析单元。扰动事件改变土地状况、组成、土壤属性或覆盖类型，其影响常被视为时空上连续的过程（Kimmins, 2004）。若一个像元出现扰动相关的光谱变化，邻近像元也可能同步出现相似变化，共同构成变化对象。这一定义可以应对对象边界随时间变化的问题，并将对象大小、变化前土地类型等对象级特征用于改进扰动检测。

变化对象方法面对地理信息科学中的一个相似问题，即如何在多个时空尺度表示复杂的时空对象（Blaschke et al., 2014；Yuan, 2001）。同一事件内部的变化异质性，以及卫星影像时间密度与空间分辨率的提高，带来大量光谱细节，需要多尺度层次框架来分解其时空复杂性。针对典型重访周期为 3–8 天的中等分辨率时间序列，图 1 将变化过程划分为三个层级。变化超像元（第 III 级）是一组在短时间内（例如一个月）因同一过程而发生相似光谱变化的像元，是最细的时空对象。相同时段内的相邻变化超像元合并成变化斑块（第 II 级），在较粗空间尺度上表示变化过程影响的连续区域。变化过程对象（第 I 级）是变化过程影响的总面积，有时需要整合一年至数年等多个时段的信息。可对多年间隔的中间变化度量图进行分割来创建变化过程对象（Gómez et al., 2011），也可从年度逐像元扰动图连接相邻像元（Hermosilla et al., 2015；Kennedy et al., 2015；Qiu et al., 2022）。这一层级常用于扰动表征。在检测阶段，更细时空尺度的变化对象有助于准确划定变化的时空边界，尤其适用于提供年内变化信息的 CCDC 类方法。细时间粒度还可减少将混合扰动误判为单一对象的可能，有利于近实时预警。据作者所知，当时尚缺少用于月度等细时间尺度的变化对象分析方法。主要困难包括从时间序列中相对于历史变率识别光谱变化并提取对象，以及在变化判定中有效整合跨尺度信息。

本文提出用于改进 Landsat 时间序列土地扰动检测的时空算法 OB-COLD。它将连续时间离散为等长时间片，按较细时间尺度生成类似影像的变化快照，再以 OBIA 结合变化超像元和变化斑块信息，划定每张快照中的变化区域。下文介绍校准和验证数据（第 2 节）、算法技术细节（第 3 节）、定量及定性评估（第 4 节），以及空间与专题信息的整合、验证和后续扰动表征等问题（第 5 节）。

## 2. 研究区、数据集和评估

### 2.1. 研究区与数据集

算法在美国本土连续 48 州（CONUS）测试。选择两个公开的全国尺度扰动样地数据集，用于模型校准和评估，即 Cohen 数据集（Cohen et al., 2016）和 LCMAP 参考数据集（Pengra et al., 2020）。两者已用于多项土地变化研究（Cohen et al., 2016；Stehman et al., 2021；Ye et al., 2021a；Zhu et al., 2020）。

本研究将可检测扰动定义为任何超出地表十年尺度自然变率的离散事件，且光谱信号应在 Landsat 影像切片或 Landsat 时间序列中清晰可见。检测目标包括胁迫等细微扰动，以及火灾、采伐和水文等剧烈扰动。气候变率和农业活动常引起短暂光谱波动，未纳入检测范围。根据土地变化监测、评估与预测（LCMAP）项目及以往研究（Pengra et al., 2020；Qiu et al., 2022；Zhu et al., 2020），本文关注火灾、采伐、水文、机械扰动、胁迫、碎屑和其他七类扰动。具体定义见 Qiu 等人（2022）表 1。

Cohen 数据集主要用于模型校准。其抽样偏向森林，森林占样本池的 40%，因此作为通用土地扰动制图验证集的代表性较低。样地来自 180 个泰森影像区（TSA）多边形。这些多边形由总计 442 个 TSA 中偏重森林地带抽取，以互不重叠、类似 Landsat 场景的范围方便计算无偏估计量。每个入选 TSA 简单随机抽取 40 个样地，形成 7200 个 Landsat 初始样地。使用 TimeSync 可视化软件（Cohen et al., 2010）判读每个样地 1982–2012 年的扰动年份。处理细节见 Cohen 等人（2016）及 Zhu 等人（2020）。排除无云观测少于 24 次或判读过难的样地后，保留 6491 个（图 2 蓝点）。Cohen 数据集侧重森林，可能使模型偏重于检测森林扰动。按覆盖类型分别建立模型可缓解该问题（第 3.2.3 节）。森林扰动样地仅用于调校三类自然光谱变率较小的稳定覆盖。此处原文列为森林、水体及开发用地。农田和草地等动态覆盖的波动模型校准不受影响。

定量评估采用 LCMAP 土地变化参考样地（Pengra et al., 2020），从美国本土 ARD 网格的 30 m Landsat 像元抽样。LCMAP 采用整群抽样，每个像元的 34 个观测年份构成一群（Stehman et al., 2021）。验证选用 LCMAP，是由于它不偏向特定覆盖类型，Cohen 数据集则主要分布在森林占主导的 TSA。LCMAP 参考数据按严格规程高质量制作，但与本文检测范围存在两类差异。第一，漏标短暂干旱，尤其是半干旱区。这类干旱可在 Landsat 切片引起大范围光谱变化，也会在时间序列中形成断点（补充材料图 S1）。第二，有些样地的位置与扰动范围错位，尤其是大扰动斑块边缘，导致时间序列上无明显变化的像元被 LCMAP 误标为扰动（补充材料图 S2）。为此，我们从 24,971 个样地中随机选择 3000 个，交叉核对时间曲线、Landsat 切片和历史高分辨率 Google 影像，并手工纠正样地。因光谱波动太频繁而难以判读的 120 个样地（4.0%）被排除，多数位于半干旱区（图 S3）。最终用 2880 个时间序列样地评估模型，对应 34 年共 97,920 个验证样地年，包括 1230 个扰动年和 96,690 个无扰动年。所有验证案例经过三轮人工检查，以保证正确性及与校准数据的一致性。

下载了 1984–2021 年共 38 年的 Landsat ARD Collection 1 地表反射率产品。ARD 把所有可用的 Landsat 4–8 影像统一到等积投影，形成经过分块、地理配准和大气校正的产品（Dwyer et al., 2018）。为便于校准和评估，对每个参考样地裁出 53 × 53 像元的时间序列切片。53 像元的边长可覆盖在四个试验瓦片上运行默认模型所生成的 99% 斑块级变化对象。

### 2.2. 模型校准与评估

选择 F2 作为模型校准的目标函数。F 分数结合生产者精度（PA，即召回率）与用户精度（UA，即精确率），通式见下（Baeza-Yates and Ribeiro-Neto, 1999）。

$$
F_\beta=(1+\beta^2)\frac{\mathrm{UA}\,\mathrm{PA}}{\beta^2\mathrm{UA}+\mathrm{PA}}\tag{1}
$$

F2 取 $\beta=2$。原文据此表述为 PA 的重要性是 UA 的两倍，理由是漏检对后续扰动分析的影响更严重。漏掉的扰动区通常很难重新识别，误检则常可使用空间上下文后处理来排除，例如筛选滤波（Ye et al., 2021b）或扰动成因分类（Zhang et al., 2022）。整群抽样下的 UA 与 PA 计算方式与随机抽样相同（Stehman et al., 2021）。

评估使用以往扰动检测研究常用的 F1、F2、UA 和 PA（Galbraith et al., 2019；Solórzano and Gao, 2022；Ye et al., 2021a；Zhu et al., 2020）。据作者所知，COLD 是当时唯一面向中分辨率通用土地扰动检测的算法，因此作为主要对照。默认的 COLD 以 F1 的最佳平衡表现选定变化概率 $P=0.99$（Zhu et al., 2020）。为和 OB-COLD 的校准方式一致，我们也报告 COLD 在 $P=0.95$ 时的性能，该设置在相同校准数据上取得最佳 F2（补充材料表 S1）。

除定量评估外，还在八个代表不同生态区和扰动成因的 Landsat ARD 试验瓦片上做定性评估（图 2 黑色空心框）。这些瓦片的主要土地覆盖格局和扰动成因见表 1。评估将 OB-COLD、COLD 扰动图和高分辨率 Google Earth 影像进行目视对照（第 4.2 节）。

## 3. 方法

OB-COLD 包含三个步骤（图 3）。先用 COLD 分析各像元的历史光谱变化，并按固定时间间隔（时间片）保存变化幅度。再将这些逐像元变化幅度重组成一系列类似影像的时间快照，用面向对象变化分析识别每张快照的变化区域。最后根据新的空间判定断点，重建各时间分段的变化记录。前两步面向通用变化过程，包括土地扰动和自然恢复等其他生态过程。第三步使用规则提取土地扰动区域。

### 3.1. 时间序列变化度量

OB-COLD 首先采用成熟的稠密 Landsat 时间序列算法 COLD（Zhu et al., 2020）分析各像元的光谱变化历史。与 COLD 一样，OB-COLD 先按 Fmask 算法生成的质量评价波段（Zhu and Woodcock, 2012）剔除云、云影及冰雪，再用基于时间序列的离群值剔除技术 Tmask（Zhu and Woodcock, 2014b）清除剩余噪声。区别在于 OB-COLD 让 COLD 每隔固定天数额外输出代表性变化幅度及其对应的变化日期。对时间序列 $\{x_t,t\in T\}$，其中 $T$ 是影像采集日集合，COLD 识别光谱断点须满足两个条件。首先，观测 $x_t$ 的变化幅度 $\mathrm{CM}_t$，即从儒略日 $t$ 起的前瞻窗口 $\psi$ 内 $k$ 次连续观测所对应标准化变化向量（CV）的最小平方范数，须大于概率 $P$ 对应的卡方分布阈值（改自 Zhu et al., 2020 的公式（8））。

$$
\mathrm{CM}_t=\min_{x\in\psi}\{\|\mathrm{CV}_x\|^2\}>\chi_P^2(5)\tag{2}
$$

其次，前瞻窗口内第 $i$ 次和第 $i+1$ 次连续观测的变化向量平均夹角 $\beta_t$ 须小于 45°，以排除变化方向差异很大的噪声（Zhu et al., 2020，公式（9））。原文将这两条公式都编号为（2）。

$$
\beta_t=\frac{1}{k}\sum_{i=1}^{k-1}\beta_{i,i+1}<45^\circ\tag{2}
$$

OB-COLD 不论是否检测到断点，均在逐像元层面为各时间片输出代表性变化幅度，反映整个时间片发生变化的可能程度。对时间片 $\varnothing$，代表性变化幅度 $\mathrm{CM}_{\varnothing}$ 由两个中间判定量 $\mathrm{CM}_t$ 和 $\beta_t$ 合成。

$$
\mathrm{CM}_{\varnothing}=\max_{t\in\varnothing}\left(\mathrm{CM}_t\,F(\beta_t)\right)\tag{3}
$$

其中 $F(\beta_t)$ 为压缩函数，用于降低夹角超过 45° 时对应的 $\mathrm{CM}_t$。这个最优平均夹角阈值由 Zhu 等人（2020）给出。原文在公式（4）中沿用 $\mathrm{IA}_t$ 与 $\beta_t$ 两种写法。

$$
F(\mathrm{IA}_t)=\begin{cases}
1,&\beta_t<45^\circ\\
(90-\mathrm{IA}_t)/45,&45^\circ\leq\beta_t\leq90^\circ\\
0,&\beta_t>90^\circ
\end{cases}\tag{4}
$$

算法也将每个 $\mathrm{CM}_{\varnothing}$ 对应的序数日期，即变化日期，保存到磁盘，供后续分割和取回新断点日期。确定初始化阶段、识别时间分段起点时，OB-COLD 也向时间序列的过去方向搜索变化幅度和日期（图 4）。这种回溯能改善初次扰动后不久发生的二次扰动的识别（补充材料图 S4）。正常向前检测时，这类扰动常因时间序列模型尚未建立而被漏掉。

时间片长度按累计五次观测所需的平均天数经验设定。假设云或云影出现概率为 50%（Zhu et al., 2020），五次观测中至少一次无云的概率超过 95%，即 $1-0.5^5=96.88\%$。理想情况下，两颗传感器可使 Landsat ARD 每 8 天观测一次，但由于 2000 年前单传感器运行以及 Landsat 7 的扫描线校正器关闭问题，自 1984 年以来平均观测间隔在 8–16 天之间。取中间值 12 天，故时间片为 12 天 × 5 次观测 = 60 天。

COLD 完成并生成各像元的等间隔变化度量后，OB-COLD 将变化幅度和日期重组成按时间索引的影像快照（图 5A、B）。云、云影或扫描线校正器故障等因素可能使同一变化斑块拆到相邻两张快照。因此，用上一张快照的变化度量填补当前快照的缺失值，以生成空间上更连续的斑块。图 5B 也因此含有早于当前处理时间片的变化日期。

### 3.2. 面向对象的变化分析

按分割、属性提取和变化判定的顺序，处理带时间标记的变化幅度快照。

#### 3.2.1. 分割

在每张变化度量快照提取两个层级的候选变化对象。有些扰动区域内部差异很大，难以直接提取有意义的变化对象，因此先过分割成较低层级的变化超像元，尽量保留边界。OB-COLD 首先对变化幅度快照应用 $\sigma=1$ 的高斯滤波，选取变化幅度超过 $\chi^2_{0.90}(5)$ 的像元作为初始种子。然后使用带掩膜的洪水填充（Flood Fill）分割生成变化超像元（Bradski and Kaehler, 2000）。在八邻域中，如果位置 $(x,y)$ 的像元的变化幅度 $\mathrm{CM}_{\varnothing}$ 和日期 $\mathrm{CD}_{\varnothing}$ 满足以下条件，就归入种子像元的超像元。

$$
(1-\lambda)\,\mathrm{CM}_{\varnothing}(x_{\mathrm{seed}},y_{\mathrm{seed}})\leq \mathrm{CM}_{\varnothing}(x,y)\leq(1+\lambda)\,\mathrm{CM}_{\varnothing}(x_{\mathrm{seed}},y_{\mathrm{seed}})\tag{5}
$$

$$
\left|\mathrm{CD}_{\varnothing}(x,y)-\mathrm{CD}_{\varnothing}(x_{\mathrm{seed}},y_{\mathrm{seed}})\right|<\text{time slice interval}\tag{6}
$$

$\lambda$ 以种子像元的变化幅度为中心确定与邻近像元相连的容许范围。敏感性测试中，$\lambda=0.4$ 和 $\lambda=0.3$ 得到相同 F2（补充材料表 S1）。取 0.4 是因为效率较高，较大的 $\lambda$ 生成的过分割片段更少。公式（6）用于排除与种子像元变化日期相差超过一个时间片的像元，这种像元来自用上一张快照补齐缺失值的步骤。每填完一组就将新填入像元加入掩膜，加快对下一种子的处理，直到处理全部种子。洪水填充并非常见的超像元算法，但与简单线性迭代聚类（SLIC）（Achanta et al., 2012）和分水岭算法（Neubert and Protzel, 2014）相比精度最高（补充材料表 S1）。可能是因为后两种算法原为高分辨率彩色影像设计，并非最适合分割 30 m 变化快照。

洪水填充分割完成后，在更广的空间范围合并相邻变化超像元，得到变化斑块。这里假设相邻像元即使分组后的变化幅度不同，只要在短期内出现光谱变化，就可能受到同一变化过程影响（图 5D）。两个层级的变化对象都用于提取属性。我们比较只使用变化超像元、只使用变化斑块、同时使用两者三个方案，同时使用两种层级时 F2 最佳（补充材料表 S1）。

#### 3.2.2. 对象级属性提取

OB-COLD 为每个候选变化超像元赋予光谱、空间和专题三类对象级属性。光谱属性为超像元内各像元的平均变化幅度，用于表示整体光谱变化强度。

空间属性是该超像元所属变化斑块的大小，表示一个时间片内同步变化的面积。过分割所得超像元通常不具有独立的地理含义。斑块级对象能从更广空间范围反映同步变化，为真实变化过程提供证据。噪声在空间和时间上常表现为随机斑点。

专题属性为可选项，需要输入一张已有土地覆盖图（原文指向图 2 的虚线）。第一步「时间序列变化度量」得到的 COLD 变化记录为各时间分段定义了截距、斜率和三组谐波分量。

$$
\hat{\rho}_{i,t}=a_{0,i}+\sum_{k=1}^{3}\left\{a_{k,i}\cos\left(\frac{2k\pi}{T}t\right)+b_{k,i}\sin\left(\frac{2k\pi}{T}t\right)\right\}+c_{1,i}t\tag{7}
$$

其中，$\hat{\rho}_{i,t}$ 是儒略日 $t$ 上第 $i$ 个 Landsat 波段预测的反射率，$a_{0,i}$ 为截距，$a_{k,i}$ 和 $b_{k,i}$ 为第 $k$ 阶季节谐波系数，$c_{1,i}$ 为斜率。为加快处理，我们从 COLD 变化记录选取 21 项年度预测变量作为分类输入。其中七项为 7 月 1 日各波段的基线预测值 $a_{0,i}+c_{1,i}t_{\text{07-01-year}}$，另有 14 项为对应分段各波段的一阶季节谐波系数 $a_{1,i,\mathrm{year}}$ 和 $b_{1,i,\mathrm{year}}$，$i=1,2,\ldots,7$。OB-COLD 将单年已有地类图与同年的 COLD 年度预测变量配对，先构建区域随机森林模型。研究采用 2001 年 LCMAP 土地覆盖产品为种子图。该分类系统定义八种主要覆盖类型（Brown et al., 2019）。原文此处依次列为（1）乔木覆盖、（2）开发用地、（3）湿地、（4）草地或灌丛、（5）水体、（6）湿地、（7）冰雪、（8）裸地，其中「湿地」在原文重复。OB-COLD 按照 Zhu 等人（2016）的抽样规程生成 20,000 个训练像元，用随机森林预测逐年覆盖图。最后将超像元图与其时间片 $\varnothing$ 之前一年的分类图叠加，提取各超像元变化前的优势覆盖类型。

#### 3.2.3. 面向对象的变化判定

对时间片 $\varnothing$ 内的超像元 $k$，通用变化判定函数按对象大小调整对象级变化幅度。

$$
\overline{\mathrm{CMag}}_{\varnothing,k}\,\mathit{scale\_factor}>\chi_P^2(5)\tag{8}
$$

其中比例因子定义为：

$$
\mathit{scale\_factor}=0.95+\left(\log_{10}N_{\varnothing,k}\right)S\tag{9}
$$

$\overline{\mathrm{CMag}}_{\varnothing,k}$ 是变化超像元的平均变化幅度。比例因子取决于所属斑块的大小 $N_{\varnothing,k}$，以像元数计。截距 0.95 表示对于单像元变化（$N_{\varnothing,k}=1$），OB-COLD 仅将平均变化幅度降低 5%，从而在变化实体较小、甚至小于一个 Landsat 像元（L 分辨率情形）的异质环境中也能表现良好。变化斑块越大，比例因子越高，达到变化阈值所需的平均变化幅度越低。$P$ 和 $S$ 是需要仔细校准的两个参数。$P$ 确定卡方阈值 $\chi_P^2(5)$。OB-COLD 和 COLD 都使用五个光谱波段计算变化幅度，因此自由度为 5。尺度系数 $S$ 控制变化斑块大小在判定中的权重。当 $S=0$ 时，只考虑平均变化幅度。$S$ 越大，同步变化面积的权重越高。

本文检验单模型和双模型两种参数设置。缺少已有土地覆盖图时用单模型，对全部超像元采用同一组参数 $(P,S)$。网格搜索表明，单模型取 $P=0.95$、$S=0$ 时 F2 最佳（补充材料图 S5）。

默认的双模型还需要一张种子覆盖图，以生成指导参数选择的对象级专题属性。根据扰动与噪声比（DNR）将覆盖类型分为「波动」和「稳定」两层，兼顾每层样本量和模型针对性。DNR 是参考样地确认的扰动超像元数与噪声超像元数之比。噪声超像元是无扰动年份的超像元，也就是误检对象。它们常与气候变率等自然波动导致的区域变化过程相关，原则上在属性散点图上具有较小的变化幅度或较小的斑块。波动模型适用于其变化前优势覆盖类型 DNR 较低的超像元，包括农田、草地或灌丛、水体、冰雪和裸地（图 6D–E）。较低的 DNR 表示噪声超像元比例较高、光谱波动较强，需要保守地设定参数以保持低误检率。稳定模型用于其余三类，即乔木覆盖、开发用地和湿地（图 6A–C）。以往森林（Ye et al., 2021b）和湿地（Yang et al., 2022）研究也表明，对这些类型可以采用更灵敏的变化参数。

在双模型 OB-COLD 中，若已知时间片 $\varnothing$ 中超像元 $k$ 的变化前类别 $\mathrm{LC}_{\varnothing,k}$，按下列条件将其判为变化超像元。

$$
\overline{\mathrm{CMag}}_{\varnothing,i}\left(0.95+\log_{10}N_{\varnothing,k}\,S_s\right)>\chi_{P_s}^2(5),\quad \text{if }\mathrm{LC}_{\varnothing,k}\in\text{stable stratum}\tag{10}
$$

$$
\overline{\mathrm{CMag}}_{\varnothing,i}\left(0.95+\log_{10}N_{\varnothing,k}\,S_f\right)>\chi_{P_f}^2(5),\quad \text{if }\mathrm{LC}_{\varnothing,k}\in\text{fluctuated stratum}\tag{11}
$$

其中 $(P_s,S_s)$ 是稳定模型参数，$(P_f,S_f)$ 是波动模型参数。为寻找最佳参数，以随机森林预测的变化前类别（第 3.2.2 节）将校准变化样地分入两层，再对每层分别做参数网格搜索。结果表明，稳定模型的最优设置是 $P_s=0.95$、$S_s=0.1$，波动模型的最优设置是 $P_f=0.99$、$S_f=0.05$，各自得到最高的 F2（补充材料图 S5）。

### 3.3. 重建变化记录并提取扰动

最后，OB-COLD 生成与标准 COLD（Zhu et al., 2020）使用相同时间变量集的新变化记录。先用第二步的变化图与变化日期快照关联，在逐像元层面生成新断点，再递归选择与上一断点至少间隔 365 天的断点，确保每个拟合分段至少一年。随后分两步剔除离群值：使用 Tmask（Zhu et al., 2019），再依据 LASSO（最小绝对收缩与选择算子）拟合，以 0.99999 的变化概率阈值剔除非连续离群值。最后用剩余观测建立八系数 LASSO 回归，得到各时间分段的最终谐波系数。

OB-COLD 沿用 Zhu 等人（2020）以物理规则提取扰动的方法。回溯搜索也可能引入误检，因此除了与恢复有关的断点，OB-COLD 增加了第二种非扰动断点，即「反转断点」。它与扰动过程结束有关，光谱变化方向与前一次扰动相反。更多细节见补充材料第 S2 节。

COLD 用 C 语言编写并封装为 Python API，OB-COLD 其他组件用 Python 编写。开源软件包可从 <https://github.com/GERSL/pycold> 下载。

## 4. 结果

### 4.1. 定量评估

基于 2880 个参考样地的定量评估（图 7）显示，双模型 OB-COLD 的 F1 和 F2 最佳，分别为 0.666 和 0.724。其用户精度接近默认变化概率的 COLD（COLD-t99），分别为 58.7% 和 57.8%。双模型的生产者精度提高了 16.3 个百分点（76.9% 对 60.6%），表明主要改进在于减少漏检。单模型 OB-COLD 无需考虑变化前覆盖类型，PA 与双模型接近（75.7% 对 76.9%），但 UA 明显较低（46.5% 对 58.7%）。同样以 F2 校准时，单模型 OB-COLD 比 COLD-t95 的 F2 高 12.2%，说明分割和对象级变化判定等专题属性以外的步骤，也对精度提升有较大贡献。默认 COLD 是唯一以 F1 校准的方案，UA 和 PA 最均衡，但其 F1 仍低于双模型 OB-COLD。按 F2 选参的 COLD-t95 的 F1 和 F2 均最低，部分原因是误检率很高，UA 仅为 31.5%。

各变化前覆盖类型的检测精度差异较大（图 8）。乔木覆盖主要对应森林扰动，在各覆盖类型中检测表现最好，UA 与 PA 比较均衡。双模型 OB-COLD 两项都超过 80%。农田和草地／裸地通常因误检较多而表现最差，没有方案的 UA 超过 50%。水体／冰与湿地的 PA 较高（约 80%），UA 中等（约 60%），但 COLD-t99 在湿地的 PA 为 61.4%，UA 为 77.3%。跨方法比较，双模型 OB-COLD 在开发用地、乔木覆盖、水体／冰和湿地取得最高 PA，分别为 68.0%、82.3%、88.2% 和 88.0%。单模型在其余两类取得最高 PA，农田为 78.1%，草地／裸地为 75.7%。COLD-t99 在多数类型取得最高 UA，开发用地为 60.3%、农田 44.1%、草地／裸地 43.8%、乔木覆盖 86.7%、湿地 77.3%。水体／冰的最高 UA 来自双模型 OB-COLD，为 65.2%。

### 4.2. 定性评估

默认的 COLD-t99 漏检甲虫暴发、森林采伐、建设和耕地转变（图 9A、D、E、G 的示例）。它漏掉了新建太阳能板场址的部分像元，可能是裸地转变为太阳能板时，部分像元的时间曲线未出现显著光谱变化。OB-COLD 中的 OBIA 流程利用空间上的同步变化，可更完整地描绘新建场址的几何轮廓。以 F2 校准的 COLD-t95 在半干旱区出现更多误检和椒盐噪声（图 9F、H），对飓风 Irma 造成的湿地状况变化也有漏检或只检测到一部分（图 9C）。与逐像元方法相比，单模型和双模型 OB-COLD 通常得到更完整的扰动斑块几何形状，漏检也更少。对甲虫暴发等细微扰动，双模型优于单模型（图 9B）。

### 4.3. 按扰动成因评估检出率

对六种主要扰动成因计算检出率，即 PA（图 10）。采伐通常检出率较高，COLD-t95、单模型和双模型 OB-COLD 的 PA 均超过 80%。火灾和胁迫检出率较低，各方法的 PA 均低于 70%，可能是因为林下火及虫害等细微变化案例占比较高。跨方法比较，按平衡精度校准的默认 COLD-t99 的 PA 最低。单模型与双模型 OB-COLD 的 PA 相近，最大差异出现在胁迫类别，为 3.4 个百分点。对于所有扰动成因，两者的 PA 均高于逐像元方法 COLD-t95 和 COLD-t99。胁迫类增幅尤其明显，OB-COLD 比默认 COLD 提高 19.1 个百分点。

## 5. 讨论

### 5.1. OB-COLD 的创新

将 OBIA 用于时间序列的一种传统做法，是后处理逐像元检测结果，把空间与时间上相邻的断点像元连接成变化过程对象（Hermosilla et al., 2015；Kennedy et al., 2015；Qiu et al., 2022），本文称为「将检测结果对象化」。这一步在检测结束后进行，以给对象加标签，很少改变整体检出区域，因此最终地图的精度主要取决于上游的逐像元时间分析。OB-COLD 则以 OBIA 和空间信息为核心，在检测过程中就划定并识别扰动区域，本文称为「检测对象」。算法主要通过两步利用空间信息。先分割表示变化程度的时间域软度量图层，即变化幅度图层，从而得到潜在扰动斑块边界，在斑块内部光谱变化不均匀时也能保持几何完整性。再利用空间属性（例如斑块大小）和对象级专题属性（例如变化前覆盖类型），区分真实扰动、数据噪声和由气候引起的暂时变化。因此，OB-COLD 生成的扰动图可能与检测结果对象化的地图有很大差别。图 11 的虫害区就是一例，OB-COLD 的扰动斑块（图 11C）更好地反映了图 11A 的光谱变化格局。虽采用相同的变化概率 0.95，COLD（图 11B）仍漏掉一些受虫害影响的区域，这些区域的近红外时间曲线有明显下降时段（图 11E）。定量结果也支持精度提升，COLD-t95 的 PA 比两个 OB-COLD 方案至少低 10 个百分点。

对象级专题信息允许为不同覆盖类型采用不同模型参数，对通用土地扰动制图的精度有明显贡献。双模型比单模型的 UA 高 10.9 个百分点（图 7）。对农田与裸地／草地这两类波动覆盖采用更保守的参数，减少了扰动误检（图 8）。以往研究常将专题信息用作覆盖掩膜，引导特定覆盖类型的扰动检测（Tang et al., 2019；Yang et al., 2022；Ye et al., 2021b）。由于假设覆盖类型不变，多数研究未处理掩膜范围以外新出现的覆盖。OB-COLD 根据种子图生成并应用逐年覆盖图，可将动态专题信息用于全类别或特定覆盖类型的扰动制图。算法通过像元级多数投票确定变化超像元的专题属性，可弥补相对于 LCMAP 的 CCDC 实现而言辅助数据缺失所致的分类精度损失（Zhu et al., 2016）。实际应用中，OB-COLD 支持单模型、双模型或 $n$ 模型（$n$ 不超过覆盖类别总数）。Python 软件包提供自定义 $n$ 模型接口。更细的模型分层可提高整体精度，也需要对更多覆盖类型的参数 $(P,S)$ 进行更复杂的校准。

OB-COLD 还提供可扩展的计算框架以处理复杂的大范围时空数据。「时间序列变化度量」及「变化记录重建」可在像元级并行，「面向对象变化分析」可在影像级并行。与视频处理中常见的直接对时空立方体做三维分割（如 Moscheni et al., 1998）相比，「时间–空间–时间」流程的扩展性更好。各步骤的并行单元完全独立，无需 CPU 间通信。测试中，双模型 OB-COLD 的计算耗时是原 COLD 的 1.62 倍（补充材料第 S4 节）。业务化运行时，双模型可使用 LCMAP 等现有年度土地覆盖产品（Xian et al., 2022），省去生成逐年覆盖图的时间，使计算时间与单模型相同，为原 COLD 的 1.37 倍。

OB-COLD 对传统逐像元时间序列和其他时空变化检测方法的改进主要有三点：将 OBIA 直接纳入变化检测、引入专题信息、以及提供可扩展的时空数据处理流程。OB-COLD 将土地变化视为多尺度对象，并从时间序列中分析其变化属性，由此区别于把静态景观分割为分析对象的既有时间序列研究（Hughes et al., 2017；Yin et al., 2018），也区别于基于两幅影像的对象级变化检测（Chen et al., 2012；Im et al., 2008；Liu et al., 2021；Wan et al., 2019；Zheng et al., 2021）。作为充分利用空间信息进行通用扰动制图的时空算法，它也区别于细化时间分段（Bullock et al., 2020a）和整合光谱解混（Bullock et al., 2020b；Chen et al., 2021）等 CCDC 类改进。这类改进主要从时间维度研究光谱变化，重点多为森林扰动。

### 5.2. 局限与未来工作

本研究所报告的精度总体低于以往通用土地扰动研究，其 UA 和 PA 均高于 70%（Zhu et al., 2019），主要有两个原因。第一，Zhu 等人（2019）用偏森林抽样的 Cohen 数据集验证，而森林覆盖的扰动检测精度最高（图 8D）。使用偏向森林的验证集，往往比使用完全随机抽样的验证集得到更高精度。第二，本研究引入 COLD 的后续改进，包括单轨道策略。两轨道重叠时，只保留观测天顶角较小的轨道影像（Qiu et al., 2022）。这提高了完整覆盖区内制图结果的一致性，但降低了数据密度，特别影响舞毒蛾等短时扰动的检测精度（Zhu et al., 2022）。虽然总体性能提高，双模型 OB-COLD 的 UA 仅为 58.7%，误检比例仍较高。原因之一是，我们有意用 F2 校准模型，赋予误检低于漏检的权重。误检主要发生于农田和草地／裸地，占总误检的 73%。误检主要由气候变率及农业活动时间的年内变化引起，这两者往往造成大范围短暂光谱反射率变化。根据常用扰动检测规程（Pengra et al., 2020；Zhu et al., 2019），这些过程没有纳入研究的扰动定义。某些专业研究也可能关注农业活动和气候变率（Huete, 2016；Seddon et al., 2016），可尝试使用扰动成因分类技术另行识别，例如 Zhang 等人（2022）的方法。

卫星时间序列提供长期地表动态记录，使研究人员能够从多种时空尺度考察土地变化，所用信息比传统的双时点变化检测更丰富。OB-COLD 在检测阶段采用较细的时间粒度，每两个月提取一次对象，以使估计的变化日期尽量接近变化初现的日期。提取变化对象的时间间隔可按监测任务或原数据的时间分辨率调整，为未来日或周尺度的近实时监测奠定基础。对下游扰动表征，更粗的时间尺度可能更合适，尤其是森林退化（Meddens and Hicke, 2014）及城市化（Taubenböck et al., 2012）等长期变化。扰动表征超出本文范围，但准确划出变化超像元和斑块是形成高质量变化过程对象的前提，所得对象可进一步用于扰动表征。未来将仿照 Wu 等人（2021），构建图模型，连接 OB-COLD 所识别的时空相邻斑块。相比对年度扰动图进行后处理，图模型有望突破年度边界来定义长期变化过程，并支持多种 GIS 式时空分析及数据库技术，改进现有扰动过程分析和管理。

OB-COLD 可适配其他与 Landsat 类似的时间序列，如 10 m 的 Sentinel-2 或 Harmonized Landsat Sentinel-2（HLS），这可能进一步提升制图能力。例如，据报道 Sentinel-2 对择伐等小尺度扰动的检测优于 Landsat（Lima et al., 2019）。与 COLD 和 LCMAP 产品一样，OB-COLD 用六次连续 Landsat 观测组成前瞻窗口来识别扰动，因此可能漏掉山洪等短时扰动。HLS 等更稠密的时间序列或许能改善这类检测（Tulbure et al., 2022）。

## 6. 结论

我们提出面向对象的土地扰动连续监测（OB-COLD），在稠密时间序列分析中利用通常被忽略的空间上下文来检测土地扰动。OB-COLD 基于「同步变化」概念，即短时间内出现相似光谱变化的一组空间相邻像元。为提取和分析同步变化，OB-COLD 按一系列时间片生成带时间标记的变化快照，把光谱变化相似的像元组织成两个层级的变化对象，再对各快照开展对象级变化判定。该流程有三项优势。第一，继承成熟的 COLD 时间分析，用历史自然变率作为度量光谱变化的参照，并使用连续观测前瞻窗口计算稳健的变化幅度。第二，变化幅度快照是对同步变化的软度量，可近似表征同一变化过程造成的光谱变化，便于从空间上查看变化区域。第三，对象级属性带来额外的检测依据，提高精度，对细微变化尤其有帮助。变化斑块大小可从更广空间范围反映同步变化的程度，以区分真实过程和数据噪声。对象级专题信息则通过针对覆盖类型使用不同参数，提高模型针对性。与默认 COLD 相比，新算法使 PA 提高约 16 个百分点，UA 未下降。误检率仍约为 40%，其中大多数误检（73%）归因于农业活动和气候变率。算法具备较高透明度，也可借助先进的计算资源扩展到大规模数据集，有潜力成为下一代土地扰动产品的基础检测算法。

## CRediT 作者贡献声明

Su Ye 负责研究构思、方法设计、软件和初稿撰写。Zhe Zhu 参与研究构思及稿件审阅与编辑。Guofeng Cao 参与稿件审阅与编辑。

## 利益冲突声明

无。

## 数据可用性

可按请求提供数据。

## 致谢

本研究获得 USGS–NASA Landsat 科学团队（LST）项目「迈向美国本土连续地区地表变化的近实时监测与表征」（140G0119C0008）支持。本文内容不一定代表美国内政部的观点或政策。提及商标、商业产品或组织也不意味着美国政府为之背书。

## 附录 A. 补充数据

本文的补充数据见 <https://doi.org/10.1016/j.rse.2023.113462>。

## 参考文献

Achanta, R., Shaji, A., Smith, K., Lucchi, A., Fua, P., Süsstrunk, S., 2012. SLIC superpixels compared to state-of-the-art superpixel methods. IEEE Trans. Pattern Anal. Mach. Intell. 34, 2274–2282.

Baeza-Yates, R., Ribeiro-Neto, B., 1999. Modern information retrieval. ACM press, New York.

Baumann, M., Ozdogan, M., Wolter, P.T., Krylov, A., Vladimirova, N., Radeloff, V.C., 2014. Landsat remote sensing of forest windfall disturbance. Remote Sens. Environ. 143, 171–179.

Belgiu, M., Csillik, O., 2018. Sentinel-2 cropland mapping using pixel-based and object-based time-weighted dynamic time warping analysis. Remote Sens. Environ. <https://doi.org/10.1016/j.rse.2017.10.005>.

Bian, L., 2007. Object-oriented representation of environmental phenomena: is everything best represented as an object? Ann. Assoc. Am. Geogr. <https://doi.org/10.1111/j.1467-8306.2007.00535.x>.

Blaschke, T., 2010. Object based image analysis for remote sensing. ISPRS J. Photogramm. Remote Sens. <https://doi.org/10.1016/j.isprsjprs.2009.06.004>.

Blaschke, T., Hay, G.J., Kelly, M., Lang, S., Hofmann, P., Addink, E., Feitosa, R.Q., Van der Meer, F., Van der Werff, H., Van Coillie, F., 2014. Geographic object-based image analysis–towards a new paradigm. ISPRS J. Photogramm. Remote Sens. 87, 180–191.

Bradski, G., Kaehler, A., 2000. OpenCV. Dr. Dobb’s J. Softw. Tools 3, 120.

Brown, J.F., Tollerud, H.J., Barber, C.P., Zhou, Q., Dwyer, J.L., Vogelmann, J.E., Loveland, T.R., Woodcock, C.E., Stehman, S.V., Zhu, Z., Pengra, B.W., Smith, K., Horton, J.A., Xian, G., Auch, R.F., Sohl, T.L., Sayler, K.L., Gallant, A.L., Zelenak, D., Reker, R.R., Rover, J., 2019. Lessons learned implementing an operational continuous United States national land change monitoring capability: the land change monitoring, assessment, and projection (LCMAP) approach. Remote Sens. Environ. <https://doi.org/10.1016/j.rse.2019.111356>.

Carey, R.O., Migliaccio, K.W., Li, Y., Schaffer, B., Kiker, G.A., Brown, M.T., 2011. Land use disturbance indicators and water quality variability in the Biscayne Bay Watershed, Florida. Ecol. Indic. 11, 1093–1104.

Chen, G., Hay, G.J., Carvalho, L.M.T., Wulder, M.A., 2012. Object-based change detection. Int. J. Remote Sens. 33, 4434–4457.

Cleve, C., Kelly, M., Kearns, F.R., Moritz, M., 2008. Classification of the wildland–urban interface: a comparison of pixel-and object-based classifications using high-resolution aerial photography. Comput. Environ. Urban. Syst. 32, 317–326.

Cohen, W.B., Healey, S.P., Yang, Z., Stehman, S.V., Brewer, C.K., Brooks, E.B., Gorelick, N., Huang, C., Hughes, M.J., Kennedy, R.E., 2017. How similar are Forest disturbance maps derived from different landsat time series Algorithms? For. Trees Livelihoods 8, 98.

Cohen, W.B., Yang, Z., Healey, S.P., Kennedy, R.E., Gorelick, N., 2018. A LandTrendr multispectral ensemble for forest disturbance detection. Remote Sens. Environ. 205, 131–140.

Cohen, W.B., Yang, Z., Kennedy, R., 2010. Detecting trends in forest disturbance and recovery using yearly landsat time series: 2. TimeSync—Tools for calibration and validation. Remote Sens. Environ. 114, 2911–2924.

Cohen, W.B., Yang, Z., Stehman, S.V., Schroeder, T.A., Bell, D.M., Masek, J.G., Huang, C., Meigs, G.W., 2016. Forest disturbance across the conterminous United States from 1985–2012: the emerging dominance of forest decline. For. Ecol. Manag. 360, 242–252. <https://doi.org/10.1016/j.foreco.2015.10.042>.

Coops, N.C., Shang, C., Wulder, M.A., White, J.C., Hermosilla, T., 2020. Change in forest condition: characterizing non-stand replacing disturbances using time series satellite imagery. For. Ecol. Manag. <https://doi.org/10.1016/j.foreco.2020.118370>.

Csillik, O., 2017. Fast segmentation and classification of very high resolution remote sensing data using SLIC superpixels. Remote Sens. 9, 243.

Dale, V.H., Joyce, L.A., McNulty, S., Neilson, R.P., Ayres, M.P., Flannigan, M.D., Hanson, P.J., Irland, L.C., Lugo, A.E., Peterson, C.J., 2001. Climate change and forest disturbances: climate change can affect forests by altering the frequency, intensity, duration, and timing of fire, drought, introduced species, insect and pathogen outbreaks, hurricanes, windstorms, ice storms, or landslides. Bioscience 51, 723–734.

Danneyrolles, V., Dupuis, S., Fortin, G., Leroyer, M., de Römer, A., Terrail, R., Vellend, M., Boucher, Y., Laflamme, J., Bergeron, Y., Arseneault, D., 2019. Stronger influence of anthropogenic disturbance than climate change on century-scale compositional changes in northern forests. Nat. Commun. <https://doi.org/10.1038/s41467-019-09265-z>.

Djerriri, K., Safia, A., Adjoudj, R., 2020. Object-based classification of Sentinel-2 imagery using compact texture unit descriptors through Google Earth Engine. In: 2020 Mediterr. Middle-East Geosci. Remote Sens. Symp. M2GARSS 2020 - Proc. <https://doi.org/10.1109/M2GARSS47143.2020.9105181>.

Dronova, I., Gong, P., Wang, L., Zhong, L., 2015. Mapping dynamic cover types in a large seasonally flooded wetland using extended principal component analysis and object-based classification. Remote Sens. Environ. 158, 193–206.

Duveiller, G., Defourny, P., Desclée, B., Mayaux, P., 2008. Deforestation in Central Africa: estimates at regional, national and landscape levels by advanced processing of systematically-distributed landsat extracts. Remote Sens. Environ. <https://doi.org/10.1016/j.rse.2007.07.026>.

Dwyer, J., Roy, D., Sauer, B., Jenkerson, C., Zhang, H., Lymburner, L., 2018. Analysis ready data: enabling analysis of the landsat archive. Remote Sens. 10 <https://doi.org/10.20944/preprints201808.0029.v1>.

Galbraith, S.M., Cane, J.H., Moldenke, A.R., Rivers, J.W., 2019. Salvage logging reduces wild bee diversity, but not abundance, in severely burned mixed-conifer forest. For. Ecol. Manag. 453, 117622.

Gómez, C., White, J.C., Wulder, M.A., 2011. Characterizing the state and processes of change in a dynamic forest environment using hierarchical spatio-temporal segmentation. Remote Sens. Environ. 115, 1665–1679.

Gudex-Cross, D., Pontius, J., Adams, A., 2017. Enhanced forest cover mapping using spectral unmixing and object-based classification of multi-temporal landsat imagery. Remote Sens. Environ. 196, 193–204.

Hamunyela, E., Verbesselt, J., Herold, M., 2016. Using spatial context to improve early detection of deforestation from landsat time series. Remote Sens. Environ. 172, 126–138. <https://doi.org/10.1016/j.rse.2015.11.006>.

Healey, S.P., Cohen, W.B., Yang, Z., Kenneth Brewer, C., Brooks, E.B., Gorelick, N., Hernandez, A.J., Huang, C., Joseph Hughes, M., Kennedy, R.E., Loveland, T.R., Moisen, G.G., Schroeder, T.A., Stehman, S.V., Vogelmann, J.E., Woodcock, C.E., Yang, L., Zhu, Z., 2018. Mapping forest change using stacked generalization: an ensemble approach. Remote Sens. Environ. 204, 717–728. <https://doi.org/10.1016/j.rse.2017.09.029>.

Hermosilla, T., Wulder, M.A., White, J.C., Coops, N.C., 2019. Prevalence of multiple forest disturbances and impact on vegetation regrowth from interannual landsat time series (1985–2015). Remote Sens. Environ. <https://doi.org/10.1016/j.rse.2019.111403>.

Hermosilla, T., Wulder, M.A., White, J.C., Coops, N.C., Hobart, G.W., 2015. Regional detection, characterization, and attribution of annual forest change from 1984 to 2012 using landsat-derived time-series metrics. Remote Sens. Environ. <https://doi.org/10.1016/j.rse.2015.09.004>.

Holt, A.C., Seto, E.Y.W., Rivard, T., Gong, P., 2009. Object-based detection and classification of vehicles from high-resolution aerial photography. Photogramm. Eng. Remote Sens. 75, 871–880.

Huang, C., Goward, S.N., Masek, J.G., Thomas, N., Zhu, Z., Vogelmann, J.E., 2010. An automated approach for reconstructing recent forest disturbance history using dense landsat time series stacks. Remote Sens. Environ. 114, 183–198.

Huete, A., 2016. Vegetation’s responses to climate variability. Nature 531, 181–182.

Im, J., Jensen, J.R., Tullis, J.A., 2008. Object-based change detection using correlation image analysis and image segmentation. Int. J. Remote Sens. 29, 399–423.

Jobin, B., Labrecque, S., Grenier, M., Falardeau, G., 2008. Object-based classification as an alternative approach to the traditional pixel-based classification to identify potential habitat of the grasshopper sparrow. Environ. Manag. <https://doi.org/10.1007/s00267-007-9031-0>.

Kennedy, R.E., Yang, Z., Braaten, J., Copass, C., Antonova, N., Jordan, C., Nelson, P., 2015. Attribution of disturbance change agent from landsat time-series in support of habitat monitoring in the Puget Sound region, USA. Remote Sens. Environ. 166, 271–285.

Kennedy, R.E., Yang, Z., Cohen, W.B., 2010. Detecting trends in forest disturbance and recovery using yearly landsat time series: 1. LandTrendr—Temporal segmentation algorithms. Remote Sens. Environ. 114, 2897–2910.

Kimmins, J., 2004. Forest Ecology – A Foundation for Sustainable Forest Management and Environmental Ethics in Forestry. Prentice Hall, Up. Saddle Saddle River, New Jersey.

Laurent, V.C.E., Verhoef, W., Damm, A., Schaepman, M.E., Clevers, J.G.P.W., 2013. A bayesian object-based approach for estimating vegetation biophysical and biochemical variables from APEX at-sensor radiance data. Remote Sens. Environ. 139, 6–17.

Li, T., Zhu, Z., Wang, Z., Román, M.O., Kalb, V.L., Zhao, Y., 2022. Continuous monitoring of nighttime light changes based on daily NASA’s black marble product suite. Remote Sens. Environ. 282, 113269.

Liang, L., Chen, Y., Hawbaker, T.J., Zhu, Z., Gong, P., 2014. Mapping mountain pine beetle mortality through growth trend analysis of time-series landsat data. Remote Sens. <https://doi.org/10.3390/rs6065696>.

Lima, T.A., Beuchle, R., Langner, A., Grecchi, R.C., Griess, V.C., Achard, F., 2019. Comparing Sentinel-2 MSI and landsat 8 OLI imagery for monitoring selective logging in the brazilian Amazon. Remote Sens. 11, 961.

Liu, T., Yang, L., Lunga, D., 2021. Change detection using deep learning approach with object-based image analysis. Remote Sens. Environ. 256, 112308.

Martínez-Ramos, M., Ortiz-Rodríguez, I.A., Piñero, D., Dirzo, R., Sarukhán, J., 2016. Anthropogenic disturbances jeopardize biodiversity conservation within tropical rainforest reserves. Proc. Natl. Acad. Sci. U. S. A. <https://doi.org/10.1073/pnas.1602893113>.

Meddens, A.J.H., Hicke, J.A., 2014. Spatial and temporal patterns of Landsat-based detection of tree mortality caused by a mountain pine beetle outbreak in Colorado, USA. For. Ecol. Manage. 322, 78–88.

Meng, Y., Liu, X., Wang, Z., Ding, C., Zhu, L., 2021. How can spatial structural metrics improve the accuracy of forest disturbance and recovery detection using dense landsat time series? Ecol. Indic. 132, 108336.

Moscheni, F., Bhattacharjee, S., Kunt, M., 1998. Spatio-temporal segmentation based on region merging. IEEE Trans. Pattern Anal. Mach. Intell. 20, 897–915.

Neubert, P., Protzel, P., 2014. Compact watershed and preemptive slic: On improving trade-offs of superpixel segmentation algorithms. In: 2014 22nd International Conference on Pattern Recognition. IEEE, pp. 996–1001.

Newman, E.A., 2019. Disturbance ecology in the anthropocene. Front. Ecol. Evol. 7 <https://doi.org/10.3389/fevo.2019.00147>.

Pasquarella, V.J., Bradley, B.A., Woodcock, C.E., 2017. Near-real-time monitoring of insect defoliation using landsat time series. Forests 8. <https://doi.org/10.3390/f8080275>.

Pengra, B.W., Stehman, S.V., Horton, J.A., Dockter, D.J., Schroeder, T.A., Yang, Z., Cohen, W.B., Healey, S.P., Loveland, T.R., 2020. Quality control and assessment of interpreter consistency of annual land cover reference data in an operational national monitoring program. Remote Sens. Environ. 238, 111261.

Qiu, S., Zhu, Z., Yang, X., 2022. Characterization of land disturbances based on Landsat time series.

Rodman, K.C., Andrus, R.A., Veblen, T.T., Hart, S.J., 2021. Disturbance detection in landsat time series is influenced by tree mortality agent and severity, not by prior disturbance. Remote Sens. Environ. <https://doi.org/10.1016/j.rse.2020.112244>.

Roelfsema, C.M., Lyons, M., Kovacs, E.M., Maxwell, P., Saunders, M.I., Samper-Villarreal, J., Phinn, S.R., 2014. Multi-temporal mapping of seagrass cover, species and biomass: a semi-automated object based image analysis approach. Remote Sens. Environ. 150, 172–187.

Rogan, J., Miller, J., 2006. Integrating GIS and remotely sensed data for mapping forest disturbance and change. Underst. For. Disturb. Spat. Pattern. <https://doi.org/10.1201/9781420005189.ch6>.

Schug, F., Okujeni, A., Hauer, J., Hostert, P., Nielsen, J.Ø., van der Linden, S., 2018. Mapping patterns of urban development in Ouagadougou, Burkina Faso, using machine learning regression modeling with bi-seasonal landsat time series. Remote Sens. Environ. 210, 217–228.

Seddon, A.W.R., Macias-Fauria, M., Long, P.R., Benz, D., Willis, K.J., 2016. Sensitivity of global terrestrial ecosystems to climate variability. Nature 531, 229–232.

Seidl, R., Schelhaas, M.-J., Rammer, W., Verkerk, P.J., 2014. Increasing forest disturbances in Europe and their impact on carbon storage. Nat. Clim. Chang. 4, 806–810.

Seidl, R., Thom, D., Kautz, M., Martin-Benito, D., Peltoniemi, M., Vacchiano, G., Wild, J., Ascoli, D., Petr, M., Honkaniemi, J., 2017. Forest disturbances under climate change. Nat. Clim. Chang. 7, 395–402.

Senf, C., Seidl, R., 2021. Mapping the forest disturbance regimes of Europe. Nat. Sustain. 4, 63–70.

Senf, C., Seidl, R., Hostert, P., 2017. Remote sensing of forest insect disturbances: current state and future directions. Int. J. Appl. Earth Obs. Geoinf. 60, 49–60.

Solórzano, J.V., Gao, Y., 2022. Forest disturbance detection with seasonal and trend model components and machine learning algorithms. Remote Sens. 14, 803.

Stehman, S.V., Pengra, B.W., Horton, J.A., Wellington, D.F., 2021. Validation of the US geological Survey’s land change monitoring, assessment and projection (LCMAP) collection 1.0 annual land cover products 1985–2017. Remote Sens. Environ. 265, 112646.

Strahler, A.H., Woodcock, C.E., Smith, J.A., 1986. On the nature of models in remote sensing. Remote Sens. Environ. 20 (2), 121–139.

Tang, X., Bullock, E.L., Olofsson, P., Estel, S., Woodcock, C.E., 2019. Near real-time monitoring of tropical forest disturbance: new algorithms and assessment framework. Remote Sens. Environ. 224, 202–218.

Taubenböck, H., Esch, T., Felbier, A., Wiesner, M., Roth, A., Dech, S., 2012. Monitoring urbanization in mega cities from space. Remote Sens. Environ. 117, 162–176.

Tulbure, M.G., Broich, M., Perin, V., Gaines, M., Ju, J., Stehman, S.V., Pavelsky, T., Masek, J.G., Yin, S., Mai, J., 2022. Can we detect more ephemeral floods with higher density harmonized landsat sentinel 2 data compared to landsat 8 alone? ISPRS J. Photogramm. Remote Sens. 185, 232–246.

Verbesselt, J., Hyndman, R., Newnham, G., Culvenor, D., 2010. Detecting trend and seasonal changes in satellite image time series. Remote Sens. Environ. 114, 106–115. <https://doi.org/10.1016/j.rse.2009.08.014>.

Vieira, M.A., Formaggio, A.R., Rennó, C.D., Atzberger, C., Aguiar, D.A., Mello, M.P., 2012. Object based image analysis and data mining applied to a remotely sensed landsat time-series to map sugarcane over large areas. Remote Sens. Environ. <https://doi.org/10.1016/j.rse.2012.04.011>.

Villarreal, M.L., Norman, L.M., Buckley, S., Wallace, C.S.A., Coe, M.A., 2016. Multi-index time series monitoring of drought and fire effects on desert grasslands. Remote Sens. Environ. 183, 186–197.

Wan, L., Xiang, Y., You, H., 2019. An object-based hierarchical compound classification method for change detection in heterogeneous optical and SAR images. IEEE Trans. Geosci. Remote Sens. 57, 9941–9959.

White, J.C., Hermosilla, T., Wulder, M.A., Coops, N.C., 2022. Mapping, validating, and interpreting spatio-temporal trends in post-disturbance forest recovery. Remote Sens. Environ. 271, 112904.

White, P.S., Pickett, S.T.A., 1985. Natural disturbance and patch dynamics: an introduction. Ecol. Nat. Disturb. Patch Dyn. <https://doi.org/10.1016/b978-0-12-554520-4.50006-x>.

Wu, B., Yu, B., Shu, S., Wu, Q., Zhao, Y., Wu, J., 2021. A spatiotemporal structural graph for characterizing land cover changes. Int. J. Geogr. Inf. Sci. 35, 397–425.

Xian, G.Z., Smith, K., Wellington, D., Horton, J., Zhou, Q., Li, C., Auch, R., Brown, J.F., Zhu, Z., Reker, R.R., 2022. Implementation of the CCDC algorithm to produce the LCMAP collection 1.0 annual land surface change product. Earth Syst. Sci. Data 14, 143–162.

Yang, X., Zhu, Zhe, Qiu, S., Kroeger, K.D., Zhu, Zhiliang, Covington, S., 2022. Detection and characterization of coastal tidal wetland change in the northeastern US using landsat time series. Remote Sens. Environ. 276, 113047.

Ye, S., Rogan, J., Zhu, Z., Eastman, J.R., 2021a. A near-real-time approach for monitoring forest disturbance using landsat time series: stochastic continuous change detection. Remote Sens. Environ. <https://doi.org/10.1016/j.rse.2020.112167>.

Ye, S., Rogan, J., Zhu, Z., Hawbaker, T.J., Hart, S.J., Andrus, R.A., Meddens, A.J.H., Hicke, J.A., Eastman, J.R., Kulakowski, D., 2021b. Detecting subtle change from dense landsat time series: case studies of mountain pine beetle and spruce beetle disturbance. Remote Sens. Environ. <https://doi.org/10.1016/j.rse.2021.112560>.

Yin, H., Brandão Jr., A., Buchner, J., Helmers, D., Iuliano, B.G., Kimambo, N.E., Lewińska, K.E., Razenkova, E., Rizayeva, A., Rogova, N., 2020. Monitoring cropland abandonment with landsat time series. Remote Sens. Environ. 246, 111873.

Yin, H., Prishchepov, A.V., Kuemmerle, T., Bleyhl, B., Buchner, J., Radeloff, V.C., 2018. Mapping agricultural land abandonment from spatial and temporal segmentation of landsat time series. Remote Sens. Environ. 210, 12–24.

Yuan, M., 2001. Representing complex geographic phenomena in GIS. Cartogr. Geogr. Inf. Sci. 28, 83–96.

Zhang, C., Cooper, H., Selch, D., Meng, X., Qiu, F., Myint, S.W., Roberts, C., Xie, Z., 2014. Mapping urban land cover types using object-based multiple endmember spectral mixture analysis. Remote Sens. Lett. 5, 521–529.

Zhang, C., Sargent, I., Pan, X., Li, H., Gardiner, A., Hare, J., Atkinson, P.M., 2018. An object-based convolutional neural network (OCNN) for urban land use classification. Remote Sens. Environ. 216, 57–70.

Zhang, Y., Atkinson, P.M., Ling, F., Foody, G.M., Wang, Q., Ge, Y., Li, X., Du, Y., 2021. Object-based area-to-point regression kriging for pansharpening. IEEE Trans. Geosci. Remote Sens. 59, 8599–8614.

Zhang, Y., Woodcock, C.E., Chen, S., Wang, J.A., Sulla-Menashe, D., Zuo, Z., Olofsson, P., Wang, Y., Friedl, M.A., 2022. Mapping causal agents of disturbance in boreal and arctic ecosystems of North America using time series of landsat data. Remote Sens. Environ. 272, 112935.

Zheng, Z., Zhong, Y., Wang, J., Ma, A., Zhang, L., 2021. Building damage assessment for rapid disaster response with a deep object-based semantic change detection framework: from natural disasters to man-made disasters. Remote Sens. Environ. 265, 112636.

Zhu, Z., 2017. Change detection using landsat time series: a review of frequencies, preprocessing, algorithms, and applications. ISPRS J. Photogramm. Remote Sens. 130, 370–384.

Zhu, Z., Gallant, A.L., Woodcock, C.E., Pengra, B., Olofsson, P., Loveland, T.R., Jin, S., Dahal, D., Yang, L., Auch, R.F., 2016. Optimizing selection of training and auxiliary data for operational land cover classification for the LCMAP initiative. ISPRS J. Photogramm. Remote Sens. 122, 206–221.

Zhu, Z., Qiu, S., Ye, S., 2022. Remote sensing of land change: a multifaceted perspective. Remote Sens. Environ. 282, 113266.

Zhu, Z., Woodcock, C.E., 2014a. Continuous change detection and classification of land cover using all available landsat data. Remote Sens. Environ. 144, 152–171.

Zhu, Z., Woodcock, C.E., 2014b. Automated cloud, cloud shadow, and snow detection in multitemporal landsat data: an algorithm designed specifically for monitoring land cover change. Remote Sens. Environ. 152, 217–234.

Zhu, Z., Woodcock, C.E., 2012. Object-based cloud and cloud shadow detection in landsat imagery. Remote Sens. Environ. 118, 83–94.

Zhu, Z., Zhang, J., Yang, Z., Aljaddani, A.H., Cohen, W.B., Qiu, S., Zhou, C., 2020. Continuous monitoring of land disturbance based on landsat time series. Remote Sens. Environ. <https://doi.org/10.1016/j.rse.2019.03.009>.

Zhu, Z., Zhang, J., Yang, Z., Aljaddani, A.H., Cohen, W.B., Qiu, S., Zhou, C., 2019. Continuous monitoring of land disturbance based on landsat time series. Remote Sens. Environ. <https://doi.org/10.1016/j.rse.2019.03.009>.
