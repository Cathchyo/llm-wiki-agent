# 同质林分的森林扰动早期检测：基于深度学习的欧洲云杉（*Picea abies*）监测

Maximilian Kirsch、Jakob Wernicke、Pawanjeet Singh Datta、Christine Preisach

*IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing*, 18 (2025), 22300–22316. DOI <https://doi.org/10.1109/JSTARS.2025.3603094>.

2025 年 2 月 28 日收稿，7 月 25 日修订，8 月 18 日接收，8 月 26 日发表。本版本日期为 2025 年 9 月 15 日。

本研究部分由德国可再生资源机构（FNR）代表联邦食品和农业部（BMEL）资助，部分由联邦环境、自然保护、核安全和消费者保护部（BMUV）资助。通讯作者为 Maximilian Kirsch。

Maximilian Kirsch 和 Christine Preisach 任职于德国卡尔斯鲁厄应用科学大学智能系统研究组（76187 Karlsruhe, Germany）。通讯邮箱为 <maximilian.kirsch@h-ka.de>。

Jakob Wernicke 和 Pawanjeet Singh Datta 任职于 ThüringenForst 公法机构位于哥达的林业研究与能力中心（FFK，99867 Gotha, Germany）。

© 2025 作者。本文采用[知识共享署名 4.0 国际许可协议](https://creativecommons.org/licenses/by/4.0/)。

## 摘要

气候变化使森林更易受到虫害，导致中欧大面积森林损失，凸显了建立有效、持续监测系统的必要性。基于遥感的方法常依赖需要标注训练数据的监督式机器学习（ML）算法。通过时间序列分析监测时间变化模式，有望更早发现扰动，但需要大量存储资源。本研究利用 Sentinel-2 时间序列数据，探索基于长短期记忆（LSTM）自编码器的深度学习算法在森林健康异常检测中的潜力，例如检测小蠹暴发。该方法无需标注训练数据，可作为监督式机器学习的替代方案。它也比其他时间序列分析方法更节省内存，因为只需输入 26 周的时间序列，就可以建立稳健的模型。本研究从 2018 年至 2024 年底，对德国图林根州的云杉纯林进行了为期 7 年的监测。表现最佳的模型在测试数据上达到了 87% 的检测准确率，能在极早阶段识别 65% 的异常，也就是在可见森林扰动迹象出现前一个多月。与成熟的时间序列突变检测算法 BFAST（加性季节和趋势突变检测）及孤立森林异常检测相比，我们的方法持续在更早阶段检出更高比例的异常。结果表明，基于 LSTM 的自编码器有望以较低的资源开销监测森林健康，从而更及时地应对新出现的威胁。

**关键词**　异常检测、自编码器、小蠹、森林、长短期记忆（LSTM）、遥感、云杉。

## I. 引言

中欧森林日益受到加剧的虫害威胁，气候变化是主要驱动因素。例如，2018 至 2023 年间，德国图林根州约 20% 的森林面积受到小蠹侵染，最终造成当地 2,800 万立方米木材损失 [1]。受灾最严重的是欧洲云杉（*Picea abies*）纯林，主要受到德国最常见的两种小蠹，即 *Ips typographus* 和 *Pityogenes chalcographus* 的侵染。如此严重的森林扰动在德国中部史无前例，在中欧许多以云杉为主的林区也是如此。气候变化带来的胁迫损害森林的整体健康和生长 [2]、[3]。炎热的夏季及伴随的干旱尤其会削弱云杉的防御能力 [4]。喜温小蠹等次生害虫在这种环境下容易大量繁殖，因为其繁殖依赖易受侵染且已经衰弱的树木 [5]、[6]。

虫害造成的灾害难以预测，因而扰动预测颇具挑战 [7]。要遏制小蠹大规模繁殖，需要尽早、准确定位潜在的侵染中心 [8]、[9]。因此，多项研究提出可以用遥感数据检测“绿袭”阶段 [10]、[11]、[12]。不过，学界普遍认为，绿袭检测在大空间尺度上要么不可靠，要么不可行 [9]、[13]、[14]。本研究着重识别森林健康的异常变化模式，将其作为潜在扰动的早期预警信号。早期扰动检测往往缺少带标注的训练数据。基于卫星影像时间序列（SITS）的异常检测可以无监督运行，无需依赖带标注的训练样本来捕捉季节变化 [15]、[16]。常见的 SITS 方法，如加性季节和趋势突变检测（BFAST），通过学习时间变化模式检测偏离正常状态的变化 [17]。另一些方法使用能记住时间序列模式的 LSTM 神经网络等深度学习模型 [18]。多数方法需要每条观测序列有大量历史信息，通常也只监测单变量时间序列，仅通过计算植被指数（VI）利用跨光谱信息 [15]、[16]、[18]。

我们研究了能否利用 Sentinel-2 卫星影像，以基于重构的深度学习时间序列异常检测方法建立早期预警系统。我们构建了 LSTM 自编码器（LSTM-AE），用于以 10 m 空间分辨率实时检测异常，并将其应用于 2018 年至 2024 年底在德国图林根州受严重威胁的云杉林分采集的数据。通过观测和测量林分健康的动态变化，我们希望在整个区域内标记处于扰动早期的异常。该算法采用无监督深度学习，不依赖带标注的训练数据。配合可免费获取的 Sentinel-2 数据，多类用户均可使用此方法。该方法还能减少许多 SITS 方法对大量历史数据的需求，这对降低逐像元分析的内存开销尤其重要。该早期预警系统适合实际森林扰动监测，有望为森林健康管理提供支持。

本文的主要贡献如下。

1. 提出了一种稳健的 SITS 无监督异常检测方法，利用单个像元多光谱通道间的时间关系分析森林健康变化，可以比基于植被指数阈值的静态方法提前数月准确发现异常。
2. 提出了一种使用免费 Sentinel-2 卫星数据的在线异常检测方法。传统 SITS 方法需要较长的历史时间序列，该方法则实时处理新到的数据，在保持检测能力的同时减少对大型时间序列档案的依赖。
3. 使用从一个月到一年的不同窗口长度测试 LSTM-AE，分析时间信息的重要性，在模型性能和历史数据需求之间取得平衡，降低存储开销。
4. 将 LSTM 模型与时间序列突变检测算法 BFAST 和孤立森林异常检测算法（IF）进行比较。我们的模型总体准确率更高，正确提前预测的数量也显著增加。
5. 提出了一种对较早检出给予更高评分的方法，用于比较不同模型的异常检测与早期预警能力，补充常用的性能指标。

## II. 相关工作

由于小蠹暴发对森林生态系统有显著影响，其早期检测是一个重要研究方向。小蠹已经侵入树木而树冠症状尚未显现的阶段称为“绿袭”。即使在现场，这一阶段的受害树也很难识别。绿袭之后是“红袭”，此时可用航空影像识别树冠变色 [14]。

### A. 基于遥感的小蠹检测

使用单期中分辨率卫星影像识别绿袭阶段被认为不可行 [14]。一些研究尝试以机器学习（ML）区分绿袭植被和健康植被。Abdullah 等 [10] 分析了 Sentinel-2 光谱波段和植被指数，并用统计机器学习进行变量筛选，但作者认为结果不适用于林业 [10]。其他研究关注森林胁迫程度变化，利用随机森林分类区分受小蠹侵染的树木和健康植被 [19]。这些监督式机器学习方法依赖带标注的训练数据，而用卫星数据制作可靠标签十分困难，限制了其实际应用。

### B. SITS 分析

SITS 分析广泛用于检测森林扰动，包括小蠹暴发 [11]、[20]、[21]。SITS 的一个主要优势是能够回溯导致红袭等扰动的模式。已有研究用机器学习对 SITS 中的小蠹侵染进行分类。例如，Barta 等 [11] 使用随机森林分析 SITS，识别健康树木与受侵染树木在各项指数上何时开始可区分，并筛选出最能区分两者的 Sentinel-2 光谱波段和植被指数。Abdullah 等 [20] 结合地面实测数据与 SPOT-5 和 RapidEye 的 SITS 数据，研究小蠹侵染与从这些数据估算的树冠叶绿素含量之间的关系。

SITS 研究也常用异常检测。Dutrieux 等 [22] 提出一种模型，识别时间序列的谐波并预测其变化模式，在实际时间序列与预测模式产生较大偏差时标记异常。常用的突变检测模型 BFAST 将时间序列分解为趋势、季节和残差分量来检测变化 [17]，常用于识别植被时间序列中的结构变化 [16]、[23]。序贯分析方法 CUSUM 也被用于识别受侵染树木与标准 SITS 模式之间的偏差 [21]、[24]。另一种无监督异常检测方法是孤立森林（IF）算法。该算法常用于时间序列异常检测 [25]，也已成功用于 SITS [26]。

### C. 深度学习方法

深度学习逐渐应用于基于 SITS 的森林健康分类和扰动检测 [18]、[27]、[28]、[29]。Zhou 等 [28] 提出一种无监督自编码器，通过识别重构误差检测 Landsat 单变量时间序列中的异常。以 LSTM 为代表的循环神经网络（RNN）擅长捕捉植被物候的动态变化，在土地覆盖分类中优于传统方法 [30]、[31]。LSTM 已被用于 Sentinel-1 变化检测 [32] 和基于 MODIS 数据的火烧迹地制图 [18]、[27]。Kong 等 [18] 提出基于 LSTM 的框架来预测时间序列，在预测与观测明显不符时标记扰动。

SITS 扰动检测的近期进展还包括 Schiller 等 [29] 的工作。他们采用基于 Transformer 的模型判断时间序列是否受扰动，甚至能检测子像元级异常。但该模型需要大量带标注的训练数据，训练时使用了 150 万条像元时间序列，每个观测样本也需要四年时间序列作为输入。在森林扰动检测中，高质量标注数据往往有限，长时间序列还会大幅增加存储和计算需求。

LSTM-AE 也广泛用于可再生能源监测、医学信号处理、网络安全以及环境系统中的无监督异常检测 [33]、[34]、[35]、[36]。这类模型能有效捕捉复杂的时间依赖，在多变量情境下尤其如此。但据我们所知，LSTM-AE 在森林监测系统中的应用还未得到充分研究。

本研究使用 Sentinel-2 时间序列研究多变量 LSTM-AE 对云杉林分健康扰动的检测能力。许多已有方法依赖单变量输入、长期历史记录或大量标注，我们的方法通过较短窗口（例如 26 至 52 周）中的多光谱和时间模式识别早期扰动迹象。我们比较不同输入长度，并采用基于重构的无监督框架，旨在尽量减少误报，同时降低数据量和计算开销。该研究可以从较短的多变量序列中无标注地检测早期扰动，弥补了基于 SITS 的森林监测中的一项缺口。

## III. 研究区与数据

本节介绍研究区，包括用于训练和测试的图林根森林和南哈尔茨自然公园，并介绍研究所用的 Sentinel-2 时间序列数据。

### A. 研究区

为评估 LSTM-AE 在早期扰动检测中的潜力，我们回顾分析了 2018 年 1 月至 2024 年 12 月德国中部图林根森林和哈尔茨山脉南部的欧洲云杉（*Picea abies*）林分。2018 年以来图林根州的小蠹侵染造成了大范围森林退化，因此适合开展扰动检测研究。图林根州的经营林主要由欧洲云杉、欧洲山毛榉（*Fagus sylvatica*）和欧洲赤松（*Pinus sylvestris*）组成，部分区域混有其他树种。2018 年前，该地区主要覆盖同龄、单层的云杉林分，这是当时典型的森林结构。2018 年开始的持续干旱引发了当地最严重的森林退化。长期干旱之后，小蠹大范围暴发，约 110,000 公顷以云杉为主的林分因而被皆伐 [1]。

我们使用 ThüringenForst 提供的开放林业制图数据[^1]筛选针叶纯林。由于缺少详细树种数据，我们还使用了图林根州提供的 2023 年 6 月 4 日拍摄的真彩色正射航空影像[^2]，其空间分辨率为 0.2 m。这些影像用于目视识别并选取健康程度各异的云杉纯林。

我们在图林根森林选取了四个训练区和一个较大的测试区，又在图林根州北部的南哈尔茨自然公园选了八个测试区（见图 1）。模型使用健康云杉林分的时间序列进行训练。我们选取树冠呈绿色、目视健康的林块作为训练区，总面积为 28.85 公顷，并分析植被指数（NDVI、DWSI）的时间序列来确认这些区域在观测期内的健康状态。选定的训练区见图 2。

测试区包括多种扰动程度，如健康森林、树冠变色和皆伐。各多边形样区包括 25 至 561 个像元，合计 3,175 个像元（31 公顷）。此外，我们选取了一片由 44,519 个像元组成的连续测试区（445 公顷），覆盖不同扰动阶段，用于制备异常检测地图。

### B. Sentinel-2 时间序列

Sentinel-2 数据具有较高的空间分辨率、较短的重访间隔，且可免费获取，因此被选用于本研究。两颗卫星联合观测能以五天的重访间隔获取高分辨率地表影像 [37]。

我们选用了经大气校正的 Sentinel-2 Level-2A（L2A）数据，其中包含场景分类图（SCL）[38]。SCL 算法将 Sentinel-2 影像中的每个像元划入 12 个类别之一 [39]。这些类别描述云的类型、积雪、有植被和无植被区域。我们用它过滤在某个时间步受云或雪覆盖的像元记录。

每个像元的 Sentinel-2 L2A 数据表示为多变量时间序列，涵盖 2018 年 1 月至 2023 年 12 月的 12 个光谱波段，并整理为带空间和时间索引的表。

## IV. 背景：LSTM 自编码器模型

本节介绍用于小蠹暴发早期检测的无监督深度学习模型及其组成。首先阐述自编码器（AE）的基本功能，再介绍 LSTM 的工作原理，最后说明 LSTM 自编码器的总体功能和结构。

### A. 自编码器

我们构建了一个用于异常检测的自编码器。它是一种通过编码器和解码器两种函数重构输入数据的神经网络 [35]。编码器 $E$ 学习输入数据 $x$ 中最重要的特征，并将其压缩成称为潜空间的低维表征 $z$ [40]。

$$
z=E(x).\tag{1}
$$

解码器 $D$ 将潜空间表征 $z$ 恢复到原始形状，生成重构数据 $\hat{x}$ [40]。

$$
\hat{x}=D(z).\tag{2}
$$

图 3 展示了自编码器的结构及重构过程。

训练时，自编码器优化权重和偏置等参数，将输入 $x$ 与重构结果 $\hat{x}$ 之间的误差降到最低 [41]。用于异常检测时，自编码器只用没有异常的“正常”样本来训练，从中学习关键特征 [42]、[43]。输入与重构数据之间的差异称为重构误差 [41]。异常数据具有非典型特征，难以被准确重构，因此重构误差较高 [44]。根据重构误差的分布选取阈值，超过该阈值时即判定为异常 [44]。

### B. LSTM

我们将 LSTM 纳入自编码器，使其能有效地通过重构检测时间序列中的异常 [35]。LSTM 是一种能高效处理时间序列等序列数据的循环神经网络，在处理过程中可保留时间关系 [35]。LSTM 架构中的一个组件维持长程依赖，另一个传递短期记忆 [45]。每个时间步都会加入新信息，更新单元的记忆 [45]。我们采用的单元是在文献 [46] 的原始 LSTM 模型基础上修改的，引入了遗忘门。文献 [47] 提出的这种单元增加了加权函数，用于确定应从输入中舍弃哪些信息。LSTM 的架构见图 4。

图 4 展示了基本 LSTM 单元的组成和数据流。细胞状态 $C$ 代表长期记忆，隐藏状态 $h$ 存储短期记忆。输入 $x_t$ 表示多变量时间序列在当前时间步的值。单元内还有遗忘门 $f_t$、输入门 $i_t$、候选细胞状态 $\tilde C_t$ 和输出门 $o_t$。权重 $w$、$u$ 和偏置 $b$ 根据输入数据和隐藏状态学习，并应用激活函数 $\sigma$ 或 $\tanh$。图中 $\sigma$ 用蓝框表示，$\tanh$ 用红框表示。

每个 LSTM 单元有三项输入，即当前时间步的数据 $x_t$、前一时间步的细胞状态 $C_{t-1}$ 和隐藏状态 $h_{t-1}$。单元还输出新的细胞状态 $C_t$ 和隐藏状态 $h_t$。

下列公式定义了各门控单元以及 LSTM 单元的信息前向传递。

$$
f_t=\sigma(w_f x_t+u_f h_{t-1}+b_f)\tag{3}
$$

$$
i_t=\sigma(w_i x_t+u_i h_{t-1}+b_i)\tag{4}
$$

$$
o_t=\sigma(w_o x_t+u_o h_{t-1}+b_o)\tag{5}
$$

$$
\tilde{C}_t=\tanh(w_{\tilde C}x_t+u_{\tilde C}h_{t-1}+b_{\tilde C})\tag{6}
$$

$$
C_t=f_t\odot C_{t-1}+i_t\odot\tilde{C}_t\tag{7}
$$

$$
h_t=o_t\odot\tanh(C_t)\tag{8}
$$

其中，$\odot$ 表示两个向量逐元素相乘。

sigmoid 激活函数的计算公式如下。

$$
\sigma(x)=\frac{1}{1+e^{-x}}.\tag{9}
$$

双曲正切激活函数的计算公式如下。

$$
\tanh(x)=\frac{e^x-e^{-x}}{e^x+e^{-x}}.\tag{10}
$$

根据文献 [48]，LSTM 单元的工作过程如下。

式（3）至（5）计算各门控单元。每个门控单元将当前时间步输入 $x_t$ 乘以相应的权重 $w$，将前一时间步的隐藏状态 $h_{t-1}$ 乘以相应的循环权重 $u$，将所得向量相加并加上偏置，再通过 sigmoid 激活函数得到介于 0 和 1 之间的值。各门控单元只有权重和偏置不同，LSTM 单元由此可以忘掉序列中无关的信息 [41]、[45]。

式（6）计算候选的新细胞状态 $\tilde C_t$。与门控单元的公式类似，$x_t$ 和 $h_{t-1}$ 分别乘以对应的权重 $w_C$ 和 $u_C$，所得乘积相加后再加上偏置 $b_C$。结果经双曲正切函数激活，以调节网络中的信息流。

为确定新细胞状态 $C_t$，式（7）将前一细胞状态 $C_{t-1}$ 与遗忘门输出相乘。由于 $f_t$ 介于 0 和 1 之间，它决定了前一细胞状态的保留比例。随后将候选细胞状态 $\tilde C_t$ 与输入门 $i_t$ 逐元素相乘，以决定有多少候选状态被加入新状态。

式（8）定义新的隐藏状态 $h_t$。将新细胞状态 $C_t$ 送入双曲正切函数，得到候选隐藏状态，再将其与输出门 $o_t$ 逐元素相乘，决定候选隐藏状态传递到下一时间步的比例。

### C. LSTM-AE 架构

我们在自编码器中堆叠 LSTM 单元（见图 5）。LSTM 单元能捕捉长程、短程依赖及输入特征间的关系，因此适合多变量时间序列异常检测 [35]、[40]。

我们采用基于文献 [35] 的 LSTM-AE 架构。该文构建了一个 LSTM 自编码器来检测多变量时间序列数据中的分布式拒绝服务攻击[^3]。

在对时间序列应用模型前，将数据切分为预设窗口长度的序列，如 V-A 节所述。各序列内的特征及时间步之间的关系由隐藏的 LSTM 单元计算 [35]。

自编码器的每一层都堆叠了多个 LSTM 单元。在各单元中，长期记忆 $C_{t,i}$ 和短期记忆 $h_{t,i}$ 会随每个新时间步更新，其中 $t$ 是时间，$i$ 是单元编号 [41]。每个单元输出的 $C_{t,i}$ 和 $h_{t,i}$ 会传入自编码器下一层的所有单元。第二层的 LSTM 单元较少，因此信息会被逐步压缩，维度随之降低，同时保留最相关的特征。

编码阶段的最后一层 LSTM 将多变量输入数据压缩成高度紧凑的表征 [41]，构成记为 $Z$ 的潜空间。在数据传入解码器之前，重复向量层将 $Z$ 扩展至与输入序列等长。这些重复向量作为解码器的输入 [35]。

解码阶段逐层展开压缩后的信息，将数据恢复至原来的结构。最后用全连接层调整重构结果的形状，使其与原输入的维度一致 [35]。训练过程中，模型不断优化权重和偏置，尽量降低重构误差，以准确重构输入的多变量时间序列 [35]、[49]。

LSTM 自编码器的处理步骤和数据流见图 5。

图 5 是 LSTM 自编码器数据流的示意图。多变量输入时间序列 $x$ 经编码形成压缩的潜表征 $Z$，也称为特征空间；再对该潜表征解码，得到重构序列 $\hat x$。该图用来说明总体结构和信息流，模型各层的实际配置另见正文。

## V. 早期检测框架

本节介绍所提出的扰动早期检测框架。先说明数据准备，再说明 LSTM 自编码器的初始化、训练和测试，最后介绍新的评估框架。图 6 展示了流程。

### A. 数据准备

如 III-B 节所述，所有观测点的数据均存放在带空间和时间索引的数据框中。预处理时，逐像元处理多变量时间序列。

时间序列每隔五天有一次观测。许多观测受到云或雪的影响，不适合分析，因而被排除。使用 L2A 影像的 SCL 图层，仅保留被归为有植被或无植被的像元观测。如式（11）所示，我们将时间序列分解为趋势、季节分量和残差，再用 Tukey 方法 [50] 去除残差 $R_t$ 中剩余的离群值。

$$
x_t=T_t+S_t+R_t\tag{11}
$$

其中，$T_t$ 为趋势，$S_t$ 为季节分量，$R_t$ 为残差。随后将数据聚合为周值，并填补缺失值，得到时间间隔一致的序列。首先用 Savitzky–Golay 滤波器（SGF）平滑序列，再用指数加权移动平均（EWMA）填补缺失值。SGF 在滑动窗口内进行局部最小二乘多项式拟合，以平滑数据和进行微分。它能在降低噪声的同时识别潜在趋势。已有许多研究使用 SGF 抑制波动和噪声，提高卫星影像时间序列质量 [51]、[52]、[53]、[54]。窗口大小决定平滑时使用的观测数量。若窗口包含 $2S+1$ 个点，其连续观测为 $x_{i-S},x_{i-S+1},\ldots,x_i,\ldots,x_{i+S}$。对每个窗口内的趋势，以最小二乘回归拟合 $r$ 阶多项式。

$$
F(k)=\sum_{j=0}^{r}\beta_j k^j\tag{12}
$$

其中，$k$ 表示数据点在以 $i$ 为中心的局部窗口中的相对位置，$\beta_j$ 为多项式系数，$r$ 为多项式阶数。然后以最小二乘法求取系数，使下式最小。

$$
\min\left\{\sum_{k=-S}^{S}(y_{i+k}-F(k))^2\right\}.\tag{13}
$$

SGF 使用窗口内所有观测，即 $x_{i-S},x_{i-S+1},\ldots,x_i,\ldots,x_{i+S}$，来确定 $t=i$ 时 $x_t$ 的新值。

序列平滑后，用 EWMA 插补填补空缺。该方法在缺失值两侧取相同数量的观测来计算均值。观测与缺失点之间的时间步数越多，权重就按指数衰减。权重为 $w_j=2^{-j}$，其中 $j$ 是与缺失点的时间距离 [55]。

LSTM 自编码器用于处理多变量时间序列。输入序列的长度称为“窗口大小”，它决定模型的观测窗口，也决定运行模型所需的最少历史数据量。首次运行时选择含 52 个观测（一年）的窗口，以覆盖完整的季节周期。健康林分的训练序列和测试序列均按上述方法预处理，并使用相同的窗口大小。

### B. LSTM 自编码器的训练与推理

本节说明模型的构建、训练和评估。为比较不同时间上下文下的性能，分别使用了 4、12、26 和 52 周的窗口。完整过程见算法 1。

#### 算法 1. LSTM 自编码器异常检测

- $Tr$：由健康像元的时间序列组成的训练集。
- $Te$：由健康和不健康像元的时间序列组成的测试集。
- $\tau$：异常检测阈值。
- $ws$：窗口大小。
- $x$：$Tr$ 或 $Te$ 中的时间序列。
- $t$：$x$ 中的时间步。

**训练 LSTM-AE。** 对每个 $ws\in\{4,12,26,52\}$ 和每条 $x\in Tr$，令 $\mathrm{LSTM\_AE}_{ws}\gets\mathrm{train\_model}(x)$。

**LSTM-AE 推理。** 对每个 $ws\in\{4,12,26,52\}$ 和每条 $x\in Te$，计算 $\hat x\gets\mathrm{LSTM\_AE}_{ws}(x)$。若 $|x_t-\hat x_t|>\tau$，则 $\mathrm{Anomaly}_{x,t}=1$，否则为 $0$。

**a) 初始化。** 为初始化模型，我们构建了多层 LSTM 自编码器，用来处理从 Sentinel-2 影像提取的多变量时间序列。选择 B2、B3、B4、B5、B6、B7、B8、B11 和 B12 九个波段作为输入，覆盖植被监测所需的光谱范围。优先选择空间分辨率为 10 m 的波段，使模型更容易识别样区内树冠的细微变化。某些光谱范围没有 10 m 波段，因此选用最合适的 20 m 波段，以捕捉林况在时间和空间上的细微变化。所选波段、中心波长和空间分辨率见表 I。

编码器包含三层 LSTM，单元数依次为 256、128 和 64。前两层之间插入丢弃率为 0.2 的 dropout 层，以防过拟合 [56]。解码器先用重复层将潜空间向量重复到原始窗口长度，再接单元数为 64 和 128 的两层 LSTM，以及一个丢弃率为 0.2 的 dropout 层。最后接一层含 256 个单元的 LSTM，并在每个时间步各自应用时间分布式全连接层，将解码器输出压缩回输入维度[^4]。多层模型的结构与各层可训练参数数量见表 II。

**b) 模型训练。** 定义模型后，我们对 III-A 节所述健康训练区的预处理时间序列进行目视分析，并用植被指数评估健康状态。排除在任意时点受扰动的像元后，得到 2018 至 2024 年间的 2,885 条时间序列。图 7 展示了训练数据中的一个变量（波段）。

接着将各变量缩放到 0 至 1，并按选定窗口大小切分时间序列。初始窗口设为 52，以涵盖完整季节周期。由此得到 17,310 个批次，每个批次包含 52 个时间步和 9 项特征。

模型采用无监督训练，因此无需标注异常或扰动类别。训练目标是学习健康云杉林典型的季节性反射率模式，使模型能准确重构健康森林的时间序列，同时识别小蠹侵染等异常模式 [35]、[41]。

每个 LSTM 单元有四组输入权重（$w_f,w_i,w_C,w_o$）、四组循环权重（$u_f,u_i,u_C,u_o$）和四个偏置（$b_f,b_i,b_C,b_o$）[47]。一层 LSTM 的可训练参数数目如下。

$$
\theta=4\bigl(h(h+i)+h\bigr).\tag{14}
$$

其中，$h$ 表示该层的单元数，$i$ 表示输入特征数，$\theta$ 表示可训练参数数目 [57]。

训练时优化全部参数，使模型尽可能准确地重构正常的时间序列行为 [35]、[41]。图 8 概述了这一过程。

模型使用 Keras API 的 compile 和 fit 方法训练。参数更新采用 Adam 优化算法 [58]，损失函数采用均方误差。通过多次迭代调整权重和偏置，以减小重构误差。主要训练设置包括批大小 128、训练 200 轮、验证集比例 0.28。批大小决定更新参数前处理的训练实例数，训练轮数决定完整遍历数据集的次数。对 26、12 和 4 个时间步的窗口重复此过程，共得到四个模型。

**c) 模型推理。** 推理阶段，模型处理时间序列，并将其压缩为称为潜空间的低维表征。随后将潜空间表征扩展到和输入序列等长，再由解码器进行重构 [41]、[45]（见图 9）。

自编码器内部的数据变换由 LSTM 单元的权重控制，权重在训练阶段优化。由于训练的目标是重构健康序列，输入 $x$ 若含异常，其与重构序列 $\hat x$ 的差异会更大。若时间步 $t$ 上 $\hat x_t$ 与 $x_t$ 在所有特征上的平均绝对误差超过阈值 $\tau$，就判定这一时间步为异常 [44]。

$$
\mathrm{Anomaly}_t=\begin{cases}1,& |x_t-\hat x_t|>\tau,\\0,&\text{其余情况。}\end{cases}\tag{15}
$$

对每个模型，我们都重构测试集中的所有多变量时间序列。各波段根据自身的时间模式、波段间的关系及其时间依赖进行重构。图 10 显示，有些波段在健康区域的重构效果优于不健康的林区。

因此，我们根据不同波段组合的平均绝对误差（MAE）计算调整后的重构误差，以帮助区分健康和不健康的时间点。采用以下组合。

1. `rec_err`：所有波段。
2. `rec_err_adj1`：近红外、红光、红边 1–3、短波红外 I 和 II。
3. `rec_err_adj2`：红边 1–3、短波红外 II。
4. `rec_err_adj3`：近红外、红边 1–3、短波红外 I 和 II。
5. `rec_err_adj4`：近红外、红光、短波红外 I 和 II。

针对每种窗口大小和波段组合分别计算阈值。先将模型用于代表健康林况的时间序列，再取所得重构误差分布的第 99.8 百分位数（0.998 分位数）作为异常检测阈值。

所有数据预处理、时间序列处理、训练及推理均在 R 4.4.2 中完成[^5]。模型在仅使用 CPU 的配置上训练和评估（AMD Ryzen 5 7730U、32 GB 内存）。训练 200 轮，LSTM-AE26 和 LSTM-AE52 分别约需 7.7 小时和 15.8 小时。对一年的时间序列执行推理，平均每像元分别耗时 0.109 秒和 0.094 秒（$n=1211$），其中包括预处理和重构。

### C. 评估框架

如第 II 节所述，遥感森林健康监测中的标注数据极难获得。小蠹侵染开始的确切时间无法由遥感确定 [9]。缺少标注时，评估用于提前发现异常并预测森林扰动的模型十分困难。我们按植被指数阈值判定像元是否发生落叶，并设计了一种评分方法，在落叶日期前后设置异常窗口。窗口内越早检出异常，得分越高。

**a) 落叶阈值。** 多项研究使用植被指数的静态阈值，判断像元内的云杉是否落叶 [59]、[60]。归一化差值植被指数（NDVI）常被用作森林植被的健康指标 [59]、[60]、[61]、[62]、[63]，也能有效区分死亡和健康的云杉 [60]、[61]。Sentinel-2 影像的 10 m 分辨率不足以分析单株树木，但树冠变色和针叶脱落会改变像元的 NDVI。以往研究给出的针阔混交林落叶判定阈值在 0.481 至 0.584 之间 [59]。Goldbergs 和 Upenieks [60] 较近的研究评估了用 0.46 作为 NDVI 阈值来区分云杉纯林中的存活和死亡树木。我们通过目视分析影像，发现 0.53 是合适的 NDVI 阈值。

$$
\mathrm{NDVI}=\frac{B8-B4}{B8+B4}.\tag{16}
$$

我们还选了缨帽变换湿度指数（TCW）。该指数适合用于 Sentinel 时间序列扰动检测，在冬季尤其准确 [11]。

$$
\begin{aligned}\mathrm{TCW}={}&0.1509\cdot B2+0.1973\cdot B3+0.3279\cdot B4\\&+0.3406\cdot B8-0.7112\cdot B11-0.4572\cdot B12.\end{aligned}\tag{17}
$$

我们发现 −0.03 是较合适的阈值。在测试数据中，查找连续三周低于阈值的像元，将第一次低于阈值的时点判定为落叶时间。其中部分日期通过目视查看 Sentinel-2 影像进行了核实。

**b) 异常窗口。** 预期异常检测算法会在明显落叶之前发现异常，因此，我们设置缓冲区间，以判断针叶脱落或树冠变色（即落叶）前的像元是否已经受侵染。我们分析了模型判定异常与实际落叶之间的时间差，在落叶前设置缓冲期，使该时期检出的异常能够被正确归类，避免误判为误报。我们选择 52 周的异常窗口，以捕捉云杉林分健康衰退并最终导致落叶的早期迹象。小蠹侵染之后，树木的 NDVI 在长达 75 天内可能仍无明显差异 [24]、[64]。云杉树冠的活力响应迟缓且不规则，加上频繁的云覆盖，都会妨碍及时检测 [9]。我们的时间序列中也观察到了这些情况。小蠹主要侵袭已因胁迫而衰弱的树木，例如因水分平衡紊乱导致树脂或树液流量降低的树木 [5]。该方法也能发现小蠹侵染以外的健康异常。完整的季节周期有助于捕捉反映树木衰弱的物候变化，更有效地检出真正的异常并预测落叶事件。

在落叶前后的缓冲区间内发现异常，记为真阳性（TP）。在缓冲区间之外标记异常，记为假阳性（FP）。缓冲区间内未标记异常，记为假阴性（FN）。若像元时间序列无落叶且未标记异常，记为真阴性（TN）。据此计算总体准确率、平衡准确率、F1 分数、错分误差和漏分误差，以评价模型性能。

$$
\text{总体准确率}=\frac{\mathrm{TP+TN}}{\mathrm{TP+TN+FP+FN}}\tag{18}
$$

$$
\text{平衡准确率}=\frac12\left(\frac{\mathrm{TP}}{\mathrm{TP+FN}}+\frac{\mathrm{TN}}{\mathrm{TN+FP}}\right)\tag{19}
$$

$$
\text{F1 分数}=\frac{2\cdot\mathrm{TP}}{2\cdot\mathrm{TP}+\mathrm{FP}+\mathrm{FN}}\tag{20}
$$

$$
\text{错分误差}=\frac{\mathrm{FP}}{\mathrm{TP+FP}}\tag{21}
$$

$$
\text{漏分误差}=\frac{\mathrm{FN}}{\mathrm{TP+FN}}.\tag{22}
$$

这一系统化做法使模型评估稳健且透明，为确定表现最佳的模型提供依据 [65]。

**c) 落叶前评分。** 上述指标常用于异常检测，但没有对提前检出给予额外奖励，而提前发现异常对减轻生态损害十分重要。Kautz 等 [9] 指出，小蠹早期检测研究中仅有 23% 使用准确的地面实测数据，可见高质量标注数据十分稀缺。为此，我们提出落叶前评分，在缺少带标注的异常日期时，用于评估和比较森林扰动异常检测模型。该指标奖励早期检出并惩罚误报及晚检，使模型性能评估更可靠（见图 11）。

设置落叶前评分时，我们在落叶时点前后定义异常窗口。落叶时点指能够确定植被已经损失的时刻。窗口内越早发现异常，得分越高，落叶后检出的异常则获得越来越低的负分。异常窗口外或健康时间序列中的误检得最低分 −1。落叶前窗口最早三分之一内检出的异常记 1 分，因为我们观察到，在这段时间内发现异常具有同样的预警价值。此后得分线性下降，在落叶两周后降至零。这一设计考虑到云层可能妨碍用更早的卫星影像发现异常。再晚检出异常时，分数继续下降。预设异常窗口外或健康森林时间序列中预测的异常均记 −1 分。如果某条时间序列既未发生落叶（即森林健康），也未检出异常，则真阴性得分为 0.5。落叶前评分的公式如下。

$$
\mathrm{pd\_score}=\frac{-3}{2\cdot k+s}\cdot(\mathrm{lag}-s)\tag{23}
$$

其中，异常检出与落叶的时间差 $t_{\mathrm{anomaly}}-t_{\mathrm{defoliation}}$ 记为 $\mathrm{lag}$，$k$ 表示异常窗口（52）。加入偏移量 $s$，使在明显落叶时检测到的异常仍能获得正分。

$$
\mathrm{pd\_score}=\begin{cases}-1,&|\mathrm{lag}-s|>\frac23 k,\\1,&(\mathrm{lag}-s)<-\frac23 k\ \land\ \mathrm{lag}\ge -k,\\\mathrm{pd\_score},&\text{其余情况。}\end{cases}\tag{24}
$$

若异常窗口内检出多次异常，仅计入第一次，后续检出均记为 0 分，避免同一落叶事件为模型重复加分。

落叶前评分可用于稳健地评估森林扰动的早期检测。它奖励及时发现异常并惩罚误报和晚检，即便缺少完善的地面标注，也有助于比较模型。后续研究可用该方法改进基于遥感的森林健康监测。

### D. 模型评分

为分析时间信息的重要性，我们测试了输入序列长度为 4、12、24 和 52 周的 LSTM-AE，并比较四个模型经调整的重构误差。

为检验模型相对于现有方法的优势，我们将 LSTM-AE 与突变检测算法 BFAST 和常用异常检测算法 IF 进行比较。BFAST 检测时间序列趋势中的结构性突变，适合分析植被指数。我们选用小蠹检测中常用的 NDVI、DWSI、EVI 和 DRS 来测试 BFAST [15]、[16]、[19]、[66]、[67]。BFAST 需要每个观测像元的历史参考期。我们将训练期设为 2018 年 1 月至 2020 年 1 月，确保有充分的观测。IF 是一种无需标注训练数据、基于树的无监督异常检测算法，适合作为基于重构方法的对照。IF 使用与 LSTM-AE 相同的数据集训练，采用 26 和 52 个时间步的滚动窗口，因为更短的窗口（4 和 12 个时间步）所得结果不稳定。我们还通过测试 100、300 和 500 棵树来优化模型表现。

两种算法都输出各序列的异常检出时间，据此计算落叶前评分、总体准确率、平衡准确率、F1 分数、错分误差及漏分误差。最后与 LSTM-AE 的结果比较，评估它们在异常早期检测中的相对表现。

## VI. 结果

为评估模型表现，我们使用输入序列为 4、12、26 和 52 周的四种 LSTM-AE，分别与两种成熟的异常检测方法 BFAST 和 IF 进行比较。以下用落叶前评分和标准分类指标呈现结果。

### A. 序列长度与调整后的重构误差

图 12 的结果表明，基于近红外（NIR）、红光（RED）、SWIR16 和 SWIR22 波段的调整后重构误差 rec_err_adj4，在 LSTM-AE 各种窗口大小下始终取得最高的落叶前评分（pd_score）。

pd_score 衡量异常检出时间相对于已知落叶事件提前了多久。0 分表示在落叶时点检出（含两周缓冲），分数越高表示检出越早。大于 0.17 分相当于提前至少一个月检出。除大小为 12 的窗口外，这组波段的平均和中位 pd_score 都最高，LSTM-AE52 的两项数值分别为 0.222 和 0.216。因此后续分析采用这一组合。为了避免得分集中在 0.5，所有箱线图都排除了真阴性。

窗口大小也显著影响模型的表现。我们在“LSTM-AE”后附上窗口大小来指代各次实验，例如 LSTM-AE26。输入较长的模型（LSTM-AE26 和 LSTM-AE52）的平均和中位 pd_score 更高。例如，LSTM-AE26 的平均分为 0.194，LSTM-AE4 为 0.135。虽然 LSTM-AE4 的误报和晚检较少，得分方差也较小，但早期异常检测的表现较弱。

图 13(a) 的箱线图显示，pd_score 随序列长度增加而提高，LSTM-AE52 的总体得分最高。图 13(b) 的累积概率曲线显示，LSTM-AE26 和 LSTM-AE52 检出的异常中，得分高于 0.17 的比例更高，即更多异常是在落叶前较早检出的。

### B. 与基线模型的性能比较

为比较 LSTM-AE、BFAST 和 IF，我们计算平均落叶前评分（PDSμ）及落叶四周前即已被标记为异常的像元比例（PDS%）。我们还计算了总体准确率、平衡准确率、F1 分数、错分误差和漏分误差，以全面评价模型。选用这些指标是为了便于与 Schiller 等 [29] 使用类似分类指标评估扰动检测的研究进行比较。由于 BFAST 需要两年的参考期，我们从评估中排除了所有在 2020 年之前发生落叶的像元时间序列。结果见表 III。

表 III 汇总了基于 Sentinel-2 的 NIR、RED、SWIR16 和 SWIR22 波段计算 rec_err_adj4 时的模型表现。表中给出了采用 4、12、26 和 52 周窗口的 LSTM-AE、使用多种植被指数（DRS、DWSI、NDVI、EVI2）的 BFAST，以及采用 26 和 52 周窗口的 IF 的结果。比较指标包括 PDSμ、PDS%、平衡准确率（BA）、F1 分数、错分误差（CE）和漏分误差（OE）。在 LSTM-AE 模型中，LSTM-AE4 的错分误差最低（0.041），LSTM-AE26 的平衡准确率（0.873）和 F1 分数（0.899）最高，LSTM-AE52 的 PDSμ（0.274）和 PDS%（64.84%）最高。基线方法 BFAST 和 IF 在各项指标上的表现较弱。三类模型的落叶前评分分布见图 14。

图 14 展示了所有模型的落叶前评分分布。LSTM-AE 的评分通常随窗口增大而提高。BFAST 各模型的评分波动较大，其中 DRS 版本的中位数为正。IF 的中位数较低，四分位间距也较窄。

### C. 评估地图

落叶前评分可用于绘制地图，展示指定区域内的模型表现。图 15 显示了某片大型云杉种植区各像元从 2020 年至 2024 年底的落叶前评分。

两种 LSTM-AE 模型的异常检测都更稳健，误报明显少于 BFAST。图 15 所示测试区约有 44,500 个像元（445 公顷）。LSTM-AE26 约有 6,500 个误报，LSTM-AE52 约有 8,000 个，BFAST 则约有 10,500 个。LSTM-AE26 的晚检（红色像元）也比 LSTM-AE52 少约 300 个。不过，LSTM-AE52 的早期检出数最多。这里将落叶四周前检出的异常（pd_score > 0.17）定义为早期检出。

## VII. 讨论

本研究证明了无监督深度学习模型 LSTM-AE 可以利用多光谱时间序列对欧洲云杉林分进行早期扰动检测。聚焦与植被生理相关的波段（NIR、RED、SWIR16 和 SWIR22），并优化序列长度后，LSTM-AE 尤其是 26 周版本，在提早检出异常、降低错分误差和减少输入数据需求之间取得了较好的平衡。与 BFAST、IF 等传统方法相比，我们的模型在多项评价指标上持续表现更优。结果表明，该模型有潜力用于实际森林健康监测中的早期异常检测和主动森林管理，尤其适用于标注数据有限的情境。

### A. 光谱敏感性与时间分辨率

如图 12 所示，在异常评分中最有效的波段组合是 rec_err_adj4，由 NIR、RED、SWIR16 和 SWIR22 组成。这些波段对植被变化十分敏感，因为短波红外与含水量相关，近红外反映叶肉结构，红光对植被叶绿素含量敏感 [68]。我们还注意到，受到扰动时，这些波段往往更早或更明显地偏离正常的时间变化模式。模型仍使用全部输入波段进行重构，但仅用上述波段计算重构误差，可以提高对植被变化的敏感性，并提前发现扰动。使用其他波段组合或全部波段，可能削弱或延迟异常信号。

但遥感可检测的树冠活力变化通常晚于实际侵染。例如，夏末发生的小蠹侵染可能因冬季休眠，到次年春季才产生可见的光谱变化 [9]。为此，我们用 52 周窗口给异常评分，避免将延迟出现的死亡信号误判为假阳性。

模型使用的序列长度决定如何捕捉特征间的时间关系。短窗口（如 4 个时间步）更关注短期依赖和特征间关系。长窗口能捕捉更广泛的时间变化模式，得到更抽象的时间序列表征。但这也可能拉大原始信号和重构信号的差异，当短期物候波动被误认为异常时，增加误报风险。LSTM-AE52 在早期检出上表现出色，而 LSTM-AE26 的综合表现最好，兼顾了提前检出与较少误报。这说明窗口大小应根据实际业务需求和误报容忍度进行调整。

类似地，异常分数的解释以及一个时间步是否判为异常，很大程度上取决于阈值。本研究采用严格阈值，对应健康测试区异常分数分布的 0.998 分位数。这样有助于识别偏离正常行为的细微变化，实现早期扰动检测，但也增加误报风险。阈值可按实际应用调整。

LSTM-AE 在各项评价指标上均优于基线模型。基线中表现最好的是使用 DRS 指数的 BFAST，但仍落后于这两种 LSTM-AE。这些结果显示了深度学习模型利用时间上下文的优势，尤其是在早期检测落叶方面。如图 14 所示，LSTM-AE 持续取得较高的落叶前评分，表明其早期检测能力较强。IF 和多数 BFAST 版本得分较低或波动更大，说明它们往往在扰动发展后才检出。

评估地图（图 15）也印证了这一趋势，BFAST 的误报明显更多，早期检出更少。LSTM-AE 的许多假阳性与林间道路重合（图 16）。这些误报对应非森林地物，说明掩膜仍需改进。

### B. 对森林监测的意义

Transformer 等较复杂的架构可能需要数百万个带标注的样本 [29]，而我们的方法仅使用 2,885 条像元时间序列，就取得了较好的表现。由于所需输入序列较短，该模型适合在联邦州到全国尺度对云杉林开展全覆盖监测。图 17 展示了模型如何分析各变量间的时间关系，用短时间序列在落叶前检出异常。

LSTM-AE 还可以生成异常检测地图，展示某个区域内检出异常的位置和时间，直观反映云杉健康扰动何时、何地发生。对过去受扰动的森林区域回溯应用该方法，可以深入了解扰动的发展过程。图 18 展示了一个测试区内的扰动变化，异常最初出现在中心热点，随后向外扩展。虽然测试区域较小，该方法有望用于研究更大尺度的扰动动态。暴发模式分析已成为研究重点，对森林管理规划具有重要意义 [69]、[70]、[71]。

为评估模型的泛化能力，应在森林结构和树种更多样的研究区测试。迁移学习也有望让模型适应新的地区和条件，减少大量重新训练的需求。本研究给出了可供后续研究使用的方法，但仍须进一步探索并验证模型在不同生态环境中的适用性。

### C. 局限性

LSTM-AE 虽然表现较好，仍有若干局限。首先，输入序列很长（例如六年）时，推理速度比基线方法慢，在计算资源有限的环境下，这可能限制长期、大范围的重构。没有 GPU 加速是部分原因，使用合适的硬件可缓解这一问题。其次，作为无监督方法，LSTM-AE 缺乏直接可解释性，无法指出哪些光谱波段或时间特征对已检出的异常贡献最大。本研究未涉及特征重要性评估与可解释性改进，后续可考虑积分梯度等方法 [72]。第三，本研究限于地理范围较小且相对均质的欧洲云杉林分，因此结论难以直接推广到其他森林类型或生物群系，但它针对的是小蠹暴发导致云杉衰退这一紧迫问题。本研究为扰动早期检测建立了方法基础。未来将采用迁移学习等方法，在更多样的森林生态系统中调整和测试模型，拓展适用范围。

## VIII. 结论

我们以小蠹暴发为例，提出了监测云杉优势林分健康动态的异常检测框架。该方法采用无监督深度学习算法，即多层 LSTM 自编码器，在 Sentinel-2 时间序列上训练，识别偏离典型光谱与时间模式的变化。模型没有针对特定扰动类型训练，但应用对象是云杉纯林，其中树冠衰退与 *Ips typographus* 暴发密切相关，因此检出的异常可能反映了小蠹侵染带来的早期胁迫。只要会产生可检测的光谱变化，模型也能对风暴损伤、干旱引起的枯死或皆伐等其他扰动做出响应。

对不同输入窗口进行测试后发现，较长窗口能更早检出扰动，在出现可见损伤之前识别早期胁迫迹象。LSTM-AE52 的准确率为 87%，其中 65% 的检出异常是在像元发生可见落叶四周以前标记的。我们还发现，26 个时间步的窗口已足以实现稳健的早期异常检测。模型的内存效率较高，无需带标注的训练数据或每个像元的大量历史记录，适合开展大范围的近实时监测，较早的观测数据可以忽略。该方法捕捉所用 Sentinel-2 波段间的光谱与时间关系，可检出云杉纯林健康状态的细微变化，识别干旱等非生物因素或虫害等生物因素导致的早期胁迫。这些早期迹象可作为随后落叶事件的预测信号。

我们将所提出的模型与 BFAST、IF 算法进行了比较，结果表明 LSTM 自编码器方法具有优势，在早期异常检测方面尤其明显。此外，我们提出了一种补充传统性能指标的评分方法，对较早检出给予更高得分。提前检出对扰动预测至关重要。

本研究展示了 LSTM 自编码器利用 Sentinel-2 时间序列早期检测森林扰动的潜力，为后续研究奠定了基础。所开发的模型和评估框架针对的是图林根州针叶纯林（欧洲云杉）的早期扰动迹象。这一聚焦的做法保证了受控且一致的测试环境，也限制了结果的普适性。今后，我们计划将分析扩展到更大空间范围，纳入落叶林、混交林等不同森林类型，并在中欧更多地区应用该方法，以更全面地评估模型在不同森林结构和景观中的稳健性与普适性。我们也计划更清楚地呈现特征重要性，增强模型的可解释性。该方法可为开发可扩展的森林健康早期预警系统提供基础，也有潜力迁移到其他环境异常检测领域。

## 参考文献

- [1] Thüringer Ministerium für Infrastruktur und Landwirtschaft, “Waldzustandsbericht,” 2023. [Online]. Available: <https://digitales-infrastruktur.thueringen.de/fileadmin/Forst_und_Jagd_Fischerei/Forstwirtschaft/2023_Waldzustandsbericht.pdf>
- [2] T. O. Randhir and A. Erol, “Emerging threats to forests: Resilience and strategies at system scale,” Amer. J. Plant Sci., vol. 4, no. 3, pp. 739–748, 2013.
- [3] Z. Vacek, S. Vacek, and J. Cukor, “European forests under global climate change: Review of tree growth processes, crises and management strategies,” J. Environ. Manage., vol. 332, 2023, Art. no. 117353.
- [4] C. Boisvenue and S. W. Running, “Impacts of climate change on natural forest productivity–evidence since the middle of the 20th century,” Glob. Change Biol., vol. 12, no. 5, pp. 862–882, 2006.
- [5] W. Schwenke, “Beziehungen zwischen tierischen schädlingen und baumerkrankungen,” Forstwissenschaftliches Centralblatt, vol. 104, no. 1, pp. 220–225, 1985.
- [6] B. J. Bentz et al., “Climate change and bark beetles of the western United States and Canada: Direct and indirect effects,” BioScience, vol. 60, no. 8, pp. 602–613, 2010.
- [7] F. Sergio, J. Blas, and F. Hiraldo, “Animal responses to natural disturbance and climate extremes: A review,” Glob. Planet. Change, vol. 161, pp. 28–40, 2018.
- [8] T. Hlásny et al., “Bark beetle outbreaks in Europe: State of knowledge and ways forward for management,” Curr. Forestry Rep., vol. 7, no. 3, pp. 138–165, 2021.
- [9] M. Kautz, J. Feurer, and P. Adler, “Early detection of bark beetle (Ips typographus) infestations by remote sensing–A critical review of recent research,” Forest Ecol. Manage., vol. 556, Mar. 2024, Art. no. 121595.
- [10] H. Abdullah, A. K. Skidmore, R. Darvishzadeh, and M. Heurich, “Sentinel2 accurately maps green-attack stage of European spruce bark beetle (ips typographus, l.) compared with landsat-8,” Remote Sens. Ecol. Conservation, vol. 5, no. 1, pp. 87–106, 2019.
- [11] V. Bárta, P. Lukeš, and L. Homolová, “Early detection of bark beetle infestation in Norway spruce forests of central Europe using sentinel-2,” Int. J. Appl. Earth Observ. Geoinformation, vol. 100, 2021, Art. no. 102335.
- [12] V. Bárta, J. Hanuš, L. Dobrovolný, and L. Homolová, “Comparison of field survey and remote sensing techniques for detection of bark beetle-infested trees,” Forest Ecol. Manage., vol. 506, 2022, Art. no. 119984.
- [13] A. Lausch, M. Heurich, D. Gordalla, H.-J. Dobner, S. Gwillym-Margianto, and C. Salbach, “Forecasting potential bark beetle outbreaks based on spruce forest vitality using hyperspectral remote-sensing techniques at different scales,” Forest Ecol. Manage., vol. 308, pp. 76–89, 2013.
- [14] M. A. Wulder, J. C. White, A. L. Carroll, and N. C. Coops, “Challenges for the operational detection of mountain pine beetle green attack with remote sensing,” Forestry Chronicle, vol. 85, no. 1, pp. 32–38, 2009.
- [15] J. Verbesselt, R. Hyndman, G. Newnham, and D. Culvenor, “Detecting trend and seasonal changes in satellite image time series,” Remote Sens. Environ., vol. 114, no. 1, pp. 106–115, 2010.
- [16] L. M. Watts and S. W. Laffan, “Effectiveness of the BFAST algorithm for detecting vegetation response patterns in a semi-arid region,” Remote Sens. Environ., vol. 154, pp. 234–245, 2014.
- [17] J. Verbesselt, D. Masiliunas, A. Zeileis, and M. Appel, “Bfast: Breaks for additive season and trend,” R package version 1.6.1, 2009. [Online]. Available: <https://CRAN.R-project.org/package=bfast>
- [18] Y.-L. Kong, Q. Huang, C. Wang, J. Chen, J. Chen, and D. He, “Long short-term memory neural networks for online disturbance detection in satellite image time series,” Remote Sens., vol. 10, no. 3, 2018, Art. no. 452.
- [19] L. Huo, H. J. Persson, and E. Lindberg, “Early detection of forest stress from European spruce bark beetle attack, and a new vegetation index: Normalized distance red & SWIR (NDRS),” Remote Sens. Environ., vol. 255, 2021, Art. no. 112240.
- [20] H. Abdullah, A. K. Skidmore, R. Darvishzadeh, and M. Heurich, “Timing of red-edge and shortwave infrared reflectance critical for early stress detection induced by bark beetle (ips typographus, l.) attack,” Int. J. Appl. Earth Observ. Geoinformation, vol. 82, 2019, Art. no. 101900.
- [21] M. Löw and T. Koukal, “Phenology modelling and forest disturbance mapping with sentinel-2 time series in Austria,” Remote Sens., vol. 12, no. 24, 2020, Art. no. 4191.
- [22] R. Dutrieux, J.-B. Feret, and K. Ose, “Mise au point d’une méthode reproductible pour le suivi généralisé des dégâts de scolytes par télédétection satellitaire,” Revue ONF Rendez-Vous Techniques, Spécial Gestion de crise: l’exemple de la Crise Scolytes, vol. 69, no. 70, pp. 37–44, 2021.
- [23] L. Xu et al., “Time series analysis for global land cover change monitoring: A comparison across sensors,” Remote Sens. Environ., vol. 271, 2022, Art. no. 112905.
- [24] S. Jamali, P.-O. Olsson, A. Ghorbanian, and M. Müller, “Examining the potential for early detection of spruce bark beetle attacks using multi-temporal sentinel-2 and harvester data,” ISPRS J. Photogrammetry Remote Sens., vol. 205, pp. 352–366, 2023.
- [25] V. L. S. Gino et al., “Integrating unsupervised machine intelligence and anomaly detection for spatio-temporal dynamic mapping using remote sensing image series,” Sustainability, vol. 15, no. 6, 2023, Art. no. 4725. [Online]. Available: <https://www.mdpi.com/2071-1050/15/6/4725>
- [26] Y. Qin and Y. Lou, “Hydrological time series anomaly pattern detection based on isolation forest,” in Proc. IEEE 3rd Inf. Technol., Netw., Electron. Autom. Control Conf., 2019, pp. 1706–1710. [Online]. Available: <https://ieeexplore.ieee.org/document/8729405/>
- [27] Y. Yuan et al., “Using an attention-based LSTM encoder–decoder network for near real-time disturbance detection,” IEEE J. Sel. Topics Appl. Earth Observ. Remote Sens., vol. 13, pp. 1819–1832, 2020.
- [28] G. Zhou, M. Liu, and X. Liu, “An autoencoder-based model for forest disturbance detection using Landsat time series data,” Int. J. Digit. Earth, vol. 14, no. 9, pp. 1087–1102, Sep. 2021.
- [29] C. Schiller, J. Költzow, S. Schwarz, F. Schiefer, and F. E. Fassnacht, “Forest disturbance detection in central Europe using transformers and sentinel-2 time series,” Remote Sens. Environ., vol. 315, 2024, Art. no. 114475. [Online]. Available: <https://linkinghub.elsevier.com/retrieve/pii/S0034425724005017>
- [30] M. Rußwurm and M. Körner, “Multi-temporal land cover classification with long short-term memory neural networks,” Int. Arch. Photogrammetry, Remote Sens. Spatial Inf. Sci., vol. XLII-1/W1, pp. 551–558, May 2017.
- [31] M. Rußwurm and M. Körner, “Self-attention for raw optical satellite time series classification,” ISPRS J. Photogrammetry Remote Sens., vol. 169, pp. 421–435, Nov. 2020, arXiv:1910.10536[cs].
- [32] S. Saha, F. Bovolo, and L. Bruzzone, “Change detection in image time-series using unsupervised LSTM,” IEEE Geosci. Remote Sens. Lett., vol. 19, 2022, Art. no. 8005205.
- [33] Y. Lee, C. Park, N. Kim, J. Ahn, and J. Jeong, “LSTM-autoencoder based anomaly detection using vibration data of wind turbines,” Sensors, vol. 24, no. 9, 2024, Art. no. 2833. [Online]. Available: <https://www.mdpi.com/1424-8220/24/9/2833>
- [34] P. Liu, X. Sun, Y. Han, Z. He, W. Zhang, and C. Wu, “Arrhythmia classification of LSTM autoencoder based on time series anomaly detection,” Biomed. Signal Process. Control, vol. 71, 2022, Art. no. 103228. [Online]. Available: <https://linkinghub.elsevier.com/retrieve/pii/S1746809421008259>
- [35] Y. Wei, J. Jang-Jaccard, F. Sabrina, W. Xu, S. Camtepe, and A. Dunmore, “Reconstruction-based LSTM-autoencoder for anomaly-based DDoS attack detection over multivariate time-series data,” 2023. [Online]. Available: <https://arxiv.org/abs/2305.09475>
- [36] M. Li, Y. Li, K. Cao, and B. Han, “Anomaly detection of ecological monitoring data based on long and short-term memory network-autoencoder,” in Proc. 5th Int. Seminar Artif. Intell., Netw. Inf. Technol., Nanjing, China: Mar. 2024, pp. 962–965.
- [37] D. Nakar, “Sentinel-2: Multispectral instrument (MSI) design and system performance,” 2019, doi: 10.13140/RG.2.2.27242.67529.
- [38] J. Louis and L. Team, “Level-2a algorithm theoretical basis document,” 2021.
- [39] M. Campos-Taberner et al., “Understanding deep learning in land use classification based on sentinel-2 time series,” Sci. Rep., vol. 10, no. 1, 2020, Art. no. 17188.
- [40] P. Li, Y. Pei, and J. Li, “A comprehensive survey on design and application of autoencoder in deep learning,” Appl. Soft Comput., vol. 138, 2023, Art. no. 110176.
- [41] I. Goodfellow, Y. Bengio, and A. Courville, Deep Learning. Cambridge, MA, USA: MIT Press, 2016.
- [42] L. Ma, Y. Liu, X. Zhang, Y. Ye, G. Yin, and B. A. Johnson, “Deep learning in remote sensing applications: A meta-analysis and review,” ISPRS J. Photogrammetry Remote Sens., vol. 152, pp. 166–177, 2019.
- [43] H. D. Trinh, E. Zeydan, L. Giupponi, and P. Dini, “Detecting mobile traffic anomalies through physical control channel fingerprinting: A deep semi-supervised approach,” IEEE Access, vol. 7, pp. 152187–152201, 2019.
- [44] V. Chandola, A. Banerjee, and V. Kumar, “Anomaly detection: A survey,” ACM Comput. Surv., vol. 41, no. 3, pp. 1–58, 2009.
- [45] S. J. Russell and P. Norvig, in Artificial intelligence: A Modern Approach, (Pearson Series in Artificial Intelligence Series), 4th ed. Hoboken, NJ, USA: Pearson, 2020.
- [46] S. Hochreiter and J. Schmidhuber, “Long short-term memory,” Neural Comput., vol. 9, no. 8, pp. 1735–1780, 1997.
- [47] F. A. Gers, J. Schmidhuber, and F. Cummins, “Learning to forget: Continual prediction with LSTM,” Neural Comput., vol. 12, no. 10, pp. 2451–2471, 2000.
- [48] Y. Yu, X. Si, C. Hu, and J. Zhang, “A review of recurrent neural networks: LSTM cells and network architectures,” Neural Comput., vol. 31, no. 7, pp. 1235–1270, 2019.
- [49] S. J. Russell and P. Norvig, Artificial Intelligence: A Modern Approach, (Pearson Series in Artificial Intelligence), 4th ed. Hoboken, NJ, USA: Pearson, 2021.
- [50] J. W. Tukey, Exploratory Data Analysis, Ser. Addison-Wesley Series in Behavioral Science. Reading, MA, USA: Addison-Wesley Publ, 1977.
- [51] R. Cao et al., “A simple method to improve the quality of NDVI time-series data by integrating spatiotemporal information with the Savitzky-Golay filter,” Remote Sens. Environ., vol. 217, pp. 244–257, 2018.
- [52] J. Chen, P. Jönsson, M. Tamura, Z. Gu, B. Matsushita, and L. Eklundh, “A simple method for reconstructing a high-quality NDVI time-series data set based on the Savitzky–Golay filter,” Remote Sens. Environ., vol. 91, no. 3, pp. 332–344, 2004.
- [53] J. Feng and Y. Tao, “Reconstruction of MODIS NDVI time series in cloudy area based on Savitzky-Golay filter with spatial-temporal kriging improvement,” in Proc. Int. Conf. Signal Process., Comput. Netw., Commun., H. Wang, Ed. SPIE, 2023, pp. 382–387.
- [54] H. Kordestani and C. Zhang, “Direct use of the savitzky–golay filter to develop an output-only trend line-based damage detection method,” Sensors, vol. 20, no. 7, 2020, Art. no. 1983.
- [55] S. Moritz and T. Bartz-Beielstein, “imputeTS: Time series missing value imputation in R,” R J., vol. 9, no. 1, 2017, Art. no. 207.
- [56] N. Srivastava, G. Hinton, A. Krizhevsky, I. Sutskever, and R. Salakhutdinov, “Dropout: A simple way to prevent neural networks from overfitting,” J. Mach. Learn. Res., vol. 15, no. 56, pp. 1929–1958, 2014.
- [57] R. Karim, “Counting no. of parameters in deep learning models by hand,” 2019, [Online]. Available: <https://towardsdatascience.com/counting-no-of-parameters-in-deep-learning-models-by-hand-8f1716241889>
- [58] D. P. Kingma and J. Ba, “Adam: A method for stochastic optimization,” version Number: 9, 2014. [Online]. Available: <https://arxiv.org/abs/1412.6980>
- [59] K. Otsu, M. Pla, A. Duane, A. Cardil, and L. Brotons, “Estimating the threshold of detection on tree crown defoliation using vegetation indices from UAS multispectral imagery,” Drones, vol. 3, no. 4, pp. 80–103, 2019.
- [60] G. Goldbergs and E. M. Upenieks, “Hierarchical integration of UAS and sentinel-2 imagery for spruce bark beetle grey-attack detection by vegetation index thresholding approach,” Forests, vol. 15, no. 4, 2024, Art. no. 644.
- [61] O. Brovkina, E. Cienciala, P. Surový, and P. Janata, “Unmanned aerial vehicles (UAV) for assessment of qualitative classification of Norway spruce in temperate forest stands,” Geo-Spatial Inf. Sci., vol. 21, no. 1, pp. 12–20, 2018.
- [62] A. Marx and B. Kleinschmit, “Sensitivity analysis of RapidEye spectral bands and derived vegetation indices for insect defoliation detection in pure scots pine stands,” iForest - Biogeosciences Forestry, vol. 10, no. 4, pp. 659–668, 2017.
- [63] P. Rahimzadeh-Bajgiran, A. Weiskittel, D. Kneeshaw, and D. MacLean, “Detection of annual spruce budworm defoliation and severity classification using landsat imagery,” Forests, vol. 9, no. 6, 2018, Art. no. 357.
- [64] M. Kautz, F. J. Peter, L. Harms, S. Kammen, and H. Delb, “Patterns, drivers and detectability of infestation symptoms following attacks by the European spruce bark beetle,” J. Pest Sci., vol. 96, no. 1, pp. 403–414, 2023.
- [65] D. Powers, “Evaluation: From precision, recall and f-factor to ROC, informedness, markedness & correlation,” Mach. -Learn. Technol., vol. 2, pp. 37–63, 2011.
- [66] S. Jamali, P.-O. Olsson, M. Müller, and A. Ghorbanian, “Kernel-based early detection of forest bark beetle attack using vegetation indices time series of sentinel-2,” IEEE J. Sel. Topics Appl. Earth Observ. Remote Sens., vol. 17, pp. 12868–12877, 2024.
- [67] A. Trubin et al., “Detection of green attack and bark beetle susceptibility in Norway spruce: Utilizing PlanetScope multispectral imagery for tristage spectral separability analysis,” Forest Ecol. Manage., vol. 560, 2024, Art. no. 121838.
- [68] H. W. Gausman, J. J. Burke, and J. E. Quisenberry, Use of Leaf Optical Properties in Plant Stress Research (ACS Symposium Series). Washington, DC, USA: American Chemical Society, 1984, no. 257, pp. 215–233.
- [69] P. Washaya, R. Modlinger, D. Tyšer, and T. Hlásny, “Patterns and impacts of an unprecedented outbreak of bark beetles in central Europe: A glimpse into the future?,” Forest Ecosyst., vol. 11, 2024, Art. no. 100243. [Online]. Available: <https://linkinghub.elsevier.com/retrieve/pii/S2197562024000794>
- [70] J. Gohli, P. Krokene, E. S. Flo Heggem, and B. Økland, “Climatic and management-related drivers of endemic European spruce bark beetle populations in boreal forests,” J. Appl. Ecol., vol. 61, no. 4, pp. 809–820, 2024. [Online]. Available: <https://besjournals.onlinelibrary.wiley.com/doi/10.1111/1365-2664.14606>
- [71] A. Karpov, N. Pirtskhalava-Karpova, A. Trubin, P. Mezei, M. Potterf, and R. Jakuš, “Infestation patterns of two bark beetle species in multi-species coniferous forests on kunashir island in north pacific ocean region,” Forest Ecol. Manage., vol. 558, 2024, Art. no. 121774. [Online]. Available: <https://linkinghub.elsevier.com/retrieve/pii/S0378112724000860>
- [72] M. Sundararajan, A. Taly, and Q. Yan, “Axiomatic attribution for deep networks,” version Number: 2. [Online]. Available: <https://arxiv.org/abs/1703.01365>

## 作者简介

Maximilian Kirsch 于 2022 年在德国布赖斯高地区的弗赖堡大学取得林业与环境研究理学学士学位，于 2024 年在德国卡尔斯鲁厄应用科学大学获得地球信息学理学硕士学位。目前在该校攻读数据科学博士学位，研究方向为森林健康异常检测。他的研究兴趣包括时间序列异常检测、机器学习和遥感。

Jakob Wernicke 于 2017 年在德国埃尔朗根的埃尔朗根-纽伦堡大学获得自然地理学博士学位。他现任 ThüringenForst 林业研究与能力中心数字森林信息系统部门负责人。2018 年，他以全职研究员身份加入 ThüringenForst 气候影响、研究与应用科学部门，2023 年起担任林业遥感顾问。

Pawanjeet Singh Datta 于 2002 年在印度德拉敦的森林研究所取得林业（经济与管理）理学硕士学位，2012 年以德国学术交流中心（DAAD）奖学金获得者身份，在德国弗赖堡大学取得环境科学博士学位。他的博士研究聚焦小喜马拉雅山脉的土壤侵蚀建模，涉及 GIS、遥感、土壤科学和自然地理学。2012 至 2023 年间，他在弗赖堡大学遥感与景观信息系统教席担任高级科学家和助教，从事遥感、GIS 和环境建模的教学、研究及学生指导。目前，他担任德国 ThüringenForst 林业研究与能力中心数字森林信息系统部门的遥感专家，研究基于遥感的森林扰动监测，并参与 ForstEO 项目。

Christine Preisach 曾在德国布赖斯高地区的弗赖堡大学学习计算机科学，2010 年在希尔德斯海姆大学获得机器学习博士学位。此后，她在 SAP SE 担任过多个职务，最后担任物联网数据科学副总裁，领导国际团队，专攻预测性维护。她后来出任 Allianz Lebensversicherungs-AG 的高级分析负责人及首席数据官。自 2021 年起，她在德国卡尔斯鲁厄应用科学大学担任数据科学与计算机科学教授，研究人工智能与可持续发展。她因人工智能在能源转型中的应用研究获该校研究奖。

## 脚注

[^1]: 地图数据 <https://geomis.geoportal-th.de/geonetwork/srv/ger/catalog.search#/metadata/c70f0858-af9b-4395-9a0d-1b577e6d09e6>。原文最后访问日期为 2024 年 8 月 30 日。

[^2]: 正射影像 <https://geoportal.thueringen.de/gdi-th/download-offene-geodaten/download-luftbilder-und-orthophotos>。原文最后访问日期为 2024 年 8 月 30 日。

[^3]: DDoS 指分布式拒绝服务。这种网络攻击通过发送大量数据使服务器过载 [35]。

[^4]: 模型使用开源机器学习平台 TensorFlow 定义。

[^5]: 除标准数据科学库外，用于地理空间数据处理和机器学习的包还有 terra、sf、sp、keras、tensorflow、isotree 和 bfast。
