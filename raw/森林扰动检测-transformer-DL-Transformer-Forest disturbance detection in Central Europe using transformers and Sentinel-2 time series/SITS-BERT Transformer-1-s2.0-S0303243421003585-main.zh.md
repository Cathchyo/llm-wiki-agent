# SITS-Former：用于 Sentinel-2 时间序列分类的预训练空–谱–时表征模型

Yuan Yuan（a、b、1）、Lei Lin（c、1）、Qingshan Liu（b，通讯作者）、Renlong Hang（b）、Zeng-Guang Zhou（d）

- （a）南京邮电大学地理与生物信息学院，中国南京 210023
- （b）南京信息工程大学计算机与软件学院，中国南京 210044
- （c）小米公司人工智能实验室，中国北京 100085
- （d）中国科学院空天信息创新研究院定量遥感信息技术重点实验室，中国北京 100094

（1）Y. Yuan 和 L. Lin 对本研究贡献相同，为共同第一作者。通讯邮箱为 <qsliu@nuist.edu.cn>（Q. Liu）。

*International Journal of Applied Earth Observation and Geoinformation*，第 106 卷（2022），文章编号 102651。DOI <https://doi.org/10.1016/j.jag.2021.102651>。

2021 年 8 月 12 日收稿，2021 年 11 月 23 日收到修订稿，2021 年 12 月 10 日接收，2021 年 12 月 17 日在线发表。

© 2021 作者。由 Elsevier B.V. 出版。本论文以 [CC BY 4.0 许可证](http://creativecommons.org/licenses/by/4.0/)开放获取。

**关键词**　预训练、卫星影像时间序列（SITS）、自监督学习、Sentinel-2、Transformer。

## 摘要

Sentinel-2 影像具有较高的光谱、空间和时间分辨率，为土地覆盖、植被和环境监测等多种应用提供了丰富的信息。近年来，基于深度学习的 Sentinel-2 时间序列分类已成为植被分类和土地覆盖制图的常用方法，但通常需要大量人工标注。在许多实际遥感应用中，如何在标注数据有限的情况下提高分类性能，仍是一项挑战。为缓解标注稀缺的问题，我们提出了 SITS-Former，一种用于 Sentinel-2 时间序列分类的预训练表征模型。SITS 是卫星影像时间序列（Satellite Image Time Series）的缩写，Former 取自 Transformer。SITS-Former 以 Transformer 编码器为骨干，输入影像块时间序列，学习空间、光谱和时间特征。依照自监督学习的原理，我们通过缺失数据填补这一代理任务，在大量无标注的 Sentinel-2 时间序列上对 SITS-Former 进行预训练。给定一条随机掩蔽了部分影像块的不完整时间序列，网络需要根据其余影像块回归被掩蔽影像块的中心像元。这样，网络就能从数据中捕捉高层空间与时间依赖关系，学得有判别力的特征。预训练后，网络可以通过微调将所学特征用于目标分类任务。据我们所知，这是首项将自监督学习用于基于影像块的 SITS 表征学习与分类的研究。我们将所学特征迁移到两项作物分类任务，定量评估其质量。结果表明，SITS-Former 优于当时的先进方法，总体精度比纯监督模型显著提高 2.64–3.30 个百分点。该模型大幅减轻了人工标注的负担，为 SITS 相关应用提供了有效工具。源代码将在论文发表时发布于 <https://github.com/linlei1214/SITS-Former>。

## 1. 引言

随着 Sentinel-2 任务的两颗卫星相继发射，人们可以获得比以往时间分辨率更高、空间分辨率更细的光学对地观测（EO）数据。每颗卫星搭载的多光谱仪（MSI）提供 13 个光谱波段，空间分辨率为 10–60 m。卫星星座的重访周期短至 5 天，增加了在某一地理区域获取无云影像的机会，使得利用单一传感器构建密集卫星影像时间序列（SITS）成为可能。得益于这些改进，Sentinel-2 时间序列可以更细致地捕捉植物物候的快速变化，为土地覆盖、植被以及环境监测等多种应用提供了条件（Misra et al., 2020; Phiri et al., 2020; Solano-Correa et al., 2020）。

近年来，Sentinel-2 时间序列在植被及土地覆盖制图中受到越来越多的关注。一些早期研究扩展了单时相分类方法，先从每幅影像提取特征，再将支持向量机（SVM）、随机森林（RF）等传统机器学习分类器应用于多时相特征（Eudes Gbodjo et al., 2020; Feng et al., 2019; Sheeren et al., 2016）。但这类方法有两个缺点。第一，它们将 SITS 视为一组彼此独立的影像，忽略了影像之间的时间相关性（Interdonato et al., 2019）。第二，拼接多时相特征通常会产生高维输入，引发“维数灾难”（Pelletier et al., 2017）。还有一些早期研究使用从每个像元的光谱轨迹中提取的物候信息，包括光谱统计量（Lebourgeois et al., 2017）、物候参数（do Nascimento Bendini et al., 2019; Shahrabi et al., 2020）和曲线拟合系数（Zhu and Woodcock, 2014）等。但这类手工特征能提供的额外判别信息有限，稳健性又很大程度上取决于所用的曲线拟合函数和时间序列平滑方法。

近年来，深度学习在 SITS 分类中取得了较好的效果。与传统方法相比，深度学习能够自动学习有判别力的特征，无需人工选择。循环神经网络（RNN，如长短期记忆网络 LSTM 和门控循环单元 GRU）（Ienco et al., 2017; Sun et al., 2019; Yuan et al., 2020）、卷积神经网络（Pelletier et al., 2019; Zhong et al., 2019）以及 Transformer（也称自注意力网络）（Rußwurm and Körner, 2020; Yuan and Lin, 2021）都已用于像元级 SITS 分类。由于空间信息对识别某些土地覆盖或植物类型十分重要，近期也有多项研究提出对 Sentinel-2 时间序列进行基于影像块的分类（Benedetti et al., 2018; Garnot et al., 2019; Li et al., 2020b; Rußwurm and Körner, 2018）。例如果树通常按固定间距种植，因此影像纹理有助于区分果园和天然林。尽管已有这些研究，充分利用 Sentinel-2 时间序列所提供的丰富信息，仍是遥感中的一项挑战。

近来深度学习在 SITS 分类中取得的成功，以网络结构日趋复杂为代价。先进模型的网络层数和每层神经元数都在增加。训练这类模型通常依赖数百万个带标注的样本，实际遥感应用很少能获得如此多的标注。标注稀缺时，深度神经网络很容易过拟合。它们往往会记住数据及训练集中不可避免的偏差与噪声，难以学到可泛化的规律。因此，一个过拟合的网络即使在训练集上表现完美，在未见数据上也可能表现很差。Dropout（Srivastava et al., 2014）、数据增强（Perez and Wang, 2017）和归一化（Ioffe and Szegedy, 2015; Lei Ba et al., 2016）等正则化策略能减轻深度学习模型的过拟合，但仍无法从根源上解决这个问题。

自监督学习能在标注较少时学到有效的表征，因而近几年受到广泛关注（Liu et al., 2021）。其基本思想是设计代理任务，让神经网络通过完成任务从无标注数据中提取通用特征。代理任务利用数据本身的结构作为监督信号（Jing and Tian, 2020; Kolesnikov et al., 2019）。过去几年，自监督学习在自然语言处理（NLP）（Qiu et al., 2020）和计算机视觉（CV）（Jing and Tian, 2020）领域取得了显著进展，但将其用于 SITS 分析的研究仍然很少。我们在此前的研究中提出了首个针对 Sentinel-2 时间序列分类的预训练表征模型 SITS-BERT，其中 BERT 指基于 Transformer 的双向编码器表征（Yuan and Lin, 2021）。该模型取得了较好的效果，但仍以像元为输入，未能利用空间信息。

为解决这些问题，我们提出了 SITS-Former，其中 Former 取自 Transformer。该模型是在 SITS-BERT 的基础上改进的，用于基于影像块的 Sentinel-2 时间序列分类。SITS-Former 采用结构简单、能力较强的 Transformer 编码器作为骨干，输入影像块时间序列以学习空间、光谱和时间特征。依据自监督学习原理，我们设计了一项新的代理任务，使 SITS-Former 无需人工标注即可进行预训练。给定一条以待分析像元为中心的影像块时间序列，其中部分影像块被掩蔽，网络需要根据其余影像块回归被掩蔽块的中心像元。我们假设，用这种方式学得的特征能够捕捉不同植物物种之间的细微差异。预训练后，网络可通过微调将所学特征用于目标分类任务。据我们所知，这是首次尝试将自监督学习用于 SITS 的影像块表征学习。

本文的主要贡献如下。

1. 提出一种混合深度学习架构，从 Sentinel-2 时间序列中学习空间、光谱和时间特征。

2. 首次将自监督学习引入基于影像块的 SITS 分类，以缓解标注稀缺问题。
3. 在两个大规模数据集上开展了广泛实验，验证了方法的有效性。

## 2. 相关工作

### 2.1. 自监督学习

自监督学习一般先用大量无标注数据预训练网络，再用少量与目标任务相关的带标注数据进行微调。预训练通过预先设计的代理任务来学习特征，微调则更新模型参数，使其适应给定任务。无监督预训练加监督微调的流程已在自然语言处理中占主导地位，并展现出很强的能力（Devlin et al., 2019）。近年来，自监督方法也在计算机视觉领域快速发展，在标准基准上的表现出色，甚至能达到纯监督方法的水平（Chen et al., 2020）。

代理任务是有效自监督方法的关键，应当使网络能够学习高层抽象表征（Kolesnikov et al., 2019）。一般来说，代理任务会以某种方式要求模型根据输入的一部分来预测另一部分（Qiu et al., 2020）。自然语言处理中有效的代理任务包括语言建模、掩蔽语言建模、下一句预测和句序预测等。计算机视觉中的代理任务更为多样，且仍在不断增多（Jing and Tian, 2020）。用于构建自监督信号的视觉信息包括空间上下文结构、颜色、不同模态之间的对应关系以及视频帧之间的时间连续性等。

尽管已取得上述进展，自监督学习在遥感中的研究和应用才刚刚起步。近期研究探索了其在影像配准（Wang et al., 2018）、变化检测（Dong et al., 2020; Saha et al., 2020）、场景分类（Tao et al., 2020; Zhao et al., 2020b）和影像分类（Li et al., 2021; Vincenzi et al., 2021; Yue et al., 2021）等任务中的用法。但这些方法只分析单幅或双时相影像，未考虑时间信息。我们关注如何从卫星影像时间序列中学习空间与时间特征，为植被分类、土地覆盖制图等下游任务提供支持。

### 2.2. SITS 分类

下文简要回顾用于 SITS 分类的常用深度学习模型，包括卷积神经网络（CNN）、循环神经网络（RNN）、Transformer 及其组合。

CNN 在多种遥感应用中得到广泛研究，如多光谱和高光谱影像分类（Hang et al., 2020; Hang et al., 2021; Zhang et al., 2018）、场景分类（Anwer et al., 2018; Cheng et al., 2018）、影像分割（Waldner and Diakogiannis, 2020）和目标检测（Cheng et al., 2016）等。Pelletier et al.（2019）将时间卷积神经网络（TempCNN）用于基于 SITS 的作物制图，通过在时间维度执行卷积来捕捉光谱变化曲线的结构。Ji et al.（2018）在多时相影像上应用三维卷积神经网络（3D-CNN），提取结合空间与时间信息的表征。

RNN 是另一类常用于处理序列数据的架构。Ienco et al.（2017）将 LSTM 引入基于 SITS 的土地覆盖分类。Rußwurm and Körner（2017）采用类似网络模拟植被生长过程，但使用展平后的局部影像块作为输入。Wang et al.（2019）用双向 LSTM（Bi-LSTM）聚合来自前后时刻的时间信息。另有多种结合卷积和循环结构的网络被用于 SITS 分析（Garnot et al., 2019; Interdonato et al., 2019; Rußwurm and Körner, 2018）。

Vaswani et al.（2017）提出 Transformer，此后它成为自然语言处理中的先进架构。RNN 逐个递归处理序列元素，Transformer 则并行处理所有元素，并通过分配注意力分数来刻画各个元素之间的影响（Minaee et al., 2021）。Transformer 克服了 RNN 难以记住长期时间依赖的问题，也提高了并行处理程度。Rußwurm and Körner（2020）开展了系统实验，评估多种深度学习模型的 SITS 分类表现。结果显示，在处理带噪声的原始 Sentinel-2 时间序列时，Transformer 和 RNN 优于 TempCNN。Yuan and Lin（2021）发现，当训练样本有限时，Transformer 比 RNN 和 TempCNN 更能抵抗过拟合。Li et al.（2020b）开发了用于作物分类的 CNN-Transformer 混合架构。

总体而言，既有方法在时间域或时空域提取特征。SITS-Former 则旨在同时捕捉数据在光谱、空间和时间维度上的依赖关系。

## 3. 方法

本研究使用 Sentinel-2 影像中空间分辨率为 10–20 m 的所有光谱波段。影像经预处理得到各波段分辨率一致的大气底层（BOA）反射率。图 1 说明如何构建影像块时间序列。只使用无噪声的影像块。如果场景分类图显示某个影像块包含云、雪或阴影等有噪声的像元，就将其从时间序列中剔除。设 $x=\{x_1,\ldots,x_N\}$ 是包含 $N$ 个时间步的年度时间序列，每个元素都是二元组 $x_i=\langle O_i,t_i\rangle$。$O_i$ 表示以待分析像元（即待分类像元）为中心的第 $i$ 个局部影像块。影像块大小为 5 × 5，因此 $O_i$ 是形状为 10 × 5 × 5 的三维张量。$t_i$ 表示 $O_i$ 的采集时间，以儒略日表示，即一年中的第几天（DOY）。由于采样不规则，时间序列的长度可能不同。

### 3.1. SITS-Former 的架构

SITS-Former 由两个模块组成，即影像块嵌入模块和 Transformer 编码器模块（图 2）。影像块嵌入模块分别处理每个影像块，学习块内的空间和光谱特征，将输入时间序列转换为对应的嵌入向量集合 $\{E_1,\ldots,E_N\}$。Transformer 编码器模块让不同影像块相互交互，学习不同时间步之间的关系。它接收这些嵌入向量，并将其转换为融合了时间上下文的表征 $\{T_1,\ldots,T_N\}$。

**影像块嵌入模块。** 该模块旨在将每个输入二元组 $\langle O_i,t_i\rangle$ 转换为一个嵌入向量 $E_i$。该向量由两个等维向量相加得到，一个是可学习的空间–光谱嵌入向量（SSEV），记作 $\operatorname{SSEV}(O_i)$，另一个是预定义的位置编码向量（PEV），记作 $\operatorname{PEV}(t_i)$。

SSEV 由一个轻量网络处理每个输入影像块后得到（图 3）。这个网络由两层三维卷积（Conv3D）、一层展平层和一层含 256 个隐藏节点的全连接层（FC）组成。第一层卷积有 32 个滤波器，卷积核大小为 5 × 3 × 3。第二层有 64 个滤波器，卷积核大小为 3 × 3 × 3。每个 Conv3D 层后接修正线性单元（ReLU）激活函数以引入非线性，以及批归一化层（BN）以加快并稳定训练（Ioffe and Szegedy, 2015）。相较于 CNN-Transformer（Li et al., 2020b），我们使用 3D-CNN 取代传统的 2D-CNN，以同时利用波段间的相关性和局部影像结构。

PEV 对影像采集时间进行编码，使网络能处理不规则采样的时间序列，并对齐不同年份的日期。PEV 可以是固定的，也可以通过学习获得。本研究采用正弦位置编码方法（Vaswani et al., 2017）计算 PEV，为每个 DOY 分配一个预定义向量，无需引入额外参数。

$$
PE(t_i)_p = \begin{cases}\sin\left(\frac{t_i}{10000^{k/D}}\right), & p=2k \\ \cos\left(\frac{t_i}{10000^{k/D}}\right), & p=2k+1 \end{cases}\tag{1}
$$

其中，$PE(t_i)_p$ 表示 PEV 的第 $p$ 个元素，$k$ 是用来表示 $p$ 奇偶性的辅助变量。

**Transformer 编码器模块。** 我们使用多层 Transformer 编码器，将时间上下文信息融入影像块的表征。Transformer 编码器的基本组成单元是多头自注意力层，每层由多个结构相同的子层组成，每个子层称为一个注意力头。在每个头中，计算查询矩阵（$Q$）和键矩阵（$K$）的缩放点积，经 softmax 后再与值矩阵（$V$）相乘。每个头的 $Q$、$K$、$V$ 矩阵由不同的全连接层处理序列元素得到。多头注意力机制的数学表达如下。

$$
\operatorname{Attention}(Q,K,V)=\operatorname{softmax}\left(\frac{QK^\mathsf{T}}{\sqrt D}\right)V\tag{2}
$$

$$
\begin{aligned}\operatorname{MultiHead}(Q,K,V)&=\operatorname{Concat}(\mathrm{head}_1,\ldots,\mathrm{head}_H)\\ \mathrm{head}_i&=\operatorname{Attention}(QW_i^Q,KW_i^K,VW_i^V)\end{aligned}\tag{3}
$$

其中，$H$ 为注意力头的数量，$W_i^Q$、$W_i^K$ 和 $W_i^V$ 是属于第 $i$ 个头的可学习权重矩阵。

### 3.2. SITS-Former 的预训练

本节提出一套将 SITS-Former 用于目标分类任务的框架。它包含自监督预训练和有监督微调（或分类）两个阶段（图 4）。除附加的输出模块外，两个阶段共用 SITS-Former 作为特征提取器，使预训练阶段学得的特征能够迁移到目标任务。

**自监督预训练阶段。** 我们的目标是在不使用任何人工标注的情况下，从无标注数据中学到有判别力的特征。为此，我们设计了一项新的代理任务，让网络补全输入时间序列中缺失的部分，称为“缺失数据填补”。假设有一组无标注的年度影像块时间序列。输入网络前，随机选取各序列中一定比例的影像块，用特殊的填充矩阵 [MASK] 替换。该矩阵的维度与原始影像块相同，所有被掩蔽的时间步共用同一个矩阵。[MASK] 的元素是从正态分布中采样的随机数。训练目标是根据采集日期重建所有被掩蔽时间步的待分析像元（图 4）。为填补缺失内容，网络必须学习影像块之间的时空上下文关系。在我们的实现中，每条时间序列有 15% 的影像块被掩蔽，并在每个训练轮次重新随机选择这些块，以增加任务难度。

形式化地，给定由 $m$ 个样本组成的无标注预训练集 $\{x^{(1)},\ldots,x^{(m)}\}$。设 $v^{(s)}=[v_1^{(s)},\ldots,v_N^{(s)}]$ 为样本 $x^{(s)}$ 的待分析像元的反射率时间序列。我们用单个全连接层将 SITS-Former 的输出 $T^{(s)}=[T_1^{(s)},\ldots,T_N^{(s)}]$ 映射为预测值，并将所有被掩蔽位置上的预测值与目标值之间的 L2 距离用作损失。

$$
\mathcal{L}=\sum_{s=1}^{m}M^{(s)}\odot\left\lVert v^{(s)}-W_pT^{(s)}\right\rVert_2.\tag{4}
$$

其中，$W_p$ 是可学习的权重矩阵，$M^{(s)}$ 是与 $x^{(s)}$ 对应的二值向量。元素为 1 表示该时间步被掩蔽，0 表示未被掩蔽。$\odot$ 表示逐元素乘积，$\lVert\cdot\rVert_2$ 表示 $\ell_2$ 范数。

这项任务的基本思想是让神经网络模仿人类的归纳推理。例如，在作物分类任务中，有经验的分析人员凭借对植物外观和生长规律的已有知识，只需查看生长季拍摄的少量影像就能识别作物类型。类似地，如果网络能从大量无标注数据中发现与植被生长过程和季节变化相关的时空模式，那么即使它还不知道植被的类别，也可以将未见过的时间序列与这些模式匹配。预训练积累的知识也可能帮助模型获取新知识，例如认识预训练集中未出现过的植物。这是因为不同物种可能具有相似的形态特征（如株距和垄距）、物候特征（如播种、出苗、抽雄、成熟和收获）以及光谱特征。这里无需回归整条时间序列，也无需重建完整的被掩蔽影像块。由于大多数序列元素已经已知，回归时间序列比填补缺失数据容易得多。我们也希望网络把重点放在待分析像元上，避免学到无关紧要的纹理统计量。

数据增强有助于网络学习不变特征并避免过拟合。我们通过缩放、翻转和旋转三种方式生成更多训练样本。缩放是指将影像块重采样至 10 m 或 20 m 的分辨率，同时保持像元数不变，因此地表覆盖面积会变化。翻转是指水平或垂直翻转影像。旋转是指将影像顺时针旋转 0°、90°、180° 或 270°。同一条时间序列中的所有影像块使用相同的增强方式。

**有监督微调阶段。** 预训练后，在 SITS-Former 上加一个随机初始化的分类模块。这个简单的分类模块由一层最大池化层和一层全连接层组成。先对 SITS-Former 在各时间步的输出沿时间维度进行池化，再进行线性投影来预测标签。对于具体任务，我们直接加载预训练的 SITS-Former 权重，再用与任务相关的数据，按常规监督学习方式对整个模型进行端到端微调。

## 4. 研究数据

### 4.1. 研究区

自监督学习通常以完成下游任务的效果来验证所学特征的质量。我们在两个研究区开展作物分类，每个研究区为 100 km × 100 km（图 5）。第一个研究区位于加利福尼亚州弗雷斯诺市，对应 Sentinel-2 瓦片 T11SKA，海拔为 40–2,000 m。这里属于地中海气候，冬季温和湿润，夏季炎热干燥。第二个研究区位于密苏里州与阿肯色州交界处，对应 Sentinel-2 瓦片 T15SYA，海拔为 60–270 m。这里属于湿润亚热带气候，冬季从寒冷到温和，夏季炎热湿润。两个研究区的作物种类都十分丰富，气候、地形和植物物种各有差异。因此，这两个区域可以充分检验模型的有效性和泛化能力。

### 4.2. 数据准备

我们下载了云覆盖率低于 10% 的 Sentinel-2A/B 影像，并使用 Sentinel 应用平台（SNAP）和 Sen2Cor 插件，将其预处理为 Level-2A 产品。

为构建预训练集，我们从位于加利福尼亚州中央谷地的三个瓦片 T11SKA、T10SEJ 和 T10SFH 收集了 2018–2019 年间的 216 幅影像（图 6、表 1）。该地区植物物种极为丰富，适合作为自监督学习的训练区域（Yuan and Lin, 2021）。我们按以下步骤生成预训练样本。首先，在同一瓦片的影像上每隔 20 行和 20 列裁取一个小影像块，再将以同一个像元为中心的影像块按时间排列成序列。重采样后，影像块的大小为 5 × 5，分辨率为 10 m 或 20 m。相邻影像块互不重叠，以确保样本之间有足够差异。少于 10 个时间步的序列被剔除。最终，预训练集约有 166 万条无标注样本。

为评估方法，我们从两个研究区分别收集了 2019 年拍摄的 45 幅和 26 幅影像。采样所用的参考数据是 2019 年作物用地数据层（CDL）（Boryan et al., 2011）及其对应的置信度图层（Liu et al., 2004）。CDL 数据质量较高，已被广泛用作作物分类的基准（Li et al., 2020a; Sun et al., 2019; Zhao et al., 2020a）。我们将 Sentinel-2 影像与参考数据都重采样到 10 m，使分辨率一致。随后沿用同样的抽样策略提取影像块时间序列，并用中心像元的作物类型给每条序列标注。为减轻标签噪声的影响，合格样本需满足以下条件。首先，整个影像块内超过 50% 的像元应与中心像元标签相同。其次，这些像元的分类置信度应高于 80%。最后，剔除少于 3 个时间步的序列。表 2 汇总了两个研究区各自选取的样本数。

带标注样本进一步划分为训练集、验证集和测试集。训练集用于训练或微调网络，验证集用于优化超参数。选择在验证集上表现最佳的模型进行精度评估。为模拟实际标注稀缺的情况，我们为训练集和验证集各自随机抽取每类 100 个带标注样本，其余样本全部划入测试集。在第一个研究区（加利福尼亚州），训练集和验证集各有 1,300 个样本，测试集有 323,150 个样本。在第二个研究区（密苏里州），训练集和验证集各有 1,000 个样本，测试集有 390,026 个样本。测试集的类别分布高度不平衡，因此分类较难。

## 5. 结果

### 5.1. 实验设置与评价指标

实验将 SITS-Former 与五种方法进行比较。由于随机森林（RF）擅长处理高维数据（Pelletier et al., 2016），我们将其作为传统机器学习基线。此外，我们选用四种已在 SITS 分类中取得较好效果的深度学习模型，包括 SITS-BERT（Yuan and Lin, 2021）、CNN-Transformer（Li et al., 2020b）、卷积循环神经网络（ConvRNN）（Rußwurm and Körner, 2018），以及面向时间序列分类的双视角深度学习架构 DuPLO（Interdonato et al., 2019）。CNN-Transformer、ConvRNN 和 DuPLO 的输入与输出和我们的模型保持一致。RF 和 SITS-BERT 的输入为待分析像元的反射率时间序列。

对于 RF，我们从 100、200、300、400、500 中选出最佳树木数量。对于 ConvRNN，我们使用双向 GRU（Bi-GRU）网络，每层有 256 个隐藏状态，卷积核为 3 × 3。DuPLO 和 SITS-BERT 采用各自作者建议的配置。CNN-Transformer 的架构与 SITS-Former 类似，但用 2D-CNN 取代 3D-CNN。由表 3 可知，SITS-Former 的模型大小与 SITS-BERT 和 CNN-Transformer 相近，明显小于 ConvRNN 和 DuPLO。采用上述设计后，SITS-Former 的参数量比 DuPLO 少约 82%。

SITS-Former 先预训练 200 轮，再在任务数据上微调 30 轮。预训练和微调都使用 Adam 优化器（Kingma and Ba, 2014），批大小为 128。预训练阶段的初始学习率设为 1e-4，在前 10 轮预热，之后每轮乘以衰减因子 gamma，其值为 0.99。为避免过拟合，在 SITS-Former 各层的输出上都应用 dropout，比率为 0.1。所有对照模型也以 1e-4 的学习率从头训练 200 轮。为客观评价预训练模型，我们还纳入预训练版本的 SITS-BERT（Yuan and Lin, 2021）和 CNN-Transformer，后者采用与 SITS-Former 相同的方式预训练。所有实验均对训练集进行了数据增强。

我们采用三项指标量化不同方法的分类表现，即总体精度（OA）、平均精度（AA）和 Kappa 系数。OA 和 Kappa 系数分别从正确分类比例和一致性的角度反映分类质量，AA 反映所有类别的平均表现。我们还使用 F1 分数衡量每一类的分类精度（Rußwurm and Körner, 2020）。所有结果均为五次随机数据划分的平均值。

### 5.2. 消融实验

为分析 SITS-Former 各组成部分对分类精度的影响，我们先将完整模型与三种变体比较，即去掉批归一化的 $\text{SITS-Former}_{\text{withoutBN}}$、去掉位置编码的 $\text{SITS-Former}_{\text{withoutPE}}$，以及采用 BERT 式可学习位置编码的 $\text{SITS-Former}_{\text{learnablePE}}$（Devlin et al., 2019）。表 4–5 报告了两个数据集的结果。

综合来看，SITS-Former 的 AA 和 Kappa 系数优于去掉 BN 或 PEV 的变体。去掉 BN 后，两个测试集上的 AA 分别下降 0.51 和 1.02 个百分点。去掉 PEV 后，AA 分别下降 1.36 和 0.74 个百分点。这些结果证实，批归一化和位置编码均对模型有正向作用。改用可学习的 PEV，精度并未显著提升。采用可学习位置编码的模型在两个验证集上的所有指标都低于 SITS-Former。这可能是因为年度卫星时间序列较短，可学习的位置编码对结果影响不大，却可能增加过拟合风险。这一发现与 Wang and Chen（2020）的结论一致，他们发现固定正弦位置编码在短序列上的效果很好。

### 5.3. 与先进方法的比较

表 6–7 报告了所有对照方法的分类精度。在没有预训练的模型中，SITS-Former 在多数情况下表现最佳。具体而言，SITS-Former 与 CNN-Transformer 在测试集上表现相当，在两个验证集上则领先于后者。在两个数据集上，采用预训练的 SITS-Former 都在所有对照方法中表现最佳，预训练的 CNN-Transformer 紧随其后。两个模型相较各自未预训练的版本均有明显提升。SITS-Former 预训练后，加利福尼亚测试集的 OA 和 AA 分别提高 3.30 和 3.04 个百分点，密苏里测试集分别提高 2.64 和 3.29 个百分点。CNN-Transformer 预训练后，加利福尼亚测试集的 OA 和 AA 分别提高 3.10 和 2.81 个百分点，密苏里测试集分别提高 3.14 和 3.11 个百分点。

为检验预训练是否显著改善分类性能，我们对表 6–7 中五次随机运行的结果进行单因素方差分析（ANOVA），检验的原假设是预训练不会影响最终的分类精度。检验为每项评价指标给出一个 p 值。p 值小于 0.05 时，视结果为显著，并拒绝原假设。表 8 显示，两个数据集各项评价指标的 p 值都很低。这些结果支持我们的假设，即标注数据不足时，SITS 分类任务可显著受益于自监督预训练，即使预训练数据与目标任务的数据来自不同分布，例如密苏里数据集的情形。

我们进一步考察各方法在每个类别上的表现。表 9 和表 10 报告各方法在测试集上的逐类 F1 分数，图 7 和图 8 展示对应的混淆矩阵。混淆矩阵按行归一化，对角线元素表示生产者精度。与未预训练的版本相比，预训练的 SITS-Former 在几乎所有类别上都获得了更高的 F1 分数。在加利福尼亚数据集的 13 类中，有 8 类的最高 F1 分数由预训练的 SITS-Former 取得。冬小麦、建设用地、核桃和开心果类提升最大，F1 分数提高 4.64–11 个百分点。密苏里数据集的 10 类中，有 7 类的最高 F1 分数由该模型取得。建设用地、草地/牧场和木本湿地类提升最大，F1 分数提高 5.29–9.40 个百分点。

葡萄园和坚果树（如核桃、扁桃和开心果）等多年生作物的生长规律相似，通常在仲春长势旺盛、夏末落叶，因此难以区分。这些作物的光谱轨迹主要取决于物候变化，而物候更多受稳定的当地气候和区域因素影响，并非主要由农业管理措施决定（Zhong et al., 2011）。我们还发现，许多建设用地像元被误分为冬小麦和草地/牧场，导致这些类别的 F1 分数偏低。建设用地是合并开放空间、低强度、中强度和高强度建设用地而形成的混合类别，因此类别内部的异质性和城市绿地的存在都可能造成大量误判。总体来看，预训练后，葡萄、扁桃与开心果，以及建设用地与草地/牧场等难以区分的类别表现提升明显，说明预训练学得的特征具有更强的判别能力。

### 5.4. SITS-Former 预训练特征的评估

这组实验评估 SITS-Former 在不微调的情况下学到的特征质量。我们将预训练 SITS-Former 提取的特征直接输入 RF 分类器，在任务数据上优化分类器，同时冻结 SITS-Former 的预训练参数。这样，特征只从无标注数据中学习，不引入任务特定的先验信息。我们把这一方法称为 $\mathrm{RF}(\text{SITS-Former}_{\text{pretrained}})$。对照实验使用随机初始化的 SITS-Former 作为特征提取器，同样用任务数据训练 RF 分类器，记作 $\mathrm{RF}(\text{SITS-Former}_{\text{random}})$。此外，我们将整条时间序列中各影像块展平后拼接，直接输入 RF 分类器，作为基线（RF-baseline）。表 11 和表 12 报告各数据集的精度，表 13 和表 14 展示测试集中各类别的 F1 分数。对应的混淆矩阵见图 9–10。

在两个数据集上，$\mathrm{RF}(\text{SITS-Former}_{\text{pretrained}})$ 均明显优于另外两种对照方法。与 RF 基线相比，该方法在加利福尼亚数据集上的 OA 和 AA 分别提高 3.53 和 2.79 个百分点，在密苏里数据集上分别提高 0.54 和 1.33 个百分点。密苏里数据集上的提升低于加利福尼亚数据集，原因是预训练数据和任务数据的分布存在差异。使用预训练特征后，几乎所有类别的 F1 分数均有改善，包括大豆和木本湿地等在预训练集中很少出现的类别。这表明，所提出的自监督预训练方法可以提取迁移表现良好的高质量特征。不过，未微调的 $\mathrm{RF}(\text{SITS-Former}_{\text{pretrained}})$ 在 OA 上仍比表 6 和表 7 中完全微调后的 $\text{SITS-Former}_{\text{pretrained}}$ 低 2–4 个百分点。这说明，微调对改善预训练模型在下游任务上的表现至关重要。

### 5.5. 标注数量变化的影响

我们还研究了标注样本增多时预训练的效果。每类使用 100 至 1,000 个带标注样本训练或微调各模型，验证集固定为每类 1,000 个样本，其余所有带标注样本用于测试。结果为五个随机种子下的平均值（图 11）。

在各种标注数量下，预训练的 SITS-Former 都明显优于所有未预训练的模型。在密苏里数据集上，预训练的 SITS-Former 仅使用 100 个标注时的 OA，就与同一模型不做预训练、使用 500 个标注时的 OA 相当。此外，预训练的 SITS-Former 使用 100 个标注时的 AA，甚至超过了所有使用 1,000 个标注的未预训练模型。在各预训练模型中，SITS-Former 一贯优于 SITS-BERT，多数情况下略优于 CNN-Transformer。这表明 SITS-Former 更能利用 Sentinel-2 时间序列中丰富的信息。

随着标注数据增多，预训练带来的精度提升逐步减小。使用 100 个标注训练时，与未预训练的版本相比，预训练的 SITS-Former 的 OA 提高 2.20–2.91 个百分点，AA 提高 2.66–3.53 个百分点。使用 1,000 个标注时，增益降至 OA 提高 0.11–0.60 个百分点、AA 提高 1.01–1.22 个百分点。这个增益仍具有实际意义，但低于标注更少时观察到的差距。这些结果表明，即使有大量标注数据，分类任务仍能从预训练中受益，只是收益会随着标注数据增多而下降。

### 5.6. 处理速度

我们在相同的实验配置下比较 SITS-Former 和其他方法的处理速度（表 15）。为保证公平，只比较基于影像块的方法。

与基于 RNN 的 ConvRNN 和 DuPLO 相比，基于 Transformer 的 SITS-Former 和 CNN-Transformer 计算效率更高。SITS-Former 的处理速度与 CNN-Transformer 基本相同，说明采用三维卷积不会明显降低效率。另一个发现是，预训练模型比未预训练模型更快收敛到最优解（图 12）。SITS-Former 微调达到最佳结果平均需要 17 轮，从头训练同一模型则至少需要两倍的轮次。这些结果表明，预训练的 SITS-Former 更适合处理大规模数据集。

## 6. 讨论

本文提出了 SITS-Former，一种用于 Sentinel-2 时间序列分类的预训练深度学习模型，在两个实验区的作物分类中均取得了较好的结果。

SITS-Former 有以下优点。首先，它能整合 Sentinel-2 时间序列的空间、光谱和时间信息，计算效率也高于基于 RNN 的模型。其次，预训练有效降低了对大量标注数据的需求，并显著改善了标注稀缺时的 SITS 分类表现。其他缓解标注不足的方法还包括弱监督学习（Ienco et al., 2020; Wang et al., 2020）、半监督学习（Solano-Correa et al., 2019）和知识蒸馏（Bazzi et al., 2020）等。本研究提出的自监督预训练方法可以作为这些做法的补充，减轻数据标注的负担。

作为基于影像块的模型，SITS-Former 在推理时需要逐像元处理，大范围制图非常耗时。因此，有必要开发用于 SITS 语义分割的端到端模型，例如 Garnot and Landrieu（2021）的方法，可以一次为所有像元生成标签。不过，语义分割模型也依赖充足的标注数据来学习像元分类和类别间的空间分布关系（Interdonato et al., 2019）。为训练这类模型设计有效的自监督代理任务颇具挑战，我们将其留待后续研究。

## 7. 结论

本研究提出 SITS-Former，首个用于基于影像块的 SITS 分类的预训练表征模型。SITS-Former 在大规模无标注 Sentinel-2 时间序列上进行自监督预训练，可以通过微调方便地适配下游分类任务。大量实验表明，SITS-Former 优于先进方法，相较传统监督模型有显著提升，尤其在标注数据稀缺时。我们希望 SITS-Former 能大幅减轻人工标注负担，使深度学习更容易用于 SITS 相关应用。

仍有一些方面值得探索。例如，将 SITS-Former 扩展到 Sentinel-1 和 Sentinel-2 数据融合，是我们感兴趣的后续方向。探索更好的代理任务，以学到更有效的表征，也是一项重要工作。

## 8. 作者声明

我们声明，本稿件为原创，未曾发表，目前也未在其他地方接受发表审议。全体作者均已阅读并批准该稿件，没有符合署名条件但未被列出的人员。我们进一步确认，所有作者均已同意稿件中的署名顺序。

## 利益冲突声明

作者声明，没有已知的、可能被认为会影响本文所报告研究的经济利益冲突或个人关系。

## 致谢

本研究得到国家自然科学基金（项目编号 41901356、61906096、41701512）和江苏省自然科学基金（项目编号 BK20180786）的资助。

## 参考文献

- Anwer, R.M., Khan, F.S., van de Weijer, J., Molinier, M., Laaksonen, J., 2018. Binary patterns encoded convolutional neural networks for texture recognition and remote sensing scene classification. ISPRS J. Photogram. Remote Sens. 138, 74–85. <https://doi.org/10.1016/j.isprsjprs.2018.01.023>.
- Bazzi, H., Ienco, D., Baghdadi, N., Zribi, M., Demarez, V., 2020. Distilling Before Refine: Spatio-Temporal Transfer Learning for Mapping Irrigated Areas Using Sentinel-1 Time Series. IEEE Geosci. Remote Sens. Lett. 17 (11), 1909–1913.
- Benedetti, P., Ienco, D., Gaetano, R., Ose, K., Pensa, R.G., Dupuy, S., 2018. M3Fusion: A Deep Learning Architecture for Multiscale Multimodal Multitemporal Satellite Data Fusion. IEEE J. Sel. Topics Appl. Earth Observ. Remote Sens. 11, 4939–4949. <https://doi.org/10.1109/Jstars.2018.2876357>.
- Boryan, C., Yang, Z., Mueller, R., Craig, M., 2011. Monitoring US agriculture: the US Department of Agriculture, National Agricultural Statistics Service, Cropland Data Layer Program. Geocarto Int 26 (5), 341–358. <https://doi.org/10.1080/10106049.2011.562309>.
- Chen, T., Kornblith, S., Norouzi, M., Hinton, G., 2020. A Simple Framework for Contrastive Learning of Visual Representations, 37th International Conference on Machine Learning. International Machine Learning Society (IMLS), Virtual, Online, pp. 1575-1585.
- Cheng, G., Yang, C., Yao, X., Guo, L., Han, J., 2018. When Deep Learning Meets Metric Learning: Remote Sensing Image Scene Classification via Learning Discriminative CNNs. IEEE Trans. Geosci. Remote Sens. 56 (5), 2811–2821.
- Cheng, G., Zhou, P., Han, J., 2016. Learning Rotation-Invariant Convolutional Neural Networks for Object Detection in VHR Optical Remote Sensing Images. IEEE Trans. Geosci. Remote Sens. 54 (12), 7405–7415.
- Devlin, J., Chang, M.-W., Lee, K., Toutanova, K., 2019. BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding, 2019 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies. Association for Computational Linguistics (ACL), Minneapolis, MN, United States, pp. 4171-4186. 
- do Nascimento Bendini, H., Garcia Fonseca, L.M., Schwieder, M., Sehn Körting, T., ˜ Rufin, P., Del Arco Sanches, I., Leitao, P.J., Hostert, P., 2019. Detailed agricultural land classification in the Brazilian cerrado based on phenological information from dense satellite image time series. Int. J. Appl. Earth Obs. Geoinf. 82, 101872. <https://doi.org/10.1016/j.jag.2019.05.005>.
- Dong, H., Ma, W., Wu, Y., Zhang, J., Jiao, L., 2020. Self-Supervised Representation Learning for Remote Sensing Image Change Detection Based on Temporal Prediction. Remote Sens. 12 (11), 1868. <https://doi.org/10.3390/rs12111868>.
- Eudes Gbodjo, Y.J., Ienco, D., Leroux, L., 2020. Toward Spatio-Spectral Analysis of Sentinel-2 Time Series Data for Land Cover Mapping. IEEE Geosci. Remote Sens. Lett. 17 (2), 307–311.
- Feng, S., Zhao, J., Liu, T., Zhang, H., Zhang, Z., Guo, X., 2019. Crop Type Identification and Mapping Using Machine Learning Algorithms and Sentinel-2 Time Series Data. IEEE J. Sel. Topics Appl. Earth Observ. Remote Sens. 12 (9), 3295–3306.
- Garnot, V.S., Landrieu, L., 2021. Panoptic Segmentation of Satellite Image Time Series with Convolutional Temporal Attention Networks. In: Proceedings of the IEEE/CVF International Conference on Computer Vision (ICCV), pp. 4872–4881.
- Garnot, V.S., Landrieu, L., Giordano, S., Chehata, N., 2019. In: Time-Space Tradeoff in Deep Learning Models for Crop Classification on Satellite Multi-Spectral Image Time Series. IEEE, Yokohama, Japan, pp. 6247–6250. <https://doi.org/10.1109/IGARSS.2019.8900517>.
- Hang, R., Li, Z., Ghamisi, P., Hong, D., Xia, G., Liu, Q., 2020. Classification of Hyperspectral and LiDAR Data Using Coupled CNNs. IEEE Trans. Geosci. Remote Sens. 58 (7), 4939–4950.
- Hang, R., Li, Z., Liu, Q., Ghamisi, P., Bhattacharyya, S.S., 2021. Hyperspectral Image Classification With Attention-Aided CNNs. IEEE Trans. Geosci. Remote Sens. 59 (3), 2281–2293.
- Ienco, D., Eudes Gbodjo, Y.J., Interdonato, R., Gaetano, R., 2020. Attentive Weakly Supervised land cover mapping for object-based satellite image time series data with spatial interpretation. arXiv e-prints, arXiv:2004.14672.
- Ienco, D., Gaetano, R., Dupaquier, C., Maurel, P., 2017. Land Cover Classification via Multitemporal Spatial Data by Deep Recurrent Neural Networks. IEEE Geosci. Remote Sens. Lett. 14 (10), 1685–1689.
- Interdonato, R., Ienco, D., Gaetano, R., Ose, K., 2019. DuPLO: A DUal view Point deep Learning architecture for time series classificatiOn. ISPRS J. Photogram. Remote Sens. 149, 91–104. <https://doi.org/10.1016/j.isprsjprs.2019.01.011>.
- Ioffe, S., Szegedy, C., 2015. Batch Normalization: Accelerating Deep Network Training by Reducing Internal Covariate Shift, p. arXiv Preprint arXiv:1502.03167.
- Ji, S., Zhang, C., Xu, A., Shi, Y., Duan, Y., 2018. 3D Convolutional Neural Networks for Crop Classification with Multi-Temporal Remote Sensing Images. Remote Sens. 10 (2), 75. <https://doi.org/10.3390/rs10010075>.
- Jing, L., Tian, Y., 2020. Self-supervised Visual Feature Learning with Deep Neural Networks: A Survey. IEEE Trans Pattern Anal Mach Intell 43 (11), 4037–4058. <https://doi.org/10.1109/TPAMI.2020.2992393>.
- Kingma, D.P., Ba, J., 2014. Adam: A method for stochastic optimization, arXiv preprint arXiv:1412.6980.
- Kolesnikov, A., Zhai, X.H., Beyer, L., 2019. Revisiting Self-Supervised Visual Representation Learning, Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition (CVPR), pp. 1920-1929 DOI: 10.1109/Cvpr.2019.00202.   
- Lebourgeois, V., Dupuy, S., Vintrou, E., Ameline, M., Butler, S., Begue, A., 2017. A Combined Random Forest and OBIA Classification Scheme for Mapping Smallholder Agriculture at Different Nomenclature Levels Using Multisource Data (Simulated Sentinel-2 Time Series, VHRS and DEM). Remote Sens. 9 (3), 259. <https://doi.org/10.3390/rs9030259>.
- Lei Ba, J., Kiros, J.R., Hinton, G.E., 2016. Layer Normalization. arXiv e-prints, arXiv: 1607.06450.
- Li, H., Zhang, C.e., Zhang, S., Atkinson, P.M., 2020a. Crop classification from full-year fully-polarimetric L-band UAVSAR time-series using the Random Forest algorithm. Int. J. Appl. Earth Obs. Geoinf. 87, 102032. <https://doi.org/10.1016/j.jag.2019.102032>.
- Li, W.Y., Chen, H., Shi, Z.W., 2021. Semantic Segmentation of Remote Sensing Images With Self-Supervised Multitask Representation Learning. IEEE J. Sel. Topics Appl. Earth Observ. Remote Sens. 14, 6438–6450. <https://doi.org/10.1109/Jstars.2021.3090418>.
- Li, Z., Chen, G., Zhang, T., 2020b. A CNN-Transformer Hybrid Approach for Crop Classification Using Multitemporal Multisensor Images. IEEE J. Sel. Topics Appl. Earth Observ. Remote Sens. 13, 847–858.
- Liu, W., Gopal, S., Woodcock, C.E., 2004. Uncertainty and Confidence in Land Cover Classification Using a Hybrid Classifier Approach. Photogramm Eng Remote Sensing 70 (8), 963–971.
- Liu, X., Zhang, F., Hou, Z., Mian, L., Wang, Z., Zhang, J., Tang, J., 2021. Self-supervised Learning: Generative or Contrastive. IEEE Transactions on Knowledge and Data Engineering 1–1. <https://doi.org/10.1109/tkde.2021.3090866>.
- Minaee, S., Kalchbrenner, N., Cambria, E., Nikzad, N., Chenaghlu, M., Gao, J., 2021. Deep Learning–based Text Classification. ACM Comput Surv 54 (3), 1–40. <https://doi.org/10.1145/3439726>.
- Misra, G., Cawkwell, F., Wingler, A., 2020. Status of Phenological Research Using Sentinel-2 Data: A Review. Remote Sens. 12 (17), 2760. <https://doi.org/10.3390/rs12172760>.
- Pelletier, C., Valero, S., Inglada, J., Champion, N., Dedieu, G., 2016. Assessing the robustness of Random Forests to map land cover with high resolution satellite image time series over large areas. Remote Sens. Environ. 187, 156–168. <https://doi.org/10.1016/j.rse.2016.10.010>.
- Pelletier, C., Valero, S., Inglada, J., Champion, N., Marais Sicre, C., Dedieu, G., 2017. Effect of Training Class Label Noise on Classification Performances for Land Cover Mapping with Satellite Image Time Series. Remote Sens. 9 (2), 173. <https://doi.org/10.3390/rs9020173>.
- Pelletier, C., Webb, G., Petitjean, F., 2019. Temporal Convolutional Neural Network for the Classification of Satellite Image Time Series. Remote Sens. 11 (5), 523. <https://doi.org/10.3390/rs11050523>.
- Perez, L., Wang, J., 2017. The Effectiveness of Data Augmentation in Image Classification using Deep Learning. arXiv e-prints, arXiv:1712.04621.
- Phiri, D., Simwanda, M., Salekin, S., Nyirenda, V., Murayama, Y., Ranagalage, M., 2020. Sentinel-2 Data for Land Cover/Use Mapping: A Review. Remote Sens. 12 (14), 2291. <https://doi.org/10.3390/rs12142291>.
- Qiu, XiPeng, Sun, TianXiang, Xu, YiGe, Shao, YunFan, Dai, N., Huang, XuanJing, 2020. Pre-trained models for natural language processing: A survey. Sci. China Technol. Sci. 63 (10), 1872–1897. <https://doi.org/10.1007/s11431-020-1647-3>.
- Rußwurm, M., Körner, M., 2017. Temporal Vegetation Modelling Using Long Short-Term Memory Networks for Crop Identification from Medium-Resolution Multi-spectral Satellite Images. In: Proceedings of the 30th IEEE Conference on Computer Vision and Pattern Recognition Workshops, pp. 1496–1504. <https://doi.org/10.1109/CVPRW.2017.193>.
- Rußwurm, M., Körner, M., 2018. Multi-Temporal Land Cover Classification with Sequential Recurrent Encoders. ISPRS Int. J. Geo-Inform. 7 (4), 129. <https://doi.org/10.3390/ijgi7040129>.
- Rußwurm, M., Körner, M., 2020. Self-attention for raw optical Satellite Time Series Classification. ISPRS J. Photogram. Remote Sens. 169, 421–435. <https://doi.org/10.1016/j.isprsjprs.2020.06.006>.
- Saha, S., Bovolo, F., Bruzzone, L., 2020. Change Detection in Image Time-Series Using Unsupervised LSTM. IEEE Geosci. Remote Sens. Lett. 1–5 <https://doi.org/10.1109/lgrs.2020.3043822>.
- Salehi Shahrabi, H., Ashourloo, D., Moeini Rad, A., Aghighi, H., Azadbakht, M., Nematollahi, H., 2020. Automatic silage maize detection based on phenological rules using Sentinel-2 time-series dataset. Int. J. Remote Sens. 41 (21), 8406–8427. <https://doi.org/10.1080/01431161.2020.1779377>. 
- Sheeren, D., Fauvel, M., Josipovic, V., Lopes, M., Planque, C., Willm, J., Dejoux, J.-F., 2016. Tree Species Classification in Temperate Forests Using Formosat-2 Satellite Image Time Series. Remote Sens. 8 (9), 734. <https://doi.org/10.3390/rs8090734>.
- Solano-Correa, Y.T., Bovolo, F., Bruzzone, L., 2019. In: A Semi-Supervised Crop-Type Classification Based on Sentinel-2 NDVI Satellite Image Time Series And Phenological Parameters. IEEE, Yokohama, Japan, pp. 457–460. <https://doi.org/10.1109/IGARSS.2019.8897922>.
- Solano-Correa, Y.T., Bovolo, F., Bruzzone, L., Fernandez-Prieto, D., 2020. A Method for the Analysis of Small Crop Fields in Sentinel-2 Dense Time Series. IEEE Trans. Geosci. Remote Sens. 58 (3), 2150–2164.
- Srivastava, N., Hinton, G., Krizhevsky, A., Sutskever, I., Salakhutdinov, R., 2014. Dropout: A Simple Way to Prevent Neural Networks from Overfitting. J. Mach. Learn. Res. 15, 1929–1958.
- Sun, Z., Di, L., Fang, H., 2019. Using long short-term memory recurrent neural network in land cover classification on Landsat and Cropland data layer time series. Int. J. Remote Sens. 40 (2), 593–614. <https://doi.org/10.1080/01431161.2018.1516313>.
- Tao, C., Qi, J., Lu, W., Wang, H., Li, H., 2020. Remote Sensing Image Scene Classification With Self-Supervised Paradigm Under Limited Labeled Samples. IEEE Geosci. Remote Sens. Lett. 1–5 <https://doi.org/10.1109/LGRS.2020.3038420>.
- Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A.N., Kaiser, L., Polosukhin, I., 2017. Attention Is All You Need. In: 31st Annual Conference on Neural Information Processing Systems, pp. 5999–6009.
- Vincenzi, S., Porrello, A., Buzzega, P., Cipriano, M., Fronte, P., Cuccu, R., Ippoliti, C., Conte, A., Calderara, S., 2021. The color out of space: learning self-supervised representations for Earth Observation imagery. In: Proceedings of the 25th International Conference on Pattern Recognition, pp. 3034–3041. <https://doi.org/10.1109/ICPR48806.2021.9413112>.
- Waldner, F., Diakogiannis, F.I., 2020. Deep learning on edge: Extracting field boundaries from satellite images with a convolutional neural network. Remote Sens. Environ. 245, 111741. <https://doi.org/10.1016/j.rse.2020.111741>.
- Wang, H., Zhao, X., Zhang, X., Wu, D., Du, X., 2019. Long Time Series Land Cover Classification in China from 1982 to 2015 Based on Bi-LSTM Deep Learning. Remote Sens. 11 (14), 1639. <https://doi.org/10.3390/rs11141639>.
- Wang, M.o., Wang, J., Chen, L.i., 2020. Mapping Paddy Rice Using Weakly Supervised Long Short-Term Memory Network with Time Series Sentinel Optical and SAR Images. Agriculture 10 (10), 483. <https://doi.org/10.3390/agriculture10100483>.
- Wang, S., Quan, D., Liang, X., Ning, M., Guo, Y., Jiao, L., 2018. A deep learning framework for remote sensing image registration. ISPRS J. Photogram. Remote Sens. 145, 148–164. <https://doi.org/10.1016/j.isprsjprs.2017.12.012>.
- Wang, Y.A., Chen, Y.N., 2020. What Do Position Embeddings Learn? An Empirical Study of Pre-Trained Language Model Positional Encoding. In: Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing, pp. 6840–6849.
- Yuan, Y., Lin, L., 2021. Self-Supervised Pretraining of Transformers for Satellite Image Time Series Classification. IEEE J. Sel. Topics Appl. Earth Observ. Remote Sens. 14, 474–487.
- Yuan, Y., Lin, L., Huo, L.-Z., Kong, Y.-L., Zhou, Z.-G., Wu, B., Jia, Y., 2020. Using An Attention-Based LSTM Encoder–Decoder Network for Near Real-Time Disturbance Detection. IEEE J. Sel. Topics Appl. Earth Observ. Remote Sens. 13, 1819–1832.
- Yue, J., Fang, L., Rahmani, H., Ghamisi, P., 2021. Self-Supervised Learning With Adaptive Distillation for Hyperspectral Image Classification. IEEE Trans. Geosci. Remote Sens. 60, 1–13. <https://doi.org/10.1109/TGRS.2021.3057768>.
- Zhang, M., Li, W., Du, Q., 2018. Diverse Region-Based CNN for Hyperspectral Image Classification. IEEE Trans. Image Process 27 (6), 2623–2634.
- Zhao, W., Qu, Y., Chen, J., Yuan, Z., 2020a. Deeply synergistic optical and SAR time series for crop dynamic monitoring. Remote Sens. Environ. 247, 111952. <https://doi.org/10.1016/j.rse.2020.111952>.
- Zhao, Z., Luo, Z.e., Li, J., Chen, C., Piao, Y., 2020b. When Self-Supervised Learning Meets Scene Classification: Remote Sensing Scene Classification Based on a Multitask Learning Framework. Remote Sens. 12 (20), 3276. <https://doi.org/10.3390/rs12203276>.
- Zhong, L., Hawkins, T., Biging, G., Gong, P., 2011. A phenology-based approach to map crop types in the San Joaquin Valley. California. Int. J. Remote Sens. 32 (22), 7777–7804. <https://doi.org/10.1080/01431161.2010.527397>.
- Zhong, L.H., Hu, L.N., Zhou, H., 2019. Deep learning based multi-temporal crop classification. Remote Sens. Environ. 221, 430–443. <https://doi.org/10.1016/j.rse.2018.11.032>.
- Zhu, Z., Woodcock, C.E., 2014. Continuous change detection and classification of land cover using all available Landsat data. Remote Sens. Environ. 144, 152–171. <https://doi.org/10.1016/j.rse.2014.01.011>.
