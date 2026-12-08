# 利用 Landsat 时间序列近实时监测森林扰动：随机连续变化检测

**作者** Su Ye<sup>a,*</sup>、John Rogan<sup>a</sup>、Zhe Zhu<sup>b</sup>、J. Ronald Eastman<sup>c</sup>

**作者单位**

- <sup>a</sup> 克拉克大学地理学研究生院，美国马萨诸塞州伍斯特市 Main Street 950 号，邮编 01610。
- <sup>b</sup> 康涅狄格大学自然资源与环境系，美国康涅狄格州斯托尔斯，邮编 06269。
- <sup>c</sup> 克拉克大学 Clark Labs，美国马萨诸塞州伍斯特市，邮编 01610。

**通信作者** Su Ye（sye@clarku.edu）。

**发表信息** *Remote Sensing of Environment*，252（2021），112167。<https://doi.org/10.1016/j.rse.2020.112167>

2020 年 3 月 22 日收稿，2020 年 9 月 14 日收到修订稿，2020 年 10 月 26 日接受，2020 年 11 月 5 日在线发表。

版权 © 2020，归作者所有。由 Elsevier Inc. 出版。本文按 CC BY-NC-ND 许可开放获取（<http://creativecommons.org/licenses/by-nc-nd/4.0/>）。

## 摘要

森林扰动极大地影响天然林的生态功能。及时掌握森林扰动事件的范围、发生时间和幅度，对制定有效的扰动管理策略至关重要。目前仍缺少准确、近实时且高性能的遥感工具来监测突发和细微的森林扰动。本研究提出一种利用稠密 Landsat 时间序列的新方法，称为随机连续变化检测（S-CCD）。S-CCD 在土地扰动连续监测（COLD）方法中引入状态空间模型，把趋势和季节性视为随机过程，可以递归建模卫星观测的时间动态。定量精度评估基于通过概率抽样获得、分布在美国本土连续 48 州的 3782 个基于 Landsat 的扰动参考样地（30 m）。验证表明，S-CCD 的总体精度（最佳 F1）为 0.793，漏检率为 20%，误检率为 21%，F1 略高于 COLD（0.789）。另选分别受到野火和虫害影响的两个扰动区开展地图定性分析。定量与定性分析均表明，对于引起细微或渐进光谱变化的扰动，S-CCD 的漏检少于 COLD。S-CCD 的全递归处理方式也有利于实时监测，确认一半扰动事件所需时间比 COLD 更短（126 天对 166 天），计算速度最高可达约 4.4 倍。本研究面向林分健康的近实时监测和大范围制图需求，为使用稠密 Landsat 时间序列开展业务化变化检测提供了新方法。

**关键词** 时间序列分析、森林扰动、状态空间模型、卡尔曼滤波、Landsat、近实时。

## 1. 引言

过去二十年，随着气温升高和干旱持续，全球许多地区有记录的森林扰动频率及严重程度有所增加（Dale et al., 2001；Seidl et al., 2017；Turner et al., 1998），例如虫害暴发（Kautz et al., 2017；Paritsis and Veblen, 2011）、野火（Pechony and Shindell, 2010；Westerling, 2016）和干旱（Allen et al., 2015）。森林扰动通过木材氧化和分解直接向大气排放碳（Masek et al., 2008），也显著影响国有林气候调节和生物多样性保护等生态系统服务（Curran and Trigg, 2006）。因此，有必要准确、及时、系统地获取森林扰动的范围、时间和幅度，以开展预警和有效管理，防止林地进一步损失（Rogan and Mietkiewicz, 2015）。

几十年来，卫星遥感一直是业务化森林监测的重要数据来源（Pasquarella et al., 2017）。Landsat 档案开放（Woodcock et al., 2008）后，更容易利用长期一致的 Landsat 时间序列表征森林扰动（Zhu, 2017）。与中分辨率成像光谱仪（MODIS，250–1000 m）等较粗分辨率的数据相比，Landsat 可提供约 40 年、空间分辨率更高（30 m）的全球观测记录（Masek et al., 2013）。因此，Landsat 常被视为刻画各类扰动事件的优选免费遥感数据源（Cohen et al., 2017；Cohen et al., 2016；Kennedy et al., 2014；Ye et al., 2018）。Landsat 分析就绪数据（ARD）的发布，使大范围森林扰动自动监测更容易（Dwyer et al., 2018）。Landsat ARD 将可用的 Landsat-4、-5 TM、Landsat-7 ETM+ 和 Landsat-8 OLI/TIRS 数据统一划分到阿尔伯斯等积圆锥（AEA）投影网格，使用一致的地理配准和大气校正，达到可直接使用所需的科学与处理标准（Zhu, 2019）。用户只需进行少量预处理，便于开展长时段、大尺度的时间序列分析（Dwyer et al., 2018）。

研究人员已开发多种卫星时间序列方法来检测和表征土地覆盖变化（Kennedy et al., 2010；Verbesselt et al., 2010a；Zhu and Woodcock, 2014b；Zhu et al., 2012）。这些方法常按监测策略分为离线和在线监测（Bullock et al., 2019；Zhu, 2017）。离线监测在时间序列数据收集完成后回溯分析，以重建森林扰动历史，代表方法包括 LandTrendr（Kennedy et al., 2010）、DBEST（Jamali et al., 2015）及集成方法（Bullock et al., 2019）。在线监测及时处理不断获得的新观测，适用于近实时监测。代表方法有加性季节与趋势断点监测（BFAST Monitor）（Verbesselt et al., 2012）和连续变化检测与分类（CCDC）（Zhu and Woodcock, 2014b；Zhu et al., 2020），两者也可用于离线监测。BFAST 最初为 MODIS 时间序列分段而设计（Verbesselt et al., 2010a），后来修改为 BFAST Monitor，用于近实时检测与干旱有关的植被扰动（Verbesselt et al., 2012）。BFAST Monitor 是只使用单个光谱波段或指数的单变量方法。已有研究指出，森林扰动具有多光谱表现，因此多波段或多指数输入通常更合适（Cohen et al., 2017；Zhu et al., 2020）。

CCDC 是多变量时间序列模型，利用所有可用的 Landsat 4–8 数据表征变化并进行土地覆盖分类（Zhu and Woodcock, 2014b）。CCDC 先用 Fmask（Zhu and Woodcock, 2012）和 Tmask（Zhu and Woodcock, 2014a）筛除云、云影和积雪，再用剩余的无云观测为各波段构建谐波模型。当监测窗口内波段实测与预测反射率的最小差异超过预设变化阈值时，确定一个代表扰动时间的断点（Zhu and Woodcock, 2014b）。近期在 CCDC 基础上开发了土地扰动连续监测（COLD）算法（Zhu et al., 2020）。COLD 引入扰动提取、经时间调整的均方根误差（RMSE）及用于确认扰动的变化角等改进。COLD 的一项重要发现是，把谐波模型更新频率从 CCDC 的每隔一段时间更新提高到每次观测都更新，可减少约 20% 的误检（Zhu et al., 2020）。Zhu 等人（2020）使用在美国本土连续 48 州随机抽取的 7200 个 Landsat 时间序列样地测试 COLD，报告其精度高于 CCDC。Cohen 等人（2017）报告的 CCDC 误检率和漏检率约为 20% 和 82%。COLD 对多种土地扰动的漏检率为 27%，误检率为 28%。

尽管 COLD 提高了变化检测精度，仍存在限制其业务化监测的问题。第一，计算成本高。据我们测试，原 MATLAB 软件处理一个 Landsat ARD 瓦片的 1000–3000 景影像约需 5000 计算小时，限制了其在科学研究、尤其是州级或大陆级大范围制图中的应用。速度慢源于逐观测更新模型（Zhu et al., 2020）。例如，一个像元有 500 次无云观测，完成该像元检测就需用最小绝对收缩与选择算子（LASSO）重新训练模型约 500 次。每有新观测便从头重建模型，产生了重复计算。第二，COLD 的前身 CCDC 旨在检测突发土地覆盖变化，对引起中小幅度光谱变化的扰动帮助较小（Brown et al., 2019；Cohen et al., 2017；Zhu et al., 2020）。可能的原因是，CCDC 将渐变识别为谐波回归模型的斜率，未将其归因于某一具体日期的变化（Bullock et al., 2019）。COLD 缓解了这个问题，但未完全解决，例如「胁迫」类别的生产者精度只有 60%（Zhu et al., 2020）。第三，现有流程还无法完全实现业务化近实时监测。COLD 内存开销大，每次有新观测都要加载全部影像，更新系数并计算经时间调整的 RMSE；此外，最小 RMSE 等步骤还需要当前监测日期之后采集的数据。将这些步骤改成递归形式，可避免每次有新观测都加载全部历史影像，显著提高近实时场景下的计算效率。

论文撰写时，大多数业务化近实时产品依赖 MODIS，例如 Terra-i（Reymondin et al., 2012）和 FORMA 预警系统（Hammer et al., 2014）。据作者所知，全球土地分析与发现（GLAD）是当时唯一在 Landsat 像元尺度近实时监测林地的业务系统（Hansen et al., 2016）。GLAD 用预训练决策树对无云观测分类，四次连续观测中至少两次被分为扰动就发出预警。该产品针对热带常绿林设计和实施，未考虑物候变化，因此它在中高纬度地区的表现尚不清楚，因为那里的扰动信号在光谱上常与季节性落叶相似。

本研究介绍新算法随机连续变化检测（S-CCD），旨在通过递归方式从 Landsat 时间序列中检测各类森林扰动。S-CCD 将状态空间理论引入 COLD 框架，目标是提高检测精度，尤其是在保持低误检率的同时识别小幅光谱变化，提供业务化近实时监测框架，并提升计算效率，以实现大范围长期森林扰动表征。

下文先直观说明作为数学基础的状态空间模型与卡尔曼滤波（第 2 节），再介绍 S-CCD 与 COLD 不同的步骤（第 3 节）、参考数据和验证指标（第 4 节）、定量和定性评估结果（第 5 节），以及 S-CCD 的优势与未来工作（第 6 节）。论文此处指向第 5.3 节介绍用 C 语言实现的 S-CCD 和 COLD 高性能软件包。

## 2. 状态空间模型与卡尔曼滤波

新方法基于状态空间模型（SSM）。这是成熟的时间序列数学框架，用一组潜在状态变量解释实测值的动态。SSM 有两项随机性假设。第一，观测由两部分相加得到，即与数据自身不确定性相关的随机项「观测噪声」$\epsilon_t$，以及称为「状态」的潜在变量向量 $\alpha_t$。第二，状态随时间随机演化，并受「过程噪声」$\eta_t$ 影响。与 BFAST 和 CCDC 使用的谐波回归等经典分解模型不同，SSM 允许趋势和周期成分随机演化（图 1），因此我们将方法称为随机连续变化检测。

一般高斯 SSM 可写为以下观测方程（1）与状态方程（2）（Durbin and Koopman, 2012）。

$$
y_t=Za_t+\epsilon_t,\qquad \epsilon_t\sim N(0,H)\tag{1}
$$

$$
a_{t+1}=Ta_t+\eta_t,\qquad \eta_t\sim N(0,Q)\tag{2}
$$

其中，$y_t$ 为时刻 $t$ 的观测。$\epsilon_t$ 与 $\eta_t$ 是彼此独立的随机变量，均服从均值为 0 的正态分布，其方差分别为 $H$ 与 $Q$。$Z$ 是一个由 0 和 1 构成的系统矩阵，指明哪些状态项直接参与形成观测。$T$ 是描述状态向量如何随时间演化的转移矩阵。$Q$、$Z$ 和 $T$ 的数学定义见附录。状态空间表示在结构时间序列的统计处理中很重要，因为它允许以状态变量显式建模各结构成分（Brockwell and Davis, 2013；Durbin and Koopman, 2012）。遥感时间序列通常具有「趋势 + 周期」结构（Eastman et al., 2013；Verbesselt et al., 2010b；Zhu and Woodcock, 2014b），所以 SSM 有较好的应用前景。

趋势状态在 SSM 中写为随机游走模型。

$$
\mu_{t+1}=\mu_t+\xi,\qquad \xi\sim N(0,\sigma_{\xi}^2)\tag{3}
$$

其中 $\xi$ 为趋势的过程噪声。周期过程需要用两个状态变量描述。

$$
c_{t+1}=c_t\cos\lambda_c+c_t^*\sin\lambda_c+\omega_t,\qquad \omega_t\sim N(0,\sigma_\omega^2)\tag{4}
$$

$$
c_{t+1}^*=-c_t\sin\lambda_c+c_t^*\cos\lambda_c+\omega_t^*,\qquad \omega_t^*\sim N(0,\sigma_{\omega^*}^2)\tag{5}
$$

其中 $\lambda_c$ 为周期频率，$\omega_t$ 与 $\omega_t^*$ 为独立的过程噪声项。$c_t$ 是主要周期状态，$c_t^*$ 为辅助状态变量，仅用于实现递归计算，不参与预测 $y_t$，因此在 $Z$ 中对应元素为 0。经典「趋势 + 年周期 + 半年周期」模型的状态向量 $a_t$ 因而可写为 $[\mu_t,c_{t,\mathrm{annual}},c_{t,\mathrm{annual}}^*,c_{t,\mathrm{semi}},c_{t,\mathrm{semi}}^*]$。

卡尔曼滤波是状态空间模型最常见的求解工具。它最初用于估计阿波罗计划航天器的实时轨迹（Schmidt, 1981），随后用于线性系统控制（Davis and Vinter, 1985）和计量经济建模（Pasricha, 2006）等领域。近期也用于改进基于卫星的时间序列分析，例如作物物候估计（Vicente-Guijalba et al., 2014）、合成 NDVI 影像（Sedano et al., 2014）和近实时落叶监测（Olsson et al., 2016）。卡尔曼滤波可使均方误差最小，从而得到最优估计，并通过递归预测在新测量到达时立即处理（Durbin and Koopman, 2012；Kalman, 1960）。因此，可将其用作卫星近实时监测的基础工具。

图 2 说明卡尔曼滤波如何递归调整模型系数和预测值。向时间序列加入 2000 年 12 月 27 日的新观测时，一步预测值（橙色实心点）与新观测（绿色十字）的差异称为「新息」。在卡尔曼滤波中，新息可分为观测噪声和新观测带来的模型更新两部分。卡尔曼增益是分配给实际模型更新的相对权重，可根据状态协方差与观测噪声估计。计算增益后，滤波器用它滤除新息中的观测噪声，调整模型系数以与剩余部分即滤波状态（蓝点）一致，得到新的拟合曲线（橙色虚线）。滤波状态或调整后的系数将用于预测下一次观测。

植被动态常表现为复杂趋势，单一线性模型未必能充分近似（Burkett et al., 2005；Zhao et al., 2019）。SSM 与卡尔曼滤波允许状态随机变化，避免经典分解模型假设线性趋势和季节性固定的局限，从而揭示复杂的时间序列动态、捕捉更多局部波动（Brockwell and Davis, 2013）。动态建模的灵活性改善模型拟合。变化幅度往往用 RMSE 等拟合指标进行标准化，因此更好的拟合可能提高对细微变化的敏感性。对卫星时间序列，状态空间分析还具有三项优势：可简单处理缺失数据（见附录），适用于不规则采样的卫星时间序列；显式考虑有噪声的遥感数据中的测量不确定性；递归计算效率高。

## 3. 方法

S-CCD 的工作流程包括数据准备、模型初始化和连续监测（图 3）。算法以地表反射率产品的五个光谱波段（绿、红、近红外 NIR、短波红外 SWIR1 和 SWIR2）为输入。Zhu 等人（2020）报告，仅用这五个波段的结果优于再加入植被指数的结果。S-CCD 的数据准备沿用 COLD 的步骤，见 Zhu 等人（2020）第 3.1.1 节。

### 3.1. 构建初始模型

使用 Fmask（Zhu and Woodcock, 2012）、模型初始化窗口和 Tmask（Zhu and Woodcock, 2014a）得到无云时间序列后，S-CCD 沿用 Zhu 等人（2020）的稳定性检验和回看流程，寻找作为变化识别统计基准的稳定阶段。S-CCD 将初始化窗口所需的最少无云观测数从 12 提高到 18。初始化窗口界定启动连续建模的稳定期。新方法假定时间序列固定为「趋势 + 年周期 + 半年周期」结构，相当于六系数谐波模型。LASSO 回归建议的最小观测窗口为「系数数量 × 3」，因此最少观测数设为 18。为何选用六系数模型而省略含三周期成分的八系数模型，见第 6 节。

### 3.2. 状态空间模型（SSM）初始化

开始连续监测前，S-CCD 还需初始化状态空间模型的参数和结构要素，包括观测噪声 $H$、过程噪声 $Q$、初始状态 $a_0$ 和初始协方差 $P_0$。

$H$ 与 $Q$ 是两个最重要的 SSM 参数，分别代表观测和各随机过程的不确定性。文献通常采用拟牛顿数值搜索算法做最大似然估计（Durbin and Koopman, 2012；Helske, 2016）。初始测试发现，拟牛顿算法处理数百万个像元级时间序列时效率较低。为解决这个问题，我们设计了快速估计 $H$ 和 $Q$ 的方法，以及依据初始 LASSO 回归估计 $a_0$ 和 $P_0$ 的新方法，详见补充材料第 S1 节。

### 3.3. 按时间调整的前瞻窗口

与其他 CCDC 类方法一样，S-CCD 对每次新采集的无云观测，在一组连续异常观测中比较预测值与实测值。这组观测称为「前瞻窗口」（peek window）（Davis et al., 2017）。COLD 通过计算整个时间序列的重访间隔中位数，确定所需连续观测数。如果中位间隔短于 Landsat 通常的 16 天，窗口需要纳入更多连续观测，同时相应降低所有观测必须超过的概率阈值（Zhu et al., 2020）。该方法需要完整时间序列才能算出中位重访间隔。我们为 S-CCD 开发了完全在线的窗口调整方法。调整后的窗口取同时满足两个条件的最少观测数，即默认的最少连续观测数 $\mathit{conse}_{\mathrm{def}}$，以及窗口的最小时间跨度 $\mathrm{min\_peek\_days}$。

$$
\mathit{conse}_{\mathrm{def}}=\min\{x\mid x\geq\mathit{conse}_{\mathrm{def}}\ \mathrm{and}\ \operatorname{span}(x)\geq \mathrm{min\_peek\_days}\}\tag{6}
$$

默认连续观测数 $\mathit{conse}_{\mathrm{def}} = 6$。$\mathrm{min\_peek\_days}$ 与扰动事件影响植被的持续时间有关。设置过长时，扰动信号可能受到森林事后恢复的影响。设置过短时，土壤水分变化等无关短期变化可能被误判为扰动。我们测试了若干短于通常前瞻窗口长度的最小天数，例如 60、70 和 80 天。设为 80 天效果最好（见补充材料图 S1）。当前瞻窗口中连续观测数超过默认值时，按 Zhu 等人（2020）的公式 S4 调整概率阈值。

相比 COLD，新窗口还能考虑 Landsat 观测频率随空间及时间变化的情况。时间序列较早的片段，例如 1999 年搭载 ETM+ 的 Landsat 7 发射前，观测往往比近期稀疏。投入运行的 Landsat 传感器数量引起观测频率大幅改变，影响了 CCDC/COLD 的变化检测记录（Brown et al., 2019）。尤其在 Landsat 8 OLI 发射后，观测频率较高时往往检测率也更高，其中包含短暂森林变化造成的误检。新方法允许一条时间序列在不同窗口使用不同的连续观测数，并依据窗口内的局部时间密度调整，因为窗口由扰动信号持续的天数这一物理特征定义。

### 3.4. 递归计算经时间调整的 RMSE

用预测值与观测值之间的差的平方，评估当前前瞻窗口偏离稳定阶段的程度。RMSE 用于标准化这种差异，对断点判定很重要。由于 RMSE 在完整时间序列中往往呈年周期模式（Zhu et al., 2015），COLD 用与前瞻窗口时间最接近的 24 次观测计算经时间调整的 RMSE。用于业务化近实时监测时，每接收一次新观测，COLD 就需要把所有影像重新加载到模型中计算该指标。我们设计了一种新的递归方法，按一年中的日序（DOY）分别对无云观测数（图 4A）和 RMSE 的平方（图 4B）建直方图，从而避免每次都处理全部影像。两张直方图各有 61 个分箱，每箱宽 6 天，每有新观测便更新。计算新观测的经时间调整的 RMSE 时，从前瞻窗口中间日期所在分箱开始（图 4A 的步骤 1），每次向左右各扩展一箱，直到窗口至少包含 24 次观测（图 4A 的步骤 3）。根据观测数直方图与时间 RMSE 直方图，对最后窗口的 RMSE × RMSE 求平均，得到文中所述的时间 RMSE。

为实现近实时监测，每个波段 RMSE 的最小值采用动态最小 RMSE，即时间滞后 1 阶的 madogram。Zhu 等人（2020）使用静态最小值。此处每年以全部历史无云观测更新 madogram。

S-CCD 的新 RMSE 如下，其中 $b$ 为 Landsat 波段索引。

$$
\mathrm{RMSE}_b=\max(\mathrm{recursive\_temporal\_RMSE}_b,\mathrm{dynamic\_min\_RMSE}_b)\tag{7}
$$

对前瞻窗口中的第 $n$ 次观测，标准化变化向量 $\mathrm{SCV}_n$ 是五个波段（绿、红、近红外、SWIR1、SWIR2）的多光谱实测值减去一步预测值，再分别除以对应波段的 RMSE。

$$
\mathrm{SCV}_n=\left[\frac{y_{n,1}-\hat y_{n,1}}{\mathrm{RMSE}_1},\frac{y_{n,2}-\hat y_{n,2}}{\mathrm{RMSE}_2},\ldots,\frac{y_{n,5}-\hat y_{n,5}}{\mathrm{RMSE}_5}\right]\tag{8}
$$

与 COLD 相似，变化幅度（CM）作为断点指标，按公式（9）取前瞻窗口内各标准化变化向量的最小平方范数。CM 服从自由度为 $k$ 的卡方分布（Zhu et al., 2020），$k$ 为所用光谱波段数，在这里是 5。若 CM 满足下面的条件，就判定为候选断点。$P$ 表示前瞻窗口内的全部观测。

$$
\mathrm{CM}=\min_{n\in P}\left\{\|\mathrm{SCV}_n\|^2\right\}\sim\chi^2(k)>\chi_{\mathrm{threshold}}^2(5)\tag{9}
$$

### 3.5. 以角度离散度确认变化

短期噪声和系统性噪声也可能使前瞻窗口内所有观测的变化幅度较大。扰动信号应在多个地表反射率波段上具有一致的变化方向。因此，通过卡方检验后，时间序列模型还要根据变化角的一致性确认变化。COLD 在相邻变化向量的平均夹角小于 45° 时确认断点。我们发现，该策略对离群值较敏感。例如，六次连续观测中有一个离群值时，五组相邻对中有两组会受影响，占候选角的 40%。一个窗口有两个离群值时，超过半数的相邻对会有偏差。为此，我们设计了新的变化角指标「角度离散度」，即第 $n$ 次观测的标准化变化向量 $\mathrm{SCV}_n$ 与中位标准化变化向量 $\mathrm{MedSCV}$ 之间的夹角。这里以中位变化向量代表扰动的平均光谱响应。理想情况下，扰动观测应集中于中位变化向量附近。前瞻窗口的「平均角度离散度」（公式（10））表示各候选变化向量偏离中位变化向量的平均角度。我们比较了 COLD 的平均夹角阈值 45° 和平均角度离散度阈值 30°、45°，发现后者设为 30° 时效果最好（补充材料图 S2）。平均角度离散度对窗口内离群值更稳健。例如，默认窗口的六个变化角中，一个离群值只影响一个角，即 16.7%。

$$
\text{Mean Angular Spread}=\frac{1}{\mathit{conse}_{\mathrm{adj}}}\sum_{n=1}^{\mathit{conse}_{\mathrm{adj}}}\theta(\mathrm{SCV}_n,\mathrm{MedSCV})<30^\circ\tag{10}
$$

### 3.6. 用卡尔曼滤波更新模型

对判为无变化的观测，以 0.99999 为变化概率阈值剔除非连续离群值，与 Zhu 等人（2020）相同。通过离群值检验的观测输入系统，由卡尔曼滤波更新模型（见附录）。卡尔曼滤波的更新运算简单，省去每次重建 LASSO 回归的计算。

### 3.7. 识别扰动

上述程序检测到的断点可能与森林扰动或恢复有关。最后一步是找出扰动导致森林健康下降的断点。典型的森林扰动会使近红外下降，红光和短波红外升高。这些变化未必同步。例如，森林受到山松甲虫侵袭时，水分胁迫通常先使短波红外升高，随后红光升高，最终因针叶脱落导致近红外下降。为此，我们根据中位标准化变化向量 $\mathrm{MedSCV}$（第 3.5 节）构造「扰动证据」指标（公式（11）），用于综合分析多个波段。判定为扰动的断点须满足扰动证据大于零。

$$
\text{Disturbance evidence}=\mathrm{MedSCV}_{\mathrm{RED}}-\mathrm{MedSCV}_{\mathrm{NIR}}+\mathrm{MedSCV}_{\mathrm{SWIR1}}>0\tag{11}
$$

我们以 0、−0.01、−0.02 和 −0.03 为阈值，将「扰动证据」与 COLD 扰动提取方法比较。原文列出上述四个数值，并报告在五个阈值下，「扰动证据」的 F1 都高于其他 COLD 扰动提取方法（补充材料图 S3）。

### 3.8. 扰动概率

在近实时监测中，扰动事件尚未确认时，扰动概率表示新观测属于扰动的模糊隶属程度。GLAD（Hansen et al., 2016）、COLD（Zhu et al., 2020）和 NRT-CCDC（Tang et al., 2020）计算当前连续异常观测数与所需总观测数的比值，其中异常指变化幅度超过阈值。S-CCD 按自然日定义前瞻窗口，以「异常天数」除以确认扰动所需天数 $\mathrm{min\_peek\_days}$ 计算扰动概率。「异常天数」指自最后一次稳定观测起，当前连续异常观测所跨的天数。扰动概率有助于在统计上确认扰动前作出早期管理决策，见第 5.3 节。

## 4. 研究区、数据和性能评估

算法性能从三方面评估。先对照全国性森林扰动数据集做定量精度评估，再对两个选定的扰动区做大范围定性评估，同时分析近实时监测的时效性。定量评估采用森林扰动基准数据库，包含美国本土连续 48 州的 3782 个基于 Landsat 的森林样地。其扰动时间和类型已通过多源数据判读（Cohen et al., 2016；Zhu et al., 2020）。其中 2704 个未受扰动，1078 个受过扰动，共发生 1413 次扰动。有的样地先后发生火灾、采伐等多次扰动。最常见的成因是采伐（903 次），其次是机械扰动（149 次）、胁迫（141 次）、火灾（127 次），以及水文、风、碎屑、土地利用变化等其他成因（83 次）。扰动成因分类详见 Cohen 等人（2016）。图 5 为 Landsat 样地的空间分布，标有未受扰动或扰动次数。随机选取 50% 的参考样本（1891 个 Landsat 样地）进行算法开发和参数校准，其余 50% 作为留出验证集，比较 S-CCD 与 COLD。

不同算法对扰动幅度的敏感性可能随变化概率阈值而不同。因此，以 0.90、0.925、0.95、0.975、0.99 为阈值评估漏检率和误检率。F1 兼顾漏检与误检，用于评价整体性能。漏检率、误检率和 F1 的定义与 Zhu 等人（2020）相同。

$$
\text{F1 score}=2\frac{(1-\mathrm{commission})(1-\mathrm{omission})}{2-\mathrm{commission}-\mathrm{omission}}\tag{12}
$$

为比较两种算法的大范围监测表现，我们做了基于地图的定性比较，选用分别受火灾和虫害影响的两个 Landsat ARD 瓦片。火灾区域位于科罗拉多州西南部的圣胡安及里奥格兰德国家森林。2013 年 6 月至 7 月，Papoose 火灾烧毁约 200 km² 森林（Verdin et al., 2013）。受灾区主要为恩格尔曼云杉（*Picea engelmannii*）和亚高山冷杉（*Abies lasiocarpa*）（Carlson et al., 2017）。火灾由雷击引起，2013 年 6 月 19 日发生并向东南蔓延，2013 年 7 月 19 日的降水明显减弱了火势（Cyphers et al., 2019；United States Department of, 2014）。我们下载了 1996–2019 年（原文标为 25 年）的全部 Landsat ARD 影像进行分析，对应瓦片 10/10。参考图为 GeoMAC 制图应用提供的该场火灾边界图（<https://rmgsc.cr.usgs.gov/outgoing/GeoMAC/>）。美国地质调查局（USGS）负责的 GeoMAC 根据事件情报、GPS 数据及卫星红外影像更新火灾边界（Walters et al., 2011）。据作者所知，这是该场火灾最准确的边界图。

第二处研究区位于美国新英格兰南部，包括马萨诸塞州南部、康涅狄格州东北部和罗得岛州西北部，用于分析舞毒蛾（*Lymantria dispar*）侵害。该城郊地区森林覆盖占 56.7%，其中阔叶林为 34.8%、混交林 17.8%、针叶林 4.1%，另有 26.7% 开发用地及 10.8% 湿地。区内一些地点自 2015 年起出现舞毒蛾暴发，2017 年达到高峰（Pasquarella et al., 2018）。舞毒蛾侵害可消耗大量叶片，有时一到两个生长季就近乎完全落叶（Townsend and Eshleman, 2004），但次年往往很快开始恢复，因此变化信号通常短暂（Vogelmann et al., 2016）。受害林分通常有至少两个优势树种，且多为不同林龄和树体大小的群体（Hart and Veblen, 2015）。不同树种的混合光谱响应使检测更难。我们下载并预处理了 Landsat ARD 瓦片 30/6 的 2010–2019 年全部影像。参考数据采用美国农业部（USDA）每年发布的航空检测调查（ADS）[^1]，以目视勾绘的多边形标出不同虫害与病害。研究报告称，2012 年之后的 ADS 与地面参考数据高度一致，落叶类损害漏检率为 4%、误检率为 5%（Coleman et al., 2018）。虽然 ADS 的最小制图单元 5 ha 相对较粗，但有助于在大范围内确定森林病虫害的空间分布（Hart and Veblen, 2015；Preisler et al., 2012）和发生时间，尤其是 2012 年之后的扰动。

为评估近实时监测的时效性，我们采用「预警–延迟关系曲线」（Tang et al., 2019）。与大部分时间序列算法一样，COLD 和 S-CCD 都要用连续观测确认扰动信号，所以预警会有延迟。我们将预警延迟定义为扰动起始日与确认日之差。研究以 Landsat 首次观测到森林扰动信号的日期估计扰动起始日。它未必等于实际扰动开始的日期，但在缺乏可靠历史资料时，是一致估计起始日期的最佳依据。原参考数据只记录到年，因此我们随机选取 500 个受扰动样地（约占总数的 50%，共有 665 次扰动事件），逐一可视化 Landsat 时间序列并重新判读扰动起始日期。依据这一精确至日的参考集构建预警–延迟曲线，比较近实时监测在不同延迟下的扰动检出率，即已确认参考事件的比例。时效性分析还输出了扰动概率图，以便及时了解扰动进展、减小检测迟滞的影响（见第 5.3 节）。

## 5. 结果

### 5.1. 定量精度评估

在留出验证集（1891 个样地）上，以不同概率阈值测试 COLD 和 S-CCD。每项测试的漏检率、误检率和 F1 见图 6A 的标记注释。在较低的阈值 0.90、0.925 和 0.95 下，S-CCD 的 F1 更高。在较高阈值 0.975、0.99 下，COLD 略好。两者的最佳精度接近。S-CCD 的最佳 F1 为 0.793（阈值 0.95，漏检率 20.1%，误检率 21.4%）。COLD 的最佳 F1 为 0.789（阈值 0.975，漏检率 24.6%，误检率 17.2%）。

还以概率阈值 0.95 评估 S-CCD 和 COLD 对七类森林扰动的表现（图 6B）。在采伐、机械扰动和风扰动类别，两者漏检率很接近。S-CCD 对胁迫和火灾的漏检率更低，对水文和其他类别则表现较差。出乎意料的是，两种算法对火灾的漏检率均较高，而火灾通常会在卫星影像上引起大幅变化（Cohen et al., 2016）。可能的解释是，参考数据中含有仅引起轻微光谱变化的低烈度火灾或地下火。

### 5.2. 定性分析

为做定性比较，我们用 S-CCD 和 COLD 分别检测 Papoose 火灾与舞毒蛾侵害引起的森林扰动时间，两种算法都采用 0.95 的概率阈值。

图 7 展示两种算法对 Papoose 火灾区的检测结果。目视比较表明，对于中高烈度火灾等突发扰动，两种算法的结果非常相似。鉴于该地区自 2010 年起受到云杉甲虫严重影响（Hart and Veblen, 2015），我们仅选取 Papoose 火灾发生的 2013 年所检测到的断点，假设其中大多数与火灾有关。为评估断点时间精度，我们生成了 2013 年断点的月份图。检测到的断点主要在 6 月和 7 月（图 7A、B），与历史记录中的火灾活动期吻合（Cyphers et al., 2019）。为进一步评估受灾制图的空间精度，我们将两个检测图与 GeoMAC 火灾边界图对照。根据高分辨率卫星影像，GeoMAC 将一些裸地误标为火灾受害区，COLD 和 S-CCD 均正确判断其未受扰动（图 7D、E、F）。两张断点月份图中都可见 Landsat 7 扫描线校正器（SLC）故障的条带影响。SLC 关闭使断点日期延后数天到两周，在月份图上可表现为一个月的差异。

舞毒蛾影像（图 8）中，我们将检测到的断点年份与 ADS 数据对照。两种算法检测的扰动大多集中在 2016 年 NLCD 地图的落叶林覆盖区，两种算法识别的扰动年份均与 ADS 吻合，主要在 2016 年和 2017 年。这与历史记录一致。2014–2016 年连续出现异常干燥的春季，舞毒蛾于 2016 年初夏大规模暴发（Pasquarella et al., 2017）。两种算法识别出的受害区均明显少于 ADS。Pasquarella 等人（2017）在新英格兰南部也发现相同现象，因此这些漏检可能来自航空勾绘制图的误检。对比发现，COLD 漏掉了一些舞毒蛾受害区（如图 8A 的蓝色虚线圈），S-CCD 则将同一地区大部分识别为森林扰动。S-CCD 额外检出的区域及其扰动年份与 ADS 总体一致（图 8C 虚线圈），说明这些额外断点与舞毒蛾造成的森林损害有关。研究又选取一个两算法结果不一致的样本像元，可视化其近红外波段时间序列（图 8F、G），发现在舞毒蛾侵害期间出现近红外显著下降的森林扰动信号，从而确认该处 S-CCD 的额外断点并非误检。

### 5.3. 时效性分析

图 9 为基于 500 个精确至日的参考样地绘制的预警–延迟关系曲线，表示参考扰动起始日与算法确认日之间的时间差。曲线越陡，算法确认扰动所需延迟越短。在相同延迟天数下，S-CCD 的扰动检出率通常高于 COLD，说明它发出近实时扰动预警更快。S-CCD 确认 50% 扰动需 126 天，COLD 则需 166 天。由于两算法均漏检部分参考断点，曲线均在约 75% 的检出率处趋于平稳。与其他基于 MODIS 的近实时算法相比，S-CCD 达到 50% 检出率所需的 126 天与使用 MODIS 日观测的 NRT-CCDC 相同，但长于融合 Landsat 和 MODIS 日观测进行扰动检测的 Fusion 2 所需的 82 天（Tang et al., 2019）。

图 10 以一个舞毒蛾受害林分为例，展示首次检测到扰动信号之后约 90 天内的扰动概率变化。图 10A 是完整运行 S-CCD 得到的断点日期。该区域的侵害日期主要集中在 2016 年 6 月 2 日和 6 月 18 日。图 10B–E 显示，扰动概率随时间上升。在初始虫害信号出现 30 天后，该区域的扰动概率普遍超过 0.5（图 10C）。超过 60 天时，部分扰动像元得到确认（图 10D 浅蓝像元）。90 天后，大部分扰动像元已获确认（图 10E）。这说明扰动概率可以连续反映扰动信号的持续时间，管理者可按实际需要选择阈值。例如，使用低于 0.5 的预警阈值并结合空间同质性分析，或可在 Landsat 时间序列首次显示症状后 30–45 天识别舞毒蛾受害区，帮助定位早期虫害，并在其活跃期内遏制种群扩张。

### 5.4. 效率测试与软件实现

我们用 C 语言实现了 COLD 和 S-CCD，软件包「S-CCD」可从 <https://github.com/SuYe99/s-ccd> 下载。软件在 Linux/macOS 桌面环境通过共享内存并行运行两种算法，也已适配高性能计算（HPC）环境。C 语言实现的 COLD 比原 MATLAB 实现快，速度约为其 1.5–2.0 倍。

为测试两个 C 语言实现的效率，我们构造了一条模拟 Landsat ARD 扫描线。它由参考样本中选出的 5000 个像元级时间序列构成，包含 3782 个森林样地和 1218 个非森林样地。为研究监测时长对速度的影响，将每条时间序列裁为 10 年（2008–2017 年）、20 年（1998–2017 年）和 34 年（1984–2017 年）。结果见图 11。使用 34 年记录时，S-CCD 的速度最高约为 C 版 COLD 的 4.4 倍。记录越短，速度提升越小。20 年记录约为 3.5 倍，10 年约为 1.8 倍。S-CCD 主要提高了模型更新环节的效率。时间序列越长，完成检测所需的模型更新越多，因而效率提升更明显。对标准的 20 年 Landsat ARD 时间序列，S-CCD 检测由 5000 个像元组成的扫描线仅需约 6 分钟，检测一景 Landsat ARD 影像约需 500 计算小时。

## 6. 讨论

定量评估表明，S-CCD 与 COLD 的最佳总体精度仅相差 0.4%（图 6A，F1 为 0.793 和 0.789）。主要原因是样地数据库通过全国随机抽样建立，其中 63% 的森林扰动是采伐。对于采伐这类中高强度、树木损害较均一的扰动，两种方法检测强光谱信号的表现很接近（漏检率 16% 与 16.2%）。Papoose 火灾案例的地图评估支持这一结论。

对于干旱胁迫、低烈度火灾等小幅度扰动，S-CCD 的漏检明显少于 COLD（图 6B）。舞毒蛾案例的定性比较支持这一结果。可能的原因是，S-CCD 允许系统结构随时间变化，往往能比假定「线性趋势 + 谐波周期」结构固定的 COLD 更好地拟合数据。我们以全部 3782 个样本计算各波段的平均 RMSE。表 1 表明，在七个波段中，除近红外和热红外外，S-CCD 的平均 RMSE 普遍低于 COLD。两种方法都未用热红外计算变化幅度，因此它不影响断点检测。由于两种方法都用 RMSE 标准化变化幅度，较低的 RMSE 意味着 S-CCD 对小幅光谱变化更加敏感。

S-CCD 的另一个优势是完全在线运行，可直接用于近实时森林监测。S-CCD 改进了 COLD 的多个步骤，通过调整前瞻窗口和递归计算时间 RMSE 等方式实现完全递归的连续监测。其核心是卡尔曼滤波，这种实时算法计算效率较高，所需历史数据较少。COLD 每次都为新观测重建模型，需将所有影像读入系统以重新拟合谐波曲线。S-CCD 初始化后只需更新状态、协方差等参数文件，可使每次监测新观测时的数据输入量减少约 95%。

我们用预警–延迟关系曲线评价近实时场景下识别扰动的时效性（图 9）。图 12 给出了舞毒蛾受害像元的例子，S-CCD 确认变化所需时间更短。主要原因是 S-CCD 采用按时间调整的前瞻窗口，以日历天数定义窗口。COLD 使用固定观测数，此例的重访间隔中位数为 8 天，因此 COLD 的窗口固定为 12 次观测（见 Zhu et al., 2020 补充材料公式 S2）。当前瞻窗口跨越 2016 年 6 月这类无云观测稀少的时段，就要延长窗口才能纳入足够多的观测。S-CCD 则将窗口下限设为 80 个日历日，本例中比 COLD 提前约一个月识别扰动，结果不受该时段观测密度的影响。虽然 S-CCD 需要至少 80 天的异常窗口才确认扰动，但输出的扰动概率允许更早、更灵活地作出决策。例如，图 10 中，像元在舞毒蛾侵害初现 30 天后较一致地达到 0.5 的扰动概率，选用不同概率阈值有望在 80 天之前发出预警。

S-CCD 假定时间序列统一采用趋势、年周期和半年周期成分，相当于六系数谐波模型。Zhu 等人（2020）则建议谐波模型最多用八个系数，含趋势、年周期、半年周期和三周期谐波项（原文写作 frequency = 1/3 year）。我们测试了在 S-CCD 的时间序列结构中加入三周期成分，发现其最佳 F1 从 0.795 降至 0.706（补充材料图 S4）。谐波回归中的三周期成分可视为对年周期和半年周期曲线的补充修正（Eastman et al., 2009）。状态空间模型用另一种方式处理两条曲线未解释的方差。它允许趋势和季节性状态随时间演化（正文引用图 2B），因而能通过结构随时间变化立即吸收未解释方差。另一可能原因是，本研究聚焦森林扰动，而三周期成分往往更适用于农田动态建模。

COLD 的设计目标是检测和表征各类土地扰动，其中包括森林扰动。我们用涵盖多种土地类型的参考数据集测试 S-CCD，其 F1 略低于 COLD（0.69 对 0.71）。测试表明，S-CCD 在波动较大的环境中表现欠佳，容易将草地或裸地水分变化、农业轮作等短期大幅变化误判为扰动。为缓解这一问题，软件允许用户指定研究区掩膜，排除不关心的土地变化区域，同时提高处理效率。还需要进一步研究检测断点的特征，以筛选出仅与目标物理过程相关的断点。另一可能原因是，森林扰动常有 ADS、LANDFIRE 等多种历史数据可供确认，而其他非森林土地扰动缺少可靠参考。非森林样本的质量可能影响最终精度。未来工作将调整 S-CCD 以适应农业变化、城市扩张等应用，并优化概率阈值、$\mathrm{min\_peek\_days}$ 等参数，改进对目标变化成因的检测及土地扰动预警的时效性。

## 7. 结论

我们提出改进的时间序列框架随机连续变化检测（S-CCD），用于近实时监测森林扰动。新方法把状态空间模型引入土地扰动连续监测（COLD）框架，以更短的延迟分析森林动态，并提高计算效率。S-CCD 能准确绘制森林扰动时间和变化幅度，并从时间序列中揭示复杂的非线性动态。它尤其有助于监测导致细微光谱变化的扰动。

## 利益冲突声明

无。

## 致谢

我们感谢美国摄影测量与遥感学会（ASPRS）的 William A. Fisher 奖学金，以及 Albert 和 Norma 与 Howard Geller ’77 捐赠研究奖对 Su Ye 的支持。本研究还得到 USGS–NASA Landsat 科学团队项目「迈向美国本土连续地区 Landsat 地表变化的近实时监测与表征」（项目编号 140G0119C0008）的部分资助，项目授予 Zhe Zhu。本文内容不一定代表美国内政部的观点或政策，提及商标、商业产品或组织也不意味着美国政府为之背书。

## 附录

「趋势 + 年周期 + 半年周期」结构时间序列模型的系统矩阵定义如下。

$$
Z=(1,1,0,1,0)\tag{A1}
$$

$$
Q=\operatorname{diag}(\sigma_\xi^2,\sigma_{\omega,\mathrm{annual}}^2,\sigma_{\omega^*,\mathrm{annual}}^2,\sigma_{\omega,\mathrm{semi}}^2,\sigma_{\omega^*,\mathrm{semi}}^2)\tag{A2}
$$

$$
T=\begin{bmatrix}
1&0&0&0&0\\
0&\cos(\frac{2\pi}{365.25})&\sin(\frac{2\pi}{365.25})&0&0\\
0&-\sin(\frac{2\pi}{365.25})&\cos(\frac{2\pi}{365.25})&0&0\\
0&0&0&\cos(\frac{2\pi}{2\times365.25})&\sin(\frac{2\pi}{2\times365.25})\\
0&0&0&-\sin(\frac{2\pi}{2\times365.25})&\cos(\frac{2\pi}{2\times365.25})
\end{bmatrix}\tag{A3}
$$

一般高斯模型的卡尔曼滤波递推如下。

$$
v_{t,i}=y_{t,i}-Za_{t,i}\tag{A4}
$$

$$
F_{t,i}=ZP_{t,i}Z^{\mathsf T}+H_i\tag{A5}
$$

$$
K_{t,i}=P_{t,i}Z^{\mathsf T}\tag{A6}
$$

$$
a_{t\mid t,i}=a_{t,i}+K_{t,i}F_{t,i}^{-1}v_{t,i}\tag{A7}
$$

$$
a_{t+1,i}=Ta_{t\mid t,i}\tag{A8}
$$

$$
P_{t+1,i}=T(P_{t,i}-K_{t,i}K_{t,i}^{\mathsf T}F_{t,i}^{-1})T^{\mathsf T}+Q_i\tag{A9}
$$

各变量含义如下。

- $y_{t,i}$ 为波段 $i$ 在时刻 $t$ 的观测。
- $v_{t,i}$ 为新息，即波段 $i$ 在时刻 $t$ 的实测与预测之间的差。
- $Z$ 是决定状态向量中哪些成分参与形成观测的系统矩阵。
- $K_{t,i}$ 为卡尔曼增益，表示波段 $i$ 在时刻 $t$ 的新息用于模型更新的相对分量。
- $P_{t,i}$ 为波段 $i$ 在时刻 $t$ 的协方差矩阵。
- $a_{t\mid t,i}$ 为波段 $i$ 在时刻 $t$ 的滤波状态。
- $F_{t,i}$ 为新息 $v_{t,i}$ 的方差。
- $Q_i$ 为波段 $i$ 的过程噪声。
- $H_i$ 为波段 $i$ 的观测噪声。

观测缺失时，没有新息 $v_{t,i}$，状态和协方差矩阵的更新可简化如下。

$$
a_{t+1,i}=Ta_{t\mid t,i}\tag{A10}
$$

$$
P_{t+1,i}=TP_{t,i}T^{\mathsf T}+Q_i\tag{A11}
$$

## 附录 A. 补充数据

本文的补充数据见 <https://doi.org/10.1016/j.rse.2020.112167>。

## 参考文献

Allen, C.D., Breshears, D.D., McDowell, N.G., 2015. On underestimation of global vulnerability to tree mortality and forest die-off from hotter drought in the Anthropocene. Ecosphere 6, 1–55.

Brockwell, P.J., Davis, R.A., 2013. Introduction to Time Series and Forecasting (Springer Science & Business Media).

Brown, J.F., Tollerud, H.J., Barber, C.P., Zhou, Q., Dwyer, J.L., Vogelmann, J.E., Loveland, T.R., Woodcock, C.E., Stehman, S.V., Zhu, Z., Pengra, B.W., Smith, K., Horton, J.A., Xian, G., Auch, R.F., Sohl, T.L., Sayler, K.L., Gallant, A.L., Zelenak, D., Reker, R.R., Rover, J., 2019. Lessons learned implementing an operational continuous United States national land change monitoring capability: the land change monitoring, assessment, and projection (LCMAP) approach. Remote Sens. Environ. 111356.

Bullock, E.L., Woodcock, C.E., Holden, C.E., 2019. Improved change monitoring using an ensemble of time series algorithms. Remote Sens. Environ. 111165.

Burkett, V.R., Wilcox, D.A., Stottlemyer, R., Barrow, W., Fagre, D., Baron, J., Price, J., Nielsen, J.L., Allen, C.D., Peterson, D.L., Ruggerone, G., Doyle, T., 2005. Nonlinear dynamics in ecosystem response to climatic change: case studies and policy implications. Ecol. Complex. 2, 357–394.

Carlson, A.R., Sibold, J.S., Assal, T.J., Negrón, J.F., 2017. Evidence of compounded disturbance effects on vegetation recovery following high-severity wildfire and spruce beetle outbreak. PLoS One 12, e0181778.

Cohen, W.B., Yang, Z., Stehman, S.V., Schroeder, T.A., Bell, D.M., Masek, J.G., Huang, C., Meigs, G.W., 2016. Forest disturbance across the conterminous United States from 1985–2012: the emerging dominance of forest decline. For. Ecol. Manag. 360, 242–252.

Cohen, W.B., Healey, S.P., Yang, Z., Stehman, S.V., Brewer, C.K., Brooks, E.B., Gorelick, N., Huang, C., Hughes, M.J., Kennedy, R.E., 2017. How similar are forest disturbance maps derived from different Landsat time series algorithms? Forests 8, 98.

Coleman, T.W., Graves, A.D., Heath, Z., Flowers, R.W., Hanavan, R.P., Cluck, D.R., Ryerson, D., 2018. Accuracy of aerial detection surveys for mapping insect and disease disturbances in the United States. For. Ecol. Manag. 430, 321–336.

Curran, L.M., Trigg, S.N., 2006. Sustainability science from space: quantifying forest disturbance and land-use dynamics in the Amazon. In: Proceedings of the National Academy of Sciences of the United States of America, 103, pp. 12663–12664.

Cyphers, L., Mackes, K., Duda, K., 2019. Timber losses from west fork complex fire in Southwest Colorado. For. Prod. J. 69 (4), 272–277.

Dale, V.H., Joyce, L.A., McNulty, S., Neilson, R.P., Ayres, M.P., Flannigan, M.D., Hanson, P.J., Irland, L.C., Lugo, A.E., Peterson, C.J., 2001. Climate change and forest disturbances. BioScience 51, 723–734.

Davis, M.H.A., Vinter, R.B., 1985. Stochastic models. Stoch. Model. Control 60–99.

Davis, B., Guo, S., Smith, K., 2017. Land Change Monitoring Assessment and Projection (LCMAP) Python Implementation of Continuous Change Detection (pyccd). Department of Interior U.S. Geological Survey.

Durbin, J., Koopman, S.J., 2012. Time Series Analysis by State Space Methods: Second Edition (OUP Oxford).

Dwyer, J., Roy, D., Sauer, B., Jenkerson, C., Zhang, H., Lymburner, L., 2018. Analysis ready data: enabling analysis of the Landsat archive. Remote Sens. 10.

Eastman, J.R., Sangermano, F., Ghimire, B., Zhu, H., Chen, H., Neeti, N., Cai, Y., Machado, E.A., Crema, S.C., 2009. Seasonal trend analysis of image time series. Int. J. Remote Sens. 30, 2721–2726.

Eastman, J.R., Sangermano, F., Machado, E.A., Rogan, J., Anyamba, A., 2013. Global trends in seasonality of normalized difference vegetation index (NDVI), 1982–2011. Remote Sens. 5, 4799–4818.

Hammer, D., Kraft, R., Wheeler, D., 2014. Alerts of forest disturbance from MODIS imagery. Int. J. Appl. Earth Obs. Geoinf. 33, 1–9.

Hansen, M.C., Krylov, A., Tyukavina, A., Potapov, P.V., Turubanova, S., Zutta, B., Ifo, S., Margono, B., Stolle, F., Moore, R., 2016. Humid tropical forest disturbance alerts using Landsat data. Environ. Res. Lett. 11, 034008.

Hart, S.J., Veblen, T.T., 2015. Detection of spruce beetle-induced tree mortality using high-and medium-resolution remotely sensed imagery. Remote Sens. Environ. 168, 134–145.

Helske, J., 2016. KFAS: Exponential Family State Space Models in R. arXiv [stat.CO].

Jamali, S., Jönsson, P., Eklundh, L., Ardö, J., Seaquist, J., 2015. Detecting changes in vegetation trends using time series segmentation. Remote Sens. Environ. 156, 182–195.

Kalman, R.E., 1960. A new approach to linear filtering and prediction problems. Int. J. Eng. Trans. A 82, 35–45.

Kautz, M., Meddens, A.J., Hall, R.J., Arneth, A., 2017. Biotic disturbances in northern hemisphere forests–a synthesis of recent data, uncertainties and implications for forest monitoring and modelling. Glob. Ecol. Biogeogr. 26, 533–552.

Kennedy, R.E., Yang, Z., Cohen, W.B., 2010. Detecting trends in forest disturbance and recovery using yearly Landsat time series: 1. LandTrendr—Temporal segmentation algorithms. Remote Sens. Environ. 114, 2897–2910.

Kennedy, R.E., Andréfouët, S., Cohen, W.B., Gómez, C., Griffiths, P., Hais, M., Healey, S.P., Helmer, E.H., Hostert, P., Lyons, M.B., Others, 2014. Bringing an ecological view of change to Landsat-based remote sensing. Front. Ecol. Environ. 12, 339–346.

Masek, J.G., Huang, C., Wolfe, R., Cohen, W., Hall, F., Kutler, J., Nelson, P., 2008. North American forest disturbance mapped from a decadal Landsat record. Remote Sens. Environ. 112, 2914–2926.

Masek, J.G., Goward, S.N., Kennedy, R.E., Cohen, W.B., Moisen, G.G., Schleeweis, K., Huang, C., 2013. United States Forest disturbance trends observed using Landsat time series. Ecosystems 16, 1087–1104.

Olsson, P.-O., Lindström, J., Eklundh, L., 2016. Near real-time monitoring of insect induced defoliation in subalpine birch forests with MODIS derived NDVI. Remote Sens. Environ. 181, 42–53.

Paritsis, J., Veblen, T.T., 2011. Dendroecological analysis of defoliator outbreaks on Nothofagus pumilio and their relation to climate variability in the Patagonian Andes. Glob. Chang. Biol. 17, 239–253.

Pasquarella, V., Bradley, B., Woodcock, C., 2017. Near-real-time monitoring of insect defoliation using Landsat time series. Forests 8, 275.

Pasquarella, V., Elkinton, J.S., Bradley, B.A., 2018. Extensive gypsy moth defoliation in southern New England characterized using Landsat satellite observations. Biol. Invasions 20, 3047–3053.

Pasricha, G.K., 2006. Kalman Filter and its Economic Applications.

Pechony, O., Shindell, D.T., 2010. Driving forces of global wildfires over the past millennium and the forthcoming century. In: Proceedings of the National Academy of Sciences, 107, pp. 19167–19170.

Preisler, H.K., Hicke, J.A., Ager, A.A., Hayes, J.L., 2012. Climate and weather influences on spatial temporal patterns of mountain pine beetle populations in Washington and Oregon. Ecology 93, 2421–2434.

Reymondin, L., Jarvis, A., Perez-Uribe, A., Touval, J., Argote, K., Rebetez, J., Guevara, E., Mulligan, M., 2012. A Methodology for near Real-Time Monitoring of Habitat Change at Continental Scales Using MODIS-NDVI and TRMM (Submitted Remote Sensing of Environment).

Rogan, J., Mietkiewicz, N., 2015. Land cover change detection. In: Thenkabail, P.S. (Ed.), Land Resources Monitoring, Modeling, and Mapping with Remote Sensing, pp. 579–603.

Schmidt, S.F., 1981. The Kalman filter - its recognition and development for aerospace applications. J. Guid. Control. Dyn. 4, 4–7.

Sedano, F., Kempeneers, P., Hurtt, G., 2014. A Kalman filter-based method to generate continuous time series of medium-resolution NDVI images. Remote Sens. 6, 12381–12408.

Seidl, R., Thom, D., Kautz, M., Martin-Benito, D., Peltoniemi, M., Vacchiano, G., Wild, J., Ascoli, D., Petr, M., Honkaniemi, J., 2017. Forest disturbances under climate change. Nat. Clim. Chang. 7, 395–402.

Tang, X., Bullock, E.L., Olofsson, P., Estel, S., Woodcock, C.E., 2019. Near real-time monitoring of tropical forest disturbance: new algorithms and assessment framework. Remote Sens. Environ. 224, 202–218.

Tang, X., Bullock, E.L., Olofsson, P., Woodcock, C.E., 2020. Can VIIRS continue the legacy of MODIS for near real-time monitoring of tropical forest disturbance? Remote Sens. Environ. 249, 112024.

Townsend, P.A., Eshleman, K.N., others, 2004. Remote sensing of gypsy moth defoliation to assess variations in stream nitrogen concentrations. Ecological Applications 14 (2), 504–516.

Turner, M.G., Baker, W.L., Peterson, C.J., Peet, R.K., 1998. Factors influencing succession: lessons from large, infrequent natural disturbances. Ecosystems 1, 511–523.

Verbesselt, J., Hyndman, R., Newnham, G., Culvenor, D., 2010a. Detecting trend and seasonal changes in satellite image time series. Remote Sens. Environ. 114, 106–115.

Verbesselt, J., Hyndman, R., Zeileis, A., Culvenor, D., 2010b. Phenological change detection while accounting for abrupt and gradual trends in satellite image time series. Remote Sens. Environ. 114, 2970–2980.

Verbesselt, J., Zeileis, A., Herold, M., 2012. Near real-time disturbance detection using satellite image time series. Remote Sens. Environ. 123, 98–108.

Verdin, K.L., Dupree, J.A., Stevens, M.R., 2013. Postwildfire Debris-Flow Hazard Assessment of the Area Burned by the 2013 West Fork Fire Complex, Southwestern Colorado. US Department of the Interior, US Geological Survey.

Vicente-Guijalba, F., Martinez-Marin, T., Lopez-Sanchez, J.M., 2014. Crop phenology estimation using a multitemporal model and a Kalman filtering strategy. IEEE Geosci. Remote Sens. Lett. 11, 1081–1085.

Vogelmann, J.E., Gallant, A.L., Shi, H., Zhu, Z., 2016. Perspectives on monitoring gradual change across the continuity of Landsat sensors using time-series data. Remote Sens. Environ. 185, 258–270.

Walters, S.P., Schneider, N.J., Guthrie, J.D., 2011. Geospatial Multi-Agency Coordination (GeoMAC) Wildland Fire Perimeters, 2008 (Data Series).

Westerling, A.L., 2016. Increasing western US forest wildfire activity: sensitivity to changes in the timing of spring. Philos. Trans. R. Soc. B 371, 20150178.

Woodcock, C.E., Allen, R., Anderson, M., Belward, A., Bindschadler, R., Cohen, W., Gao, F., Goward, S.N., Helder, D., Helmer, E., 2008. Free access to Landsat imagery. Science 320 (1011–1011).

Ye, S., Rogan, J., Sangermano, F., 2018. Monitoring rubber plantation expansion using Landsat data time series and a Shapelet-based approach. ISPRS J. Photogramm. Remote Sens. 136, 134–143.

Zhao, K., Wulder, M.A., Hu, T., Bright, R., Wu, Q., Qin, H., Li, Y., Toman, E., Mallick, B., Zhang, X., Brown, M., 2019. Detecting change-point, trend, and seasonality in satellite time series data to track abrupt changes and nonlinear dynamics: a Bayesian ensemble algorithm. Remote Sens. Environ. 232, 111181.

Zhu, Z., 2017. Change detection using landsat time series: a review of frequencies, preprocessing, algorithms, and applications. ISPRS J. Photogramm. Remote Sens. 130, 370–384.

Zhu, Z., 2019. Science of Landsat analysis ready data. Remote Sens. 11, 2166.

Zhu, Z., Woodcock, C.E., 2012. Object-based cloud and cloud shadow detection in Landsat imagery. Remote Sens. Environ. 118, 83–94.

Zhu, Z., Woodcock, C.E., 2014a. Automated cloud, cloud shadow, and snow detection in multitemporal Landsat data: an algorithm designed specifically for monitoring land cover change. Remote Sens. Environ. 152, 217–234.

Zhu, Z., Woodcock, C.E., 2014b. Continuous change detection and classification of land cover using all available Landsat data. Remote Sens. Environ. 144, 152–171.

Zhu, Z., Woodcock, C.E., Olofsson, P., 2012. Continuous monitoring of forest disturbance using all available Landsat imagery. Remote Sens. Environ. 122, 75–91.

Zhu, Z., Woodcock, C.E., Holden, C., Yang, Z., 2015. Generating synthetic Landsat images based on all available Landsat data: predicting Landsat surface reflectance at any given time. Remote Sens. Environ. 162, 67–83.

Zhu, Z., Zhang, J., Yang, Z., Aljaddani, A.H., Cohen, W.B., Qiu, S., Zhou, C., 2020. Continuous monitoring of land disturbance based on Landsat time series. Remote Sens. Environ. 238, 111116.

[^1]: <http://www.foresthealth.fs.usda.gov/portal/Flex/IDS>
