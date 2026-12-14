# AgriFM：用于农业制图的多源时序遥感基础模型

Wenyuan Liᵃ、Shunlin Liangᵃ\*、Keyan Chenᵇ、Yongzhe Chenᵃ、Han Maᵃ、Jianglei Xuᵃ、Yichuan Maᵃ、Yuxiang Zhangᵃ、Shikang Guanᵃ、Husheng Fangᶜ、Zhenwei Shiᵇ

- ᵃ 香港大学地理学系赛马会定量遥感 STEM 实验室，中国香港特别行政区
- ᵇ 北京航空航天大学宇航学院空天智能科学与技术系，中国北京
- ᶜ 武汉大学遥感信息工程学院，中国武汉

*通信作者为 Shunlin Liang（<shunlin@hku.hk>）。*

*Remote Sensing of Environment*，第 334 卷（2026），115234。DOI 为 10.1016/j.rse.2026.115234。

2025 年 5 月 28 日收稿，2025 年 10 月 22 日收到修订稿，2026 年 1 月 4 日接受，2026 年 1 月 9 日在线发表。责任编辑为 Marie Weiss 博士。

© 2026 Elsevier Inc. 保留所有权利，包括文本与数据挖掘、AI 训练及类似技术的相关权利。

## 研究亮点

- 提出用于农业制图的多源时序遥感基础模型。
- 构建全球预训练数据集，包含超过 2,500 万幅带有时序信息的影像。
- 构建兼顾通用性和性能的统一制图框架。

## 摘要

气候变化和人口增长使精细农业制图对保障粮食安全更加重要。农业制图需要对多尺度时空模式进行稳健建模，空间上涵盖细粒度地块纹理与景观背景，时间上涵盖短期物候与整个生长季的动态。现有方法往往分别处理空间和时间特征，因而难以捕捉关键的农业动态。基于 Transformer 的遥感基础模型（RSFM）可以统一建模时空特征，但多数模型仍存在不足。有些模型采用固定窗口，忽视作物的多尺度特征，有些则完全忽略时间信息。为此，我们提出用于农业制图的多源、多时相基础模型 AgriFM。它在 Video Swin Transformer 主干网络中引入同步时空下采样策略，高效处理长序列和可变长度的卫星时间序列，同时保留多尺度空间与物候信息。模型用具有全球代表性的数据集预训练，数据集包含 MODIS、Landsat-8/9 和 Sentinel-2 的超过 2,500 万幅影像，以各地表覆盖类型的比例作为预训练监督。AgriFM 还集成了通用解码器，能动态融合主干网络各阶段的多源特征，适应不同时序长度，从而为不同卫星数据和任务提供一致、可扩展的制图能力。模型支持多种任务，包括农用地制图、地块边界提取、农业土地利用／地表覆盖制图，以及利用不同数据源识别冬小麦、水稻等特定作物。综合评估表明，AgriFM 在多项农业制图任务上始终优于现有深度学习模型和通用 RSFM。代码和模型可在 https://github.com/flyakon/AgriFM 和 https://glass.hku.hk 获取。

**关键词**：基础模型、农业制图、遥感、深度学习

## 1. 引言

人口快速增长和气候变化影响加剧，使全球粮食安全成为紧迫问题（Wheeler and Von Braun, 2013；Singh et al., 2023）。卫星遥感为大范围农业监测和精细作物制图提供了有效工具，已成为应对这一挑战的重要手段（Van Tricht et al., 2023；Fang et al., 2024；Chen et al., 2025b）。近年来的技术进步提升了对地观测数据的空间和时间分辨率（Yuan et al., 2020；Ma et al., 2025；Liang et al., 2021；Jiang et al., 2023），为精细农业制图带来新的机会，也要求采用更复杂的分析方法，从复杂时空模式中提取有意义的农业信息。

农用地制图、农业土地利用／地表覆盖制图及作物制图对精度的要求不断提高，催生了多种方法，最早的一类是基于物候的方法。它们利用不同作物的物理属性，包括不同波段的反射率和各生长阶段特有的物候特征。识别作物整个生长周期中的变化，可以有效区分不同作物（Qiu et al., 2022；Dong et al., 2020；Qiu et al., 2017；Liang et al., 2024；Ashourloo et al., 2022）。Qiu et al. (2022) 将物候制图算法与像元纯度阈值结合，利用 500 m MODIS 数据绘制中国多种种植制度的年度全国地图，总体精度达到 89%。Ashourloo et al. (2022) 以 Sentinel-2 时间序列为基础，提出在大范围内利用物候区分小麦和大麦的方法，总体精度超过 76%。这些方法需要针对任务和研究区设定不同阈值，适用性受到明显影响。在复杂场景和任务中，制图结果可能出错，甚至无法完成制图。

机器学习方法（Yin et al., 2020；Yang et al., 2023；Xuan et al., 2023；Van Tricht et al., 2023）在一定程度上解决了适应性问题。它们利用随机森林（Breiman, 2001）、支持向量机（SVM）（Hearst et al., 1998）等算法，建立卫星光谱数据与农业土地利用／地表覆盖之间的关系。效果很大程度上依赖充足的地面真值数据，而许多情形下很难获得这些数据。Van Tricht et al. (2023) 利用随机森林构建了 WorldCereal，该产品可在全球使用，按季节更新作物和灌溉制图。Yin et al. (2020) 基于随机森林和 Landsat 时间序列测绘耕地撂荒的范围和时间，并在全球 14 个不同研究区进行了检验。虽然机器学习广泛用于农业制图，但往往难以同时理解卫星观测中的空间和时间信息，因此在复杂任务上表现较弱，处理大规模遥感数据的能力也有限。

深度学习是机器学习的一个分支，已被证明能够有效处理和理解大规模数据，推动多个领域发展（Li et al., 2021；Miller et al., 2024；Li et al.）。深度学习模型包括卷积神经网络（CNN）（He et al., 2016）、长短期记忆网络（LSTM）（Yu et al., 2019）和 Transformer（Vaswani et al., 2017）。Waldner and Diakogiannis (2020) 提出数据驱动的方法，采用以全连接 UNet 为主干的深度卷积网络 ResUNet-a，从卫星数据中准确地大规模提取地块边界。由于普通 CNN 无法处理时序遥感影像，有研究用三维 CNN（Hara et al., 2018）或 LSTM 为这些任务提供时间特征。Gallo et al. (2023) 用三维卷积神经网络处理 Sentinel-2 时间序列，实现生长季内的动态作物制图，并可实时更新。也有研究加入 LSTM 提取额外时间信息，得到了较好的结果（Turkoglu et al., 2021；Rußwurm et al., 2023；Barriere et al., 2024）。

近年来，Transformer 在计算机视觉（Zhang et al., 2024a）、遥感影像处理（Chen et al., 2024）和对地观测任务（Li et al., 2024）中取得突破。基于 Transformer 的遥感基础模型（RSFM）被认为更适合处理多源时序遥感数据（Zhou et al., 2024a）。视觉 Transformer（ViT）（Dosovitskiy et al., 2021）和 Swin Transformer（Liu et al., 2021, 2022）是构建基础模型的两种主要架构。RSFM 通常先在大量遥感数据上预训练，再用少量有标签数据微调来完成特定任务（Tan et al., 2023；Zhu et al., 2024；Zhou et al., 2024b；Lu et al., 2024；Zhang et al., 2024b）。预训练的关键是让网络从大量遥感数据中学习表征（Cong et al., 2022；Reed et al., 2023）。常见方法包括掩码图像建模（MIM）（Hondru et al., 2025）和对比学习（CL）（Chen et al., 2020；He et al., 2020；Hondru et al., 2025）。在能够获得大量带标签遥感数据的情况下，有监督预训练也很有效（Feng et al., 2021；Chen et al., 2025a）。

基于 Transformer 的 RSFM 在从遥感数据中提取时空特征方面展现出较大潜力。模型能够端到端地建模时间序列并整合多源数据，而准确的农业制图需要覆盖完整的作物生长周期，因此这类模型很有应用前景（Tseng et al., 2025；Sumbul et al., 2025）。一些研究已率先探索了 RSFM 在作物制图中的用途。Fang et al. (2025) 结合 NASA 与 IBM 的 Prithvi 基础模型（Jakubik et al., 2023）以及协调化 Landsat 与 Sentinel-2 数据（HLS30）（Claverie et al., 2018），开发水稻制图方法并绘制了季风亚洲的水稻分布图。Qin et al. (2025) 则提出时空掩码策略，预训练时空协同学习网络（STCLN），提取对作物制图有用的表征。

这些方法主要依赖 ViT。它处理时间数据较直接，在掩码图像建模预训练时的计算开销也相对较低。然而，ViT 的下采样机制和固定的时空图块窗口可能损害作物制图效果。先前研究（Chen et al., 2017；Huang et al., 2020）发现，逐像元分类需要保留准确的空间特征，而 ViT 的图块嵌入往往采用幅度较大且固定的下采样，例如使用 16×16 图块，可能丢失细微的时空差异。虽然原文所称 Fang 和 Qi 的方法做了专门调整以缓解这些局限，但也增加了方法复杂度，限制了泛化能力。

Swin Transformer 的分层特征提取类似于 CNN 的多尺度处理，看起来更适合农业制图。与 U-Net 一样，Swin Transformer 能融合不同尺度的特征以提高空间精度（Cao et al., 2022）。不过，已有基于 Swin 的 RSFM 数量较少，而且通常忽略时间信息，明显限制了其对作物监测的适用性。Video Swin Transformer（Liu et al., 2022）原生支持时空联合处理，但很少有现成 RSFM 将其作为主干。

为弥补这些不足，本文首先论证农业制图需要同步进行分层时空特征提取，进而改进了 Video Swin Transformer（Liu et al., 2022），使时间下采样与空间下采样同步。改进后的主干可统一、高效地处理长序列与可变长度的卫星时间序列，同时保留关键的多尺度空间模式和物候动态。在此基础上，我们开发面向农业制图的多源时序遥感基础模型 AgriFM。

AgriFM 使用时间信息丰富的 MODIS、Landsat-8/9 和 Sentinel-2 数据，以全球地表覆盖产品监督预训练。预训练集包含超过 2,500 万幅全球采样的影像，来源为 MODIS（250 m 和 500 m）、Landsat-8/9（30 m）以及 Sentinel-2（10 m 和 20 m）。通过同步时空下采样，每次预训练迭代从各卫星数据源动态采样 3 至 32 帧。按时间尺度调整下采样比率，可以在支持不同序列长度的同时使特征图维度保持一致。模型由此从多样的时间上下文中学习稳健的表征，捕捉不同农业监测场景中的多尺度物候模式。

许多 RSFM 使用 MIM 或 CL 预训练。我们使用 GLC_FCS30D（Zhang et al., 2024c）的地表覆盖比例做有监督预训练。具体而言，从每个样本覆盖范围内提取影像级地表覆盖比例作为回归目标，使用 L1 损失优化。这沿用了已有研究中利用地表覆盖先验的有效做法（Li et al., 2022；Wang et al., 2024）。为减轻参考产品精度不足带来的监督噪声，我们使用以指数移动平均更新的辅助教师网络，引导模型学习稳健特征，同时滤除不可靠的监督信号。

AgriFM 采用通用解码器动态融合多尺度时空表征，支持农用地制图、地块边界提取、农业土地利用／地表覆盖制图及冬小麦、水稻等特定作物制图。我们系统比较了三类方法：（1）基于 ViT 的 RSFM，包括 Prithvi（Jakubik et al., 2023）、SatMAE（Cong et al., 2022）、Galileo（Tseng et al., 2025）和 SMARTIES（Sumbul et al., 2025）；（2）缺少时序处理的 Swin 模型，包括 PIS（An et al., 2024）和 GFM（Mendieta et al., 2023）；（3）传统深度学习方法（CNN／LSTM）。实验中，AgriFM 持续取得更好的表现，尤其能保留地块级制图必需的精细空间细节，并有效建模作物类型分析所需的长期时间模式。这两方面是已有方法的明显短板。AgriFM 在单一网络架构中统一处理异构数据源、可变时间序列和多种制图任务，无需为每种任务单独改造模型，并可在各任务上保持稳健表现。

## 2. 方法与数据

图 1 展示 AgriFM 的完整流程，可分为两个阶段。第一阶段构建大规模预训练数据集，提取地表覆盖比例作为预训练监督。第二阶段开发多源时序基础模型并开展预训练。在 AgriFM 基础上，构建通用解码器并用标签微调，即可形成统一制图框架。

### 2.1. 预训练数据准备

我们构建了全球预训练数据集，由多源时序卫星数据以及全球地表覆盖产品 GLC_FCS30D（Zhang et al., 2024c）提供的地表覆盖比例组成。

#### 2.1.1. 预训练用多源卫星数据

模型预训练的输入来自全球采集的 Sentinel-2、Landsat-8/9 和 MODIS 数据。图 2 给出预训练样本的空间分布。

Terra 卫星的 MODIS 数据包括地表反射率产品 MOD09A1 和 MOD09Q1，时间分辨率均为 8 天，空间分辨率分别为 500 m 和 250 m。MOD09Q1 提供 250 m 的前两个波段。我们从 MOD09A1 中提取 500 m 的第 3 至第 7 波段，再重采样至 250 m。预训练使用 2020 至 2022 年的 MODIS 数据。

30 m Landsat 地表反射率数据来自 NASA 的协调化 Landsat 与 Sentinel-2（HLS）项目（Claverie et al., 2018）。该项目旨在利用 Landsat-8/9（L30）上的陆地成像仪（OLI）与 Sentinel-2A/B（S30）上的多光谱仪（MSI），生成协调化的地表反射率产品，包括将 Landsat 8/9 的原始投影调整为与 Sentinel-2 一致。预训练在全球收集 2022 年的 HLS L30 Landsat 8/9 数据，分辨率为 30 m，使用蓝、绿、红、近红外、短波红外 1 和短波红外 2 共六个波段。结合 Landsat 8/9 双星和轨道重叠观测，HLS L30 将单颗 Landsat 卫星原生 16 天的重访周期缩短至名义上的 4 至 7 天有效时间分辨率，有助于捕捉快速的作物物候变化。

Sentinel-2 使用四个 10 m 波段和六个 20 m 波段，包括蓝、绿、红、红边 1、红边 2、红边 3、近红外 B08、近红外 B08A、短波红外 1 和短波红外 2。可见光和近红外波段尤其适于区分植被类型、识别水体和监测城市区域。所有波段重采样到 10 m。样本采集于 2021 和 2022 年，时间分辨率为 5 天。

#### 2.1.2. 用于预训练监督的地表覆盖产品

我们用 GLC_FCS30D（Zhang et al., 2024c）全球地表覆盖产品提取每个预训练样本的地表覆盖比例，以监督基础模型的预训练。

GLC_FCS30D 是覆盖 1985 至 2022 年的全球地表覆盖产品，用 30 m Landsat 数据生成，包含三个地表覆盖分类层级和 35 个细分类别。我们预训练所用的基本类别包括耕地、林地、灌木地、草地、湿地、水体、裸地和不透水面。

预训练时，将原始卫星数据切分为 224×224 的影像，计算每幅影像范围内的地表覆盖分布及其比例（Li et al., 2021），作为预训练监督。对输入遥感影像 $\mathbf I$，首先确定其地理覆盖范围。左上角坐标记为 $[\mathrm{lon}_{\min},\mathrm{lat}_{\max}]$，右下角坐标记为 $[\mathrm{lon}_{\max},\mathrm{lat}_{\min}]$。空间范围 $\Omega$ 是由这两点界定的矩形。从地表覆盖产品 $\mathcal L$ 提取 $\Omega$ 内的分类图 $\mathbf L$。

$$
\mathbf L=\mathcal L(i,j),\quad\forall(i,j)\in\Omega,\tag{1}
$$

$\mathbf L$ 为地表覆盖图，$\mathbf L_{i,j}\in\{1,2,\ldots,K\}$ 是像元 $(i,j)$ 的地表覆盖类别，$K$ 为类别总数。由此提取由上述左上角与右下角坐标界定的 $\Omega$ 内全部像元。实现时重点关注数据集中最常见的八类：（1）耕地、（2）林地、（3）灌木地、（4）草地、（5）湿地、（6）水体、（7）裸地、（8）城市。其余类别归入背景。

$\Omega$ 内第 $k$ 类地表覆盖的比例 $p_k$ 按下式计算。

$$
p_k=\frac{1}{N}\sum_{i=1}^{H}\sum_{j=1}^{W}\mathbb I(\mathbf L_{i,j}=k).\tag{2}
$$

$N=H\times W$ 为 $\Omega$ 内的像元总数，$\mathbb I(\cdot)$ 是指示函数，条件成立时为 1，否则为 0。$H$ 和 $W$ 为分类图的空间维度。

最终的地表覆盖比例特征向量定义如下。

$$
\mathbf p=[p_0,p_1,p_2,\ldots,p_8]^{T}\in\mathbb R^9,\tag{3}
$$

$p_1$ 到 $p_8$ 分别为相应地表覆盖类别的比例，$p_0$ 是未明确列出的其他类别之和，表示背景或无数据部分。

我们选择以地表覆盖比例进行监督，主要有三个原因。首先，已有研究（Li et al., 2021）表明，地表覆盖信息能帮助模型在预训练中获取地理先验。虽然影响机制很难精确量化，但实证显示该约束显著提高了训练效率和稳定性。其次，有监督预训练与早期经过广泛验证的 ImageNet 预训练方法一致（Deng et al., 2009）。最后，MIM 盛行主要是因为自然影像标签稀缺，而带地理参考的遥感数据可以按地理坐标自动对齐地表覆盖信息，标注成本接近零，因此可以使用权威地表覆盖产品并保持可扩展性。

#### 2.1.3. 预训练数据集

预处理后得到多源时序预训练数据，来源为 250 m 和 500 m 的 MODIS、30 m 的 Landsat 8/9，以及 10 m 和 20 m 的 Sentinel-2。为满足深度学习模型的输入要求，我们随机选择数据，将原始影像裁成 224×224 像元，每幅影像还构建至少含 16 帧的时间序列。计算地表覆盖比例用作预训练监督，舍弃仅含背景地表覆盖的影像。

表 1 详细说明预训练数据集。每个数据源在每个区域都使用至少一整年的观测构建时序样本，使样本覆盖完整的年度植被周期。与图 1 的模型输入相对应，共有 Sentinel-2、Landsat 和 MODIS 三类序列。由于预训练的计算资源限制，我们从每条年度序列随机选取 16 帧，保留时间顺序，作为模型输入。

表 1 中，“序列数量”指每个区域包含至少一整年观测的时序序列数，“总数”指所有序列的单幅影像数之和。最终预训练数据共含 25,244,211 幅影像。不同数据源刻意不做空间对齐。如图 1 所示，每次预训练同时处理在时间和空间上互相独立的 Sentinel-2、Landsat 和 MODIS 序列，来自不同位置和时间戳。模型分别估算各数据源的地表覆盖比例，以实现稳健的跨传感器特征学习，同时保持计算效率。

### 2.2. 方法

AgriFM 是面向农业制图的多源时序遥感基础模型。它基于改进的 Video Swin Transformer，能够接收多源时序遥感影像，并提取各下采样阶段的时空特征。基础模型预训练完成后，构建通用解码器，接收模型各下采样阶段的特征，针对不同标签生成相应的制图结果。框架的整体结构见图 3。

#### 2.2.1. 多源时序基础模型

输入包括 MODIS 数据 $\mathbf I_M\in\mathbb R^{7\times T\times H\times W}$、Landsat-8/9 数据 $\mathbf I_L\in\mathbb R^{6\times T\times H\times W}$ 以及 Sentinel-2 数据 $\mathbf I_S\in\mathbb R^{10\times T\times H\times W}$。

为统一处理多源卫星数据，我们为各模态分别实现三维卷积图块嵌入模块。每个模块用单个三维卷积层（Conv3D）同时完成两项操作：把输入切分为互不重叠的时空图块，并把图块投影到嵌入空间。卷积核大小和步幅均设为目标图块大小 $(S_1,D_1,D_1)$，其中 $S_1$ 是图块的时间维度，$D_1$ 是空间维度。该设置使图块在互不重叠的同时覆盖整个输入数据立方体（通道数 × 时间 × 高度 × 宽度）。

对每个输入图块，Conv3D 将像元值展平，再通过学习得到的线性投影输出 $C_1=128$ 维向量。生成的图块嵌入序列分别为 MODIS token $\mathbf F_1^M\in\mathbb R^{C_1\times T_1\times H_1\times W_1}$、Landsat token $\mathbf F_1^L\in\mathbb R^{C_1\times T_1\times H_1\times W_1}$ 和 Sentinel token $\mathbf F_1^S\in\mathbb R^{C_1\times T_1\times H_1\times W_1}$，共同构成 AgriFM 主干的标准化输入。输出尺寸由图块参数决定，即 $T_1=\lfloor T/S_1\rfloor$、$W_1=\lfloor W/D_1\rfloor$、$H_1=\lfloor H/D_1\rfloor$。

AgriFM 采用改进的 Video Swin Transformer（Liu et al., 2022）作为主干，可同时从输入卫星时间序列中提取空间和时间特征。模型分为四个层级阶段，每个阶段有 $2n$ 个交替的 Video Swin Transformer 层。偶数层采用基于窗口的多头自注意力（W-MSA），在互不重叠的 $M\times M\times N$ 窗口内建模局部时空关系。奇数层采用移位窗口注意力（SW-MSA），沿空间轴和时间轴移动窗口以建立跨窗口联系。两种注意力机制配合，在计算效率和全局上下文建模之间取得平衡。

基础模型主干的四个分层阶段逐步提取并细化多源卫星数据的时空特征。第一阶段使用上述图块嵌入模块，将来源不同的原始影像转换为统一的 token 表征，建立共用特征空间。后续三个阶段（阶段 2 至 4）结构相同，先做图块合并以降低特征图分辨率并增加通道维度，然后用一系列 Transformer 块学习时空特征。这些块保留原始 Video Swin Transformer 架构，用移位窗口注意力高效捕捉局部和全局依赖。

三种卫星数据源（MODIS、Landsat-8/9 与 Sentinel-2）均经过相同的架构组件处理。为简化记号，用不含上标的 $\mathbf F_i$ 与 $\mathbf X_i$ 泛指任一数据源在第 $i$ 阶段的图块合并输出和 Transformer 块输出。具体到各数据源时，用上标区分，$\mathbf F_i^M$、$\mathbf F_i^L$、$\mathbf F_i^S$ 与 $\mathbf X_i^M$、$\mathbf X_i^L$、$\mathbf X_i^S$ 分别表示 MODIS、Landsat 和 Sentinel-2 的相应特征。

架构的主要改动是，在阶段间的图块合并中同步进行时空下采样。传统方法通常只压缩空间维度，我们则同时压缩空间和时间维度。

空间下采样时，沿高度和宽度两个方向分别从 $0$ 到 $D_i-1$ 的各起始位置，以相同的步幅 $D_i$ 采样。这产生恰好 $D_i\times D_i$ 种采样模式，各有不同的空间偏移，合起来可覆盖整个输入特征图。时间下采样时，沿时间维度对连续 $S_i$ 帧做平均池化，整合时间信息并保留输入序列的关键特征。随后沿通道维度拼接所有结果，再通过线性投影把通道维度扩到 $C_{i+1}=2C_i$。两个空间维度分别缩小 $D_i$ 倍，时间维度缩小 $S_i$ 倍。

该操作把阶段 $i$ 的特征 $\mathbf F_i\in\mathbb R^{T_i\times H_i\times W_i\times C_i}$ 转换为 $\mathbf X_i\in\mathbb R^{T_{i+1}\times H_{i+1}\times W_{i+1}\times C_{i+1}}$，输出各维度的大小如下。

$$
T_{i+1}=\lfloor T_i/S_i\rfloor,\quad H_{i+1}=\lfloor H_i/D_i\rfloor,\quad W_{i+1}=\lfloor W_i/D_i\rfloor,\quad C_{i+1}=2C_i.\tag{4}
$$

同步时空下采样使模型可以动态处理 3 至 32 帧的输入序列，适用于需要灵活建模不同作物物候周期的制图任务。在图块嵌入模块中，少于 16 帧的序列采用时间图块大小 2，较长的序列采用 4，空间图块始终为 4×4。后续的图块合并（阶段 2 至 4）统一采用时间下采样因子 2。当时间维度小于下采样因子时，平均池化保留剩余帧。模型通过各层级逐步学习多尺度时间模式，在保持计算效率的同时捕捉不同时间粒度的物候特征，从而处理不同长度的序列（3 至 32 帧）。

#### 2.2.2. 以地表覆盖比例做有监督预训练

我们用地表覆盖比例作预训练监督，引导模型学习有语义意义的表征。由主干最终输出到预测地表覆盖比例，需要进行特征变换。第 4 阶段输出 $\mathbf X_4\in\mathbb R^{T_4\times H_4\times W_4\times C_4}$ 先做时空全局平均池化，汇总全部时间和空间位置的信息。

$$
\mathbf x=\frac{1}{T_4\cdot H_4\cdot W_4}\sum_{t=1}^{T_4}\sum_{h=1}^{H_4}\sum_{w=1}^{W_4}\mathbf X_4[:,t,h,w].\tag{5}
$$

该操作压缩时空维度并保留各通道的信息，得到紧凑特征向量 $\mathbf x\in\mathbb R^{C_4}$，表示输入序列的全局特征。随后，向量经过只有一个隐藏层的多层感知机（MLP），完成回归。

$$
\hat{\mathbf p}=\sigma(\mathbf W_2\cdot\operatorname{ReLU}(\mathbf W_1\mathbf x+\mathbf b_1)+\mathbf b_2),\tag{6}
$$

$\mathbf W_1\in\mathbb R^{D\times C_4}$ 和 $\mathbf W_2\in\mathbb R^{K\times D}$ 分别为隐藏层和输出层的权重矩阵，$D$ 为隐藏层维度，$K$ 为地表覆盖类别数。ReLU 激活函数带来的非线性变换使特征可以进行复杂交互。最终的 sigmoid 函数 $\sigma$ 将 $\hat{\mathbf p}$ 的各元素限制在 $[0,1]$，确保比例估计有效。这套预训练框架促使模型学习与实际地表属性直接对应的表征，为下游农业监测建立基础。

预训练以 GLC_FCS30D 提取的地表覆盖比例为监督，使用 L1 损失。

$$
L_p=\sum_{i=1}^{N}|\hat{\mathbf p}_i-\mathbf p_i|,\tag{7}
$$

$\hat{\mathbf p}_i$ 和 $\mathbf p_i$ 分别表示估计比例和监督比例。

考虑到监督比例可能存在噪声，我们用均值教师（mean teacher）方法（Tarvainen and Valpola, 2017；Li et al., 2021）减轻噪声对预训练的影响。原网络称为学生网络，复制其结构作为教师网络。在每次预训练迭代中，先计算教师网络估计的比例 $\mathbf q$，然后计算教师估计与学生网络输出 $\hat{\mathbf p}$ 之间的损失。

$$
L_t=\sum_{i=1}^{N}|\mathbf q_i-\hat{\mathbf p}_i|,\tag{8}
$$

教师网络参数不经梯度下降更新，而是用学生网络参数做小步长移动平均。

$$
\theta_t=\alpha\cdot\theta_t+(1-\alpha)\cdot\theta_s,\tag{9}
$$

$\theta_t$ 和 $\theta_s$ 分别为教师和学生的网络参数，$\alpha$ 为控制教师参数更新速度的衰减因子。

均值教师让学生同时从有噪声的标签和教师的稳定预测中学习，教师则通过指数移动平均（EMA）逐步吸收学生网络学到的内容。由较高平滑系数 $\alpha$ 调节的相互改进，使收敛方向保持一致。随着预训练推进，教师参数成为学生权重在时间上的稳健集成，在滤除标签噪声的同时保持两个模型的一致性。

#### 2.2.3. 用于统一制图的通用解码器

多源时序基础模型支持在统一作物制图框架中处理不同来源的异构时序遥感数据，并可从不同采样阶段提取特征。基础模型擅长提取特征，输出制图结果则需要解码器。为有效利用多尺度时序特征，我们设计通用解码器，统一处理多种农业制图任务。

对包含 $K$ 个输入数据源的任务，数据源可以是 MODIS、Landsat-8/9 和 Sentinel-2 的任意组合，基础模型先独立提取各自的特征。解码器通过三个上采样层重建一张作物地图，每层使用上采样和卷积将分辨率加倍。第 $j$ 个解码层融合两项输入：（1）上一层上采样后的特征 $U_{j-1}$，以编码器第 4 阶段输出 $X_4$ 初始化；（2）来自编码器第 $i=4-j$ 阶段、由跳跃连接传递的特征 $X_i$。每层包括重排、插值、拼接和特征融合。给定基础模型第 $i$ 阶段的特征 $\mathbf F_i\in\mathbb R^{T_i\times H_i\times W_i\times C_i}$，重排将时间和通道维度合并为 $\mathbf F_i^{\prime}\in\mathbb R^{H_i\times W_i\times(T_i\times C_i)}$，再经插值上采样至所需空间尺寸。拼接沿通道维度把上采样后的特征与上一解码层输出合并，得到 $\mathbf U_j^c\in\mathbb R^{H_i\times W_i\times(K\times C_i+C_{i-1})}$。最后，特征融合模块通过两个卷积层和一个批归一化层处理拼接后的特征，生成解码层输出 $\mathbf U_j$。

若任务要求辅助数据，可绕过重排操作，直接整合额外特征图，例如 CNN 提取的特征。最终解码输出经分类层处理得到制图结果。训练目标是最小化交叉熵损失。

$$
L=-\sum_i y_i\log(\hat y_i)\tag{10}
$$

$y_i$ 为真值标签，$\hat y_i$ 为预测概率。由于农业制图任务普遍存在类别不平衡，训练采用难样本挖掘，让模型集中学习较难的样本。

### 2.3. 下游制图任务及验证

本研究的目标是构建农业制图基础模型。验证侧重于在有标签时检验其表现，既要评估 AgriFM 能否有效处理多种任务，也要检验它能否超过现有遥感基础模型。我们在三个地区选了五类代表性任务：（1）农用地制图；（2）地块边界提取；（3）细粒度农业土地利用／地表覆盖制图；（4）稻田制图；（5）冬小麦制图。表 2 列出各任务的地理区域、数据划分（训练、验证、测试）、采集年份、卫星数据源、空间分辨率、光谱波段、时间长度（每个样本的观测次数）、影像数量、空间尺寸（像元数）。时间长度是输入序列大小，影像列是每个划分的样本总数，尺寸是输入图块的像元维度。数据空间分布见图 4。

#### 2.3.1. 农用地制图、地块边界提取与农业土地利用／地表覆盖制图

法国奥弗涅-罗讷-阿尔卑斯（ARA）大区的三项任务采用 EuroCrops 数据集（Schneider et al., 2023）生成标签。EuroCrops 包含欧盟 16 个国家具有地理参考的耕地多边形，以及各地区种植的具体作物类型。我们取得当地 2018 至 2020 年的作物分布，制作农用地范围和地块边界的标签，并选择 16 种农业土地利用／地表覆盖类型用于分类制图。2018、2019 和 2020 年的 Sentinel-2 数据分别用于训练、验证和测试。与预训练处理相似，将 10 m 和 20 m 的波段统一到 10 m，得到 10 个光谱波段。每项任务随机选取 2,327 幅 256×256 像元的影像。

农用地制图和地块边界提取使用每年前六个月最先可用的 32 景影像。农业土地利用／地表覆盖制图则每月选 4 景，构成 24 景的时间序列。这样既能明确验证模型处理变长输入的能力，也能纳入上一年的种植格局先验。用 ResNet50（He et al., 2016）提取先验信息，并与基础模型的输出特征拼接。为兼顾效率和特征丰富性，本任务的输入特意限制在 24 帧。这些实验检验该方法能否在较长时间尺度上有效开展高分辨率制图。

#### 2.3.2. 季风亚洲水稻制图

水稻制图参照 Fang et al. (2025) 的方法，比较并整合现有产品，从高置信度区域生成标签。从 2019 年前六个月选出 5 景 HLS30（协调化 Landsat 与 Sentinel-2）影像，优先选云覆盖率低的影像。水稻通常种植在多云地区，更多时间观测一般有帮助，因此补充了时间分辨率更高的 MODIS 数据。两类数据分辨率不同，均能用于水稻制图。这项任务检验方法绘制水稻分布图的效果，以及整合多源数据的收益。

研究在季风亚洲进行，训练、验证和测试均使用 2019 年数据。HLS30 和 MODIS 的分辨率分别为 30 m 和 250 m，各有 6 和 7 个波段，序列长度分别为 5 和 46。训练使用 3,039 幅影像，验证和测试各用 1,013 幅。HLS30 和 MODIS 影像的边长分别为 224 和 56 像元。

#### 2.3.3. 亚洲冬小麦制图

我们沿用 Li et al. 的方法，以 WorldCereal 产品（Van Tricht et al., 2023）制作亚洲冬小麦标签。按亚洲冬小麦生长周期，从 2020 年 8 月到 2021 年 6 月每月取一幅 MODIS 影像作为训练序列。训练、验证和测试均使用分辨率为 250 m、含 7 个光谱波段的 MODIS 数据，序列长度为 11。训练、验证和测试分别使用 2,711、636 和 569 幅影像，图块边长为 512 像元。

#### 2.3.4. 多源制图任务

为评估跨空间分辨率的泛化能力，我们构建了包括 Sentinel-2、Landsat 8/9 和 MODIS 的多源数据集，各数据源的时间配置不同。Sentinel-2 在农用地制图和地块边界提取中使用 32 次观测，在农业土地利用／地表覆盖制图中使用 24 次。Landsat 8/9 使用 12 帧，MODIS 使用 44 次观测。由此系统分析不同空间分辨率和时间密度下的表现。

数据集涵盖单源和多源组合，以考察跨空间分辨率泛化能力。我们比较只用 Sentinel-2、只用 Landsat、融合 Landsat 与 MODIS、融合 Landsat 与 Sentinel-2 的情形，直接观察时空属性如何影响各农业任务的制图精度，从而评估模型利用不同分辨率卫星系统的互补信息的能力。

#### 2.3.5. 验证

我们采用精确率（P）、召回率（R）、F1 分数（F1）和总体精度（OA）作验证指标。

$$
\begin{aligned}P&=\frac{TP}{TP+FP},\\R&=\frac{TP}{TP+FN},\\F1&=2\cdot\frac{P\cdot R}{P+R},\\OA&=\frac{TP+TN}{TP+FP+TN+FN}.\end{aligned}\tag{11}
$$

$TP$、$FP$、$TN$、$FN$ 分别为真阳性、假阳性、真阴性和假阴性样本数。

为全面评估 AgriFM，我们对比了三类方法。第一类是制图任务中常用的传统深度学习架构：（1）将时间观测视为额外输入通道的 CNN，即 VGG16 的变体（Simonyan and Zisserman, 2015）；（2）先用 VGG16 逐时刻提取空间特征，再用 LSTM 建模时间关系的 CNN-LSTM；（3）处理时空数据立方体（高度 × 宽度 × 时间 × 波段）的三维 CNN。所有基线使用相同的解码器结构和训练规程，控制其他因素以公平比较架构的时空表征能力。虽然有 ResNet50（He et al., 2016）等更先进的 CNN 变体，VGG16 的分层特征提取设计简单有效，可以均衡地代表 CNN 的能力。这让实验聚焦于 CNN 与基于 Transformer 的基础模型这两类基本架构的差异。

第二类是预训练时纳入时间信息的 ViT 基础模型。我们评估用 Landsat-8 数据的 SatMAE（Cong et al., 2022）和用 HLS30 数据训练的 Prithvi（Jakubik et al., 2023）。二者是当时对时序信息建模较充分的开源 RSFM，尽管支持的序列长度有限。我们还纳入了较近期发布的 Galileo（Tseng et al., 2025）与 SMARTIES（Sumbul et al., 2025）。这些比较显示，特征融合策略和层级表征会影响制图精度，对光谱与时间特征差异细微的作物尤其如此。

第三类是 PIS（An et al., 2024）和 GFM（Mendieta et al., 2023），两者均基于 Swin Transformer，缺少显式时间建模。两者的主干架构和预训练数据规模与我们的方法相似，因而便于识别时序预训练带来的增益。我们复用它们的部分 Swin Transformer 权重初始化 Video Swin Transformer，以相同架构进行比较。

#### 2.3.6. 实现细节

代码使用 Python 3.11 和 PyTorch 2.0。预训练学习率设为 1e-5。为保持稳定，前 5,000 次迭代将学习率从 1e-7 逐步升至 1e-5，随后逐步下降至 1e-6。预训练共 50 个 epoch，使用 10 块 L40 GPU，批大小为 80。移动平均系数设为 0.001。

下游任务采用同一个统一制图网络。学习率设为 6e-5，所有实验使用 4 块 L40 GPU，批大小为 16，训练 50 个 epoch。以验证集上表现最好的模型作为最终结果。

## 3. 农用地制图与地块边界提取

本实验用 Sentinel-2 时序影像评估 AgriFM 的耕地制图和地块边界提取能力。数据覆盖法国奥弗涅-罗讷-阿尔卑斯（ARA）大区，使用 2018 至 2020 年连续三年的 Sentinel-2 观测，将 10 个光谱波段统一到 10 m 分辨率，每年序列含 32 个时间步。数据集每年含 2,327 个带地理参考的图块（256×256 像元），按年份严格划分，2018 年用于训练，2019 年用于验证，2020 年用于测试。提取边界需要精确定位地块边缘，比耕地制图更依赖精细空间信息（d’Andrimont et al., 2023；Persello et al., 2023）。

表 3 和表 4 对比三类方法：（1）CNN、CNN-LSTM 和 3DCNN，代表传统深度学习方法；（2）基于 ViT 的 SatMAE、Prithvi、Galileo 和 SMARTIES，代表以时序数据预训练的主流遥感基础模型；（3）基于 Swin Transformer 的 PIS、GFM 和 AgriFM-scratch，用于考察分层特征提取的影响。PIS 和 GFM 均采用 Swin Transformer 主干，但没有使用时序数据。我们对它们部分参数做适应性重排以初始化 Video Swin Transformer，对比非时序预训练的效果。AgriFM-scratch 作为随机初始化的对照。“Positive”列给出农用地或边界这一正类的指标，“Average”还计入背景类。图 5 对比各方法的精确率、召回率及 F1，图 7 展示区域制图结果，绿色为耕地，红色为边界。

在农用地制图中（表 3），CNN 架构的基线表现较强。CNN-LSTM 显式融合时空特征，F1 达到 80.39%。3DCNN 虽使用三维卷积，F1 只有 77.93%。单纯加上三维卷积无法保证更好的时空建模，传统深度学习中处理时空数据的三维卷积可能不足以提取制图所需的信息。基于 ViT 的四种基础模型 F1 分别为 73.69%、75.73%、76.80% 和 74.76%，反映了架构的限制。16×16 图块嵌入造成无法恢复的空间细节损失，图 7 中的模糊边界很明显。理论上提高输入分辨率可缓解这一问题，但对时间序列来说计算代价过高，也会改变原有分辨率关系。PIS 和 GFM 虽未做时序预训练，F1 分别为 79.01% 和 81.06%，均超过 ViT 变体，说明层级特征很重要。AgriFM 以 83.09% 的 F1 领先，显示了 Video Swin 架构的优势和时序预训练的额外价值。

地块边界提取（表 4）进一步凸显各方法的差异。ViT 的表现明显下降，Prithvi 的 F1 为 53.45%，Galileo 为 62.51%，SatMAE 为 62.50%，SMARTIES 为 59.92%。这与图 6 中过于平滑的边缘一致，幅度较大的下采样难以处理亚像元边界变化。CNN-LSTM 相对稳健，F1 是 72.20%。PIS 和 GFM 的 F1 分别为 71.20% 和 72.38%，仍落后于 AgriFM 5.07 和 3.89 个百分点，主要因为缺少时序预训练。随机初始化的 AgriFM-scratch 的 F1 已达 72.13%，只比 AgriFM 低 4.14 个百分点，表明层级主干本身对空间变化较敏感，时序预训练进一步改善了结果。作者将 PIS 和 GFM 相对 Agri-scratch 的较弱表现归因于重排非时序预训练权重时的兼容性问题，认为这支持专门做时空预训练。

以上实验和分析得到三个主要结论：（1）ViT 幅度较大的下采样限制了需要精细空间输出的农业应用；（2）Video Swin Transformer 的层级设计结合时序预训练更有潜力；（3）AgriFM 将架构与预训练的改进结合，同时做到全局时空理解与像元级精度。

我们用训练好的 AgriFM 绘制法国 ARA 大区 2020 年的耕地及边界图，如图 7 所示。绿色为耕地，红色勾画耕地边界。

生成结果表明，AgriFM 能有效绘制耕地范围和边界。但在耕地分布较稀疏的区域，可能发生漏检。模型善于确定耕地内部的边界，而耕地外缘仍有不连续的问题。这是采用语义分割的局限，因为语义分割无法保证结果的连续性。

## 4. 农业土地利用／地表覆盖制图

本实验评估 AgriFM 在作物生长早期识别农业土地利用与地表覆盖类型的能力，这对提前开展农业管理很重要。采用与农用地制图相同的 Sentinel-2 数据（10 m，10 个光谱波段）和空间范围（法国 ARA 大区），使用 2018 至 2020 年数据，对前六个月生长期内的 16 个主要类别做分类。采用分层采样，每月选取 4 次观测，构成包含 24 次观测的时序，捕捉早期物候发展。每年 2,327 个图块，严格按时间隔离，2018 年训练，2019 年验证，2020 年测试。

表 5 用精确率、召回率、F1 和总体精度（OA）系统比较各方法。图 8 提供三个视角：柱状图对比 F1，雷达图展示各指标的平衡，折线图按训练样本频数由低到高比较各土地利用／地表覆盖类别的 F1。图 9 则展示代表性区域的空间制图对比。

AgriFM 的 F1 为 60.49%，总体精度为 77.38%，优势明显。架构相似的方法也明显优于其他方案，其中 PIS、GFM 和 AgriFM-scratch 的 F1 分别为 54.51%、57.75% 和 54.82%。CNN／ViT 与 AgriFM 的 F1 差距达 13 至 15 个百分点，比农用地制图更大，显示农业土地利用／地表覆盖制图更具挑战，需要精确协调时空特征。有三项观察：（1）CNN 变体（最佳 CNN-LSTM，F1 为 44.29%）善于融合空间特征，但时间建模能力有限；（2）ViT 方法（最佳 SMARTIES，F1 为 47.65%）用全局注意力建模时间关系，但损失了空间细节；（3）AgriFM 通过多源时序建模和预训练，兼顾了两种能力。

图 8(c) 展示不同方法处理类别不平衡时的表现。ViT 能捕捉全局时间上下文，在低频类别（左侧）更有优势。CNN 在高频类别（右侧）优于 ViT，这些类别的局部空间特征更有辨识度。AgriFM 在各频次类别上都保持相当稳定的表现，低频类别的 F1 相比其他较弱方法有明显改善。

图 9 的空间结果呈现三种特点：（1）CNN 变体保留了地块边界，但存在错分；（2）ViT 区分类别的能力更强，但边界模糊，且会漏掉小地块；（3）AgriFM 同时实现准确识别和清晰的边界提取。这些结果表明，分层时序建模可同时改善分类准确率和空间精度。

上述分析得出三点结论。第一，农业土地利用／地表覆盖制图对时空特征提取之间的平衡要求较高，仅在单方面占优势的传统架构难以满足。第二，多源时序预训练能有效缓解类别不平衡问题。第三，AgriFM 的统一设计在不同场景下都取得最佳表现，为精准农业提供了一种新方法。这些观察可为农业遥感模型开发提供理论和实践参考。

我们也用训练好的 AgriFM 绘制法国 ARA 大区 2020 年的农业土地利用／地表覆盖图（图 10）。模型利用上半年的卫星数据，绘制各年上半年作物的分布。所得地图能反映当年的实际种植情况。图中同一区域内作物种类丰富，模型仍能区分不同的土地利用／地表覆盖类型。

## 5. 季风亚洲水稻制图

本实验检验 AgriFM 利用时序卫星数据绘制亚洲稻田的能力。我们使用 2019 年覆盖季风亚洲水稻种植带的协调化 Landsat 与 Sentinel（HLS30）影像，空间分辨率为 30 m，有 6 个光谱波段和 5 个时间步。通过现有产品的一致性确定高置信度水稻地块，抽取 3,039 个训练样本、1,013 个验证样本和 1,013 个测试样本。输入序列覆盖关键水稻生长期（1 至 6 月）。

表 6 对比用 HLS30 数据开展季风亚洲水稻制图的模型。各模型测试条件相同。图 11 展示部分代表性结果。

基于 Swin 的方法始终优于其他架构，PIS 的 F1 为 86.49%，GFM 为 86.31%，超过 CNN 变体（最佳为 CNN，85.85%）和 ViT 模型（最佳为 Galileo，84.79%），体现出层级特征提取对水稻制图的优势。随机初始化的 Swin-scratch 也有较强表现，F1 为 85.25%，说明 Swin 架构本身适合建模农业格局。

AgriFM 的水稻制图 F1 为 86.97%，总体表现最佳，超过 PIS 和 GFM 等领先的 Swin 模型。该提升可归因于 AgriFM 有效利用多源时序数据，并凭借同步时空下采样改善复杂物候模式的表征。其精确率为 84.03%，同时保持 90.12% 的高召回率，在减少误检和识别真实稻田之间取得更好平衡。各项平均指标也占优势，精确率 89.93%、召回率 91.54%、F1 为 90.67%、总体精度为 92.14%，体现了在不同水稻产区的稳健性和泛化能力。与仅依靠架构优势的 AgriFM-scratch 相比，预训练版的表现显示，使用地表覆盖比例监督并进行预训练可以使制图结果更可靠。结果表明，AgriFM 有望作为通用基础模型，支持复杂环境下的大范围精细农业监测。

## 6. 亚洲冬小麦制图

本实验验证 AgriFM 在亚洲冬小麦制图中的表现。我们处理 MODIS 月合成影像（250 m 和 500 m，7 个光谱波段），覆盖从播种前（2020 年 8 月）到收割（2021 年 6 月）的 11 个关键生长阶段。数据集包括 2,711 个训练图块、636 个验证图块及 569 个测试图块，均为 512×512 像元。样本按地理位置分层，代表从华北平原到中亚草原的不同农业气候区。

表 7 给出使用低分辨率卫星数据在亚洲绘制冬小麦分布的综合评估，图 12 展示部分代表性结果。论文正文报告，AgriFM 的冬小麦 F1 为 75.40%，总体精度为 97.11%，明显超过 Prithvi（F1 为 66.61%，总体精度为 95.96%）和 SatMAE（F1 为 67.17%，总体精度为 96.23%）。

对比表明，基于 Swin 的方法持续位居前列。PIS（F1 为 74.47%）、GFM（74.33%）和 Swin-scratch（74.23%）已超过所有 CNN 和 ViT 变体。相比 ViT 的 4 至 8 个百分点优势，凸显了层级特征提取对低分辨率输入的重要性。值得注意的是，标准 CNN 的 F1 为 70.17%，高于更复杂的 3DCNN（67.69%）和 CNN-LSTM（68.27%），说明对于这项具体任务，简单的空间特征提取器可能比复杂时空架构更有效。

AgriFM 的表现来自两个相互补充的因素。一是面向 MODIS 的预训练捕捉了冬小麦识别所需的独特物候，其他模型缺少这一优势。二是多源架构能从低分辨率数据中有效提取特征，更好地识别真实小麦种植区。冬小麦各生长阶段差异明显，在 MODIS 数据中形成可识别的时序特征，因此两种因素的结合尤其有用。

此外，冬小麦的物候特征明显，相对容易与其他作物区分，但各方法之间的表现差距比水稻制图（表 6）更大。论文报告，AgriFM 的 F1 比 ViT 模型高 4.4 个百分点，比 CNN 高 5.68 个百分点，体现了其利用粗分辨率数据中细微时序线索的能力。

## 7. 讨论

### 7.1. 不同微调样本数量下基础模型的数据效率

为全面评估各基础模型的数据效率，我们在五项农业制图任务中逐步降低训练数据比例，从 100% 减至 5%，考察模型面对有限标注样本时的稳健性和泛化能力。标注不足在实际农业应用中很常见。实验遵循标准微调流程，用不同数量的监督数据把在大规模数据集上预训练的模型适配到下游任务（Marsocci et al., 2025）。表 8 给出各数据比例与各任务的详细对比。图 13 以前五个子图给出各任务的表现趋势，最后一个子图给出所有任务的平均表现。

在几乎所有任务和训练比例下，AgriFM 一直表现更好，说明它能够应对数据稀缺的情形。农用地制图和地块边界提取中，AgriFM 在各数据比例下始终明显领先，比次优方法高 2 至 5 个百分点。这说明即使可用微调样本很少，AgriFM 学到的表征仍特别适合这些基础农业制图任务。

复杂的农业土地利用／地表覆盖制图呈现不同模式。训练数据减少时，所有模型的表现都迅速下滑。AgriFM 在这项较难的任务上仍然最好，但各模型的大幅下降表明，复杂的细粒度分类需要大量标注数据以维持令人满意的性能。这是当前基础模型的一项局限，也说明细分类别任务仍需充足的训练样本。

对于水稻和冬小麦等特定作物制图任务，AgriFM 在完整数据下表现最佳，在低数据量时优势尤为明显。训练数据减至 20% 或更少时，它与其他基础模型的差距明显扩大，表明预训练能够捕捉作物特有的物候模式，即便微调样本很少也能有效迁移。这在难以收集大量特定作物标注或收集成本较高的应用中尤其有用。

综合实验验证了 AgriFM 在不同农业制图任务中的数据效率和稳健性。持续领先的结果，尤其在少数据场景下，说明模型在预训练中学得的表征更易迁移，只需较少监督数据即可适配下游任务。AgriFM 可用于标注有限的农业监测，同时，复杂细粒度分类仍面临挑战。

### 7.2. AgriFM 关键组件的消融研究

为系统评估各组件对 AgriFM 的贡献，我们从预训练策略和架构两方面开展消融，分别量化四个预训练要素的作用：（1）用于处理地表覆盖标签噪声的均值教师框架；（2）以地表覆盖比例监督预训练；（3）整合 MODIS、Landsat 和 Sentinel-2 多源数据；（4）在 3 至 32 帧之间采用可变长度时序采样。我们还考察同步时间下采样在兼顾计算效率和性能方面的效果。在多源消融中，停用多源训练时分别用各数据源预训练三个独立模型，再按下游任务的输入来源选择对应模型微调。在时序消融中，停用变长采样时采用视频基础模型常用的固定 16 帧输入。

表 9 展示逐项加入组件后的改进情况。以没有均值教师和地表覆盖监督的基线（第一行）为起点，加入地表覆盖监督会让一些任务改善，也会使另一些任务的表现略降。这表明地表覆盖监督虽能提供语义信息，但缺少适当的正则化时，效果会受到标签噪声限制。多源数据在大多数任务中持续带来提升，农用地制图和边界提取受益尤其明显。均值教师是一个重要组件，与其他组件结合后，可显著提升全部任务的表现。包含全部组件的 AgriFM 总体表现最好，特别是冬小麦制图（F1 为 76.65%）和边界提取（76.27%）改善明显，体现了各项设计的互补效果。

表 10 对比了同步时间下采样与无时间下采样基线的性能和计算开销。指标包括总训练时长 time（小时）、每批显存 Mem/b（GB，斜线后为批大小），以及以 GFLOPs 计的浮点运算量。无下采样版本在农用地制图中略好（83.53% 对 83.09%），在农业土地利用／地表覆盖制图中则明显较差（57.58% 对 60.49%）。同步下采样在各任务中可缩短约 40% 至 45% 的训练时间，减少 15% 至 33% 的显存消耗和 60% 至 70% 的浮点运算量。这对计算资源往往有限的大规模农业监测尤其有用。

这些消融表明，各组件都对整体效果有贡献，完整配置在性能和效率之间取得最佳平衡。同步时间下采样尤其重要，使模型能够高效处理较长的时间序列，并在多种农业制图任务中保持竞争力。

### 7.3. 跨时序与跨数据源的泛化分析

我们检验了 AgriFM 在不同时间维度和不同空间分辨率的数据源之间的泛化能力。实验考察模型适应多种输入配置的能力，其中包括不同序列长度，以及不同空间分辨率的卫星数据源。跨时序实验评估模型在不同时间上下文中的稳定性，跨空间分辨率实验评估它能否借助多分辨率卫星数据改善农业制图。

时序泛化分析覆盖 4 至 24 帧的输入。表 11 和图 14 显示，AgriFM 在全部时序配置下均超过其他基础模型。多数模型在缩短序列时性能下降，AgriFM 使用 12 帧时仍达到 59.00% mF1，相比 24 帧仅下降 1.49 个百分点。时序稳健性来自同步时空下采样，使不同长度的序列都能得到有效特征。

表 12 展示跨数据源泛化。10 m 的 Sentinel-2 作为高分辨率基线，由于时空分辨率较高，在多数任务中有最佳的单源表现。论文指出，这些数据的时间覆盖限于 2017 年之后。30 m Landsat 8/9 的 12 帧逐月数据表现始终低于 Sentinel-2，在复杂的农业土地利用／地表覆盖制图中差距尤其明显（33.59% 对 60.49% mF1）。

全年包含 44 帧的 MODIS 可提供互补信息。耕地制图中，Landsat 与 MODIS 组合（83.14% F1）超过单用 Sentinel-2（83.09% F1），其他任务中也观察到类似改善。这表明 MODIS 的密集时间采样提供了有价值的物候信息，可弥补较粗的空间分辨率。融合 Sentinel-2 和 Landsat 后，农用地制图的 F1 从 83.09% 升至 85.61%，地块边界提取从 76.27% 升至 78.39%，说明两种传感器的互补特性有助于空间特征提取。

不过在更复杂的农业土地利用／地表覆盖制图中，多源融合的收益有限。单用 Sentinel-2 的 mF1 是 60.49%，加入 Landsat 后仅升至 60.57%。这表明 Landsat 提供的额外信息有限，对细粒度分类影响很小。多源融合总体上有利于农业制图，具体收益因任务而异。复杂分类仍需要 Sentinel-2 等高质量数据源提供的特征。

实验表明，AgriFM 具备较强的跨时序和跨数据源泛化能力，可以有效利用不同时间序列及多分辨率卫星数据，改善多种任务和输入配置下的农业制图效果。

### 7.4. 局限与未来方向

尽管 AgriFM 在多项农业制图任务中表现较强，仍有一些局限值得进一步研究。这里主要讨论预训练的数据对齐策略，以及模型能否推广到当前应用范围之外。

**数据对齐策略。** 我们使用非配对多源学习。常规做法要求不同卫星传感器的数据在空间上对齐。本方法以地表覆盖比例作为语义监督，使空间分辨率和传感器特性不同的数据在特征空间中对齐。地表覆盖比例提供一致的学习目标，不依赖单一传感器的几何属性，模型因而能学习对各数据源特性具有稳健性的表征。

非配对策略已能学得可迁移的表征，未来可研究配对的多源数据能否提供补充。若能构建严格对齐、带有地表覆盖监督的数据集，就可更直接比较不同对齐策略，并进一步了解传感器之间的关系。这有助于研究在基础模型开发中整合异构遥感数据的适当策略。

**解码器的通用性。** 当前解码器可统一处理多种制图任务，但仍需按任务微调，且未必能有效推广到稠密空间预测以外的问题，例如站点回归、点位预测或其他偏离逐像元制图的非空间学习目标。原因是解码器面向农业土地监测的具体挑战而设计，输出始终是从卫星影像序列生成的空间地图。

未来可用多任务学习框架开发不依赖具体任务的解码器，同时支持不同农业监测目标。还可研究能按任务要求调整结构的动态解码器，加入提示机制或任务条件机制以增加灵活性。另一方向是在保持当前架构效率的同时，将解码器从传统分类扩展到基于回归的农业监测，如产量预测或生物物理参数估计。

**遥感基础模型的空间泛化。** 相比现代卫星系统的全球覆盖，预训练数据的地理范围仍有限。如何优化预训练以提高跨区域迁移能力，需要深入研究。与可把数据视作独立样本的其他领域不同，遥感观测具有内在空间依赖性，且受限于地球表面。由此产生一个问题：预训练中纳入特定地理区域，能否系统提升同一区域的下游表现？

构建真正全球覆盖的基础模型，既有前所未有的机会，也面临不少挑战。构建全面覆盖全球的时序数据集需要大量存储和算力，但可能带来显著收益。例如，整合现有全球产品和语言模型等多模态数据源，有望实现稳健的零样本泛化。语言模型规模定律提示，扩大数据覆盖和模型容量可能系统性地提升性能。不过，地理数据特有的空间约束也可能带来不同的扩展规律，有待专门研究。

## 8. 结论

本文首先验证了作物制图需要同步进行分层时空特征提取。由此改进 Video Swin Transformer，将时间下采样与空间下采样同步。以此为基础提出 AgriFM，一种针对农业作物制图进行时空建模的多源时序遥感基础模型。它整合 MODIS、Landsat-8/9 和 Sentinel-2 等卫星数据，采用地表覆盖产品做有监督预训练。它解决了现有 RSFM 的一些局限，纳入多分辨率数据、覆盖完整作物生长周期、充分使用地理信息，并为农用地制图、地块边界提取、冬小麦和水稻制图等多种任务提供统一框架。多项作物制图任务中的领先表现验证了 AgriFM 的有效性和适应性，显示其有潜力直接用于更精确、高效的深度学习作物制图。

这一方法既有直接应用价值，也有进一步发展的潜力。人口增长和气候变化使粮食安全成为紧迫问题，高效作物制图是其中的重要环节，卫星遥感发挥着关键作用。现有方法面临的挑战使 AgriFM 这类更高效、更精确的模型有了用武之地。AgriFM 弥补了当前遥感基础模型的部分局限，为不同任务提供统一框架，为未来作物制图的发展及全球粮食安全工作提供支持。

在农业应用之外，可进一步评估模型对其他对地观测任务的泛化。许多地理空间应用也需要同时处理时空数据，因此这一基础模型可望作为通用主干。但仍需要按任务调整，尤其要调整解码器。例如，估算叶面积指数（LAI）、植被覆盖度（FVC）等植被参数时，解码器需输出对应各时点的估计值。虽然 Swin Transformer 在作物制图中优于其他架构，任务之间的表现差异很大。在一些影像分类或回归任务中，ViT 仍可能凭借全局表征能力占优。

结果证实预训练能显著提升性能，对复杂任务尤其有用，架构是否适合任务也同样重要。就农业制图而言，可优先考虑 Video Swin Transformer，再通过领域专用预训练进一步提升。先选择合适架构，再进行针对性预训练，比单独依赖其中一项更有效。

当前预训练主要采用掩码图像建模和对比学习，而地表覆盖监督具有自身优势。已有研究表明，预训练能受益于遥感领域特有的知识。地表覆盖作为基本地理先验，可提供丰富的语义信息。其他对地观测产品，例如生物量和土壤水分，理论上也可作为预训练监督，但其效果需要系统评估。

## CRediT 作者贡献声明

- **Wenyuan Li**：写作审阅与编辑、初稿撰写、可视化、验证、软件、资源、方法学、形式分析、数据整理、研究构想。
- **Shunlin Liang**：写作审阅与编辑、研究指导、经费获取。
- **Keyan Chen**：写作审阅与编辑、验证、方法学。
- **Yongzhe Chen**：写作审阅与编辑、验证。
- **Han Ma**：写作审阅与编辑、验证。
- **Jianglei Xu**：写作审阅与编辑、验证。
- **Yichuan Ma**：写作审阅与编辑、验证。
- **Yuxiang Zhang**：验证、写作审阅与编辑。
- **Shikang Guan**：写作审阅与编辑、验证。
- **Husheng Fang**：验证、方法学。
- **Zhenwei Shi**：写作审阅与编辑、验证。

## 写作中使用 AI 及 AI 辅助技术的声明

撰写本文期间，作者使用 ChatGPT 和 QuillBot（https://quillbot.com/）润色语言。

## 利益冲突声明

作者声明，没有可能被认为会影响本文研究的已知财务利益冲突或个人关系。

## 致谢

本文的研究在赛马会定量遥感 STEM 实验室开展。该实验室由香港赛马会慈善信托基金资助。

计算使用香港大学资讯科技服务处提供的科研计算设施。

作者诚挚感谢三位匿名审稿人投入的时间、提出的见解和建设性建议。这些意见显著改善了论文的质量和表述清晰度。

## 数据可用性

代码和模型可通过香港大学赛马会定量遥感 STEM 实验室网站（https://glass.hku.hk）及 https://github.com/flyakon/AgriFM 获取。

## 参考文献

An, X., He, W., Zou, J., Yang, G., Zhang, H., 2024. Pretrain a remote sensing foundation model by promoting intra-instance similarity. IEEE Trans. Geosci. Remote Sens. 62, 1–15.

Ashourloo, D., Nematollahi, H., Huete, A., Aghighi, H., Azadbakht, M., Shahrabi, H.S., Goodarzdashti, S., 2022. A new phenology-based method for mapping wheat and barley using time-series of sentinel-2 images. Remote Sens. Environ. 280, 113206.

Barriere, V., Claverie, M., Schneider, M., Lemoine, G., d’Andrimont, R., 2024. Boosting crop classification by hierarchically fusing satellite, rotational, and contextual data. Remote Sens. Environ. 305, 114110.

Breiman, L., 2001. Random forests. Mach. Learn. 45, 5–32.

Cao, H., Wang, Y., Chen, J., Jiang, D., Zhang, X., Tian, Q., Wang, M., 2022. Swin-Unet: Unet-like pure transformer for medical image segmentation. In: European Conference on Computer Vision. Springer, pp. 205–218.

Chen, K., Liu, C., Chen, B., Li, W., Zou, Z., Shi, Z., 2025a. DynamicVis: an efficient and general visual foundation model for remote sensing image understanding. arXiv:2503.16426.

Chen, K., Liu, C., Chen, H., Zhang, H., Li, W., Zou, Z., Shi, Z., 2024. RSPrompter: learning to prompt for remote sensing instance segmentation based on visual foundation model. IEEE Trans. Geosci. Remote Sens. 62, 1–17. https://doi.org/10.1109/TGRS.2024.3356074

Chen, L.-C., Papandreou, G., Kokkinos, I., Murphy, K., Yuille, A.L., 2017. DeepLab: semantic image segmentation with deep convolutional nets, atrous convolution, and fully connected CRFs. IEEE Trans. Pattern Anal. Mach. Intell. 40 (4), 834–848.

Chen, T., Kornblith, S., Norouzi, M., Hinton, G., 2020. A simple framework for contrastive learning of visual representations. In: International Conference on Machine Learning. PMLR, pp. 1597–1607.

Chen, Y., Liang, S., Li, W., Fang, H., Ma, H., Xu, J., Ma, Y., Guan, S., Zhang, F., 2025b. The first algorithm for mapping high-resolution cropland inundation status throughout the growing season using swot karin data. Available at SSRN 5090896. https://doi.org/10.2139/ssrn.5090896

Claverie, M., Ju, J., Masek, J.G., Dungan, J.L., Vermote, E.F., Roger, J.-C., Skakun, S.V., Justice, C., 2018. The harmonized landsat and sentinel-2 surface reflectance data set. Remote Sens. Environ. 219, 145–161.

Cong, Y., Khanna, S., Meng, C., Liu, P., Rozi, E., He, Y., Burke, M., Lobell, D., Ermon, S., 2022. SatMAE: pre-training transformers for temporal and multi-spectral satellite imagery. Adv. Neural Inf. Process. Syst. 35, 197–211.

d’Andrimont, R., Claverie, M., Kempeneers, P., Muraro, D., Yordanov, M., Peressutti, D., Batič, M., Waldner, F., 2023. AI4Boundaries: an open AI-ready dataset to map field boundaries with sentinel-2 and aerial photography. Earth Syst. Sci. Data 15 (1), 317–329.

Deng, J., Dong, W., Socher, R., Li, L.-J., Li, K., Fei-Fei, L., 2009. ImageNet: a large-scale hierarchical image database. In: 2009 IEEE Conference on Computer Vision and Pattern Recognition. Ieee, pp. 248–255.

Dong, J., Fu, Y., Wang, J., Tian, H., Fu, S., Niu, Z., Han, W., Zheng, Y., Huang, J., Yuan, W., 2020. Early-season mapping of winter wheat in China based on landsat and sentinel images. Earth Syst. Sci. Data 12 (4), 3081–3095.

Dosovitskiy, A., Beyer, L., Kolesnikov, A., Weissenborn, D., Zhai, X., Unterthiner, T., Dehghani, M., Minderer, M., Heigold, G., Gelly, S., Uszkoreit, J., Houlsby, N., 2021. An image is worth 16x16 words: transformers for image recognition at scale. arXiv:2010.11929.

Fang, H., Liang, S., Chen, Y., Ma, H., Li, W., He, T., Tian, F., Zhang, F., 2024. A comprehensive review of rice mapping from satellite data: algorithms, product characteristics and consistency assessment. Sci. Remote Sens. 100172. https://doi.org/10.1016/j.srs.2024.100172

Fang, H., Liang, S., Li, W., Chen, Y., Ma, H., Xu, J., Ma, Y., He, T., Tian, F., Zhang, F., et al., 2025. Generating an annual 30m rice cover product for monsoon Asia (2018-2023) using harmonized landsat and sentinel-2 data and the nasa-ibm geospatial foundation model. Available at SSRN 5138538. https://doi.org/10.2139/ssrn.5138538

Feng, Y., Jiang, J., Tang, M., Jin, R., Gao, Y., Rethinking supervised pre-training for better downstream transferring, arXiv preprint arXiv:2110.06014, 2021.

Gallo, I., Ranghetti, L., Landro, N., La Grassa, R., Boschetti, M., 2023. In-season and dynamic crop mapping using 3D convolution neural networks and sentinel-2 time series. ISPRS J. Photogramm. Remote Sens. 195, 335–352.

Hara, K., Kataoka, H., Satoh, Y., 2018. Can spatiotemporal 3D CNNs retrace the history of 2D CNNs and imagenet? In: Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition, pp. 6546–6555.

He, K., Fan, H., Wu, Y., Xie, S., Girshick, R., 2020. Momentum contrast for unsupervised visual representation learning. In: Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, pp. 9729–9738.

He, K., Zhang, X., Ren, S., Sun, J., 2016. Deep residual learning for image recognition. In: Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition, pp. 770–778.

Hearst, M.A., Dumais, S.T., Osuna, E., Platt, J., Scholkopf, B., 1998. Support vector machines. IEEE Intell. Syst. Appl. 13 (4), 18–28.

Hondru, V., Croitoru, F.A., Minaee, S., Ionescu, R.T., Sebe, N., 2025. Masked image modeling: a survey. Int. J. Comput. Vis. 1–47.

Huang, H., Lin, L., Tong, R., Hu, H., Zhang, Q., Iwamoto, Y., Han, X., Chen, Y.-W., Wu, J., 2020. Unet 3+: a full-scale connected Unet for medical image segmentation. In: ICASSP 2020-2020 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP). IEEE, pp. 1055–1059.

Jakubik, J., Roy, S., Phillips, C.E., Fraccaro, P., Godwin, D., Zadrozny, B., Szwarcman, D., Gomes, C., Nyirjesy, G., Edwards, B., Kimura, D., Simumba, N., Chu, L., Mukkavilli, S.K., Lambhate, D., Das, K., Bangalore, R., Oliveira, D., Muszynski, M., Ankur, K., Ramasubramanian, M., Gurung, I., Khallaghi, S., Li, H.S., Cecil, M., Ahmadi, M., Kordi, F., Alemohammad, H., Maskey, M., Ganti, R., Weldemariam, K., Ramachandran, R., 2023. Foundation models for generalist geospatial artificial intelligence. arXiv:2310.18660.

Jiang, B., Han, J., Liang, H., Liang, S., Yin, X., Peng, J., He, T., Ma, Y., 2023. The Hi-GLASS all-wave daily net radiation product: algorithm and product validation. Sci. Remote Sens. 7, 100080.

Li, W., Chen, K., Chen, H., Shi, Z., 2021. Geographical knowledge-driven representation learning for remote sensing images. IEEE Trans. Geosci. Remote Sens. 60, 1–16.

Li, W., Chen, K., Shi, Z., 2022. Geographical supervision correction for remote sensing representation learning. IEEE Trans. Geosci. Remote Sens. 60, 1–20.

Li, W., Liang, S., Chen, Y., Ma, H., Xu, J., Chen, Z., Fang, H., Zhang, F., Asiawheat: the first asian 250-M annual fractional wheat cover time series (2001–2023) using convolutional neural networks and transformer models. Available at SSRN 5029097; https://doi.org/10.2139/ssrn.5029097

Li, W., Liu, Z., Chen, K., Chen, H., Liang, S., Zou, Z., Shi, Z., 2024. DeepPhysiNet: bridging deep learning and atmospheric physics for accurate and continuous weather modeling. arXiv:2401.04125.

Liang, S., Chen, Y., Liu, J., Ma, H., Li, W., Sucharitakul, P., Luo, N., Chen, Z., Fang, H., Zhang, F., et al., 2024. Mapping paddy rice cropping intensity and calendar in monsoon Asia at 20 m resolution between 2018 and 2021 from multi-source satellite data using a sample-free algorithm. Available at SSRN 4948283. https://doi.org/10.2139/ssrn.4948283

Liang, S., Cheng, J., Jia, K., Jiang, B., Liu, Q., Xiao, Z., Yao, Y., Yuan, W., Zhang, X., Zhao, X., et al., 2021. The global land surface satellite (GLASS) product suite. Bull. Am. Meteorol. Soc. 102 (2), E323–E337.

Liu, Z., Lin, Y., Cao, Y., Hu, H., Wei, Y., Zhang, Z., Lin, S., Guo, B., 2021. Swin transformer: hierarchical vision transformer using shifted windows. In: Proceedings of the IEEE/CVF International Conference on Computer Vision, pp. 10012–10022.

Liu, Z., Ning, J., Cao, Y., Wei, Y., Zhang, Z., Lin, S., Hu, H., 2022. Video swin transformer. In: Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, pp. 3202–3211.

Lu, S., Guo, J., Zimmer-Dauphinee, J., Nieusma, J.M., Wang, X., VanValkenburgh, P., Wernke, S.A., Huo, Y., AI foundation models in remote sensing: a survey. CoRR 2024;abs/2408.03464. URL: https://doi.org/10.48550/arXiv.2408.03464

Ma, H., Wang, Q., Li, W., Chen, Y., Xu, J., Ma, Y., Huang, J., Liang, S., 2025. The first gap-free 20 m 5-day LAI/FAPAR products over China (2018–2023) from integrated landsat-8/9 and sentinel-2 analysis ready data. Remote Sens. Environ. 331, 115048.

Marsocci, V., Jia, Y., Le Bellier, G., Kerekes, D., Zeng, L., Hafner, S., Gerard, S., Brune, E., Yadav, R., Shibli, A., Fang, H., Ban, Y., Vergauwen, M., Audebert, N., Nascetti, A., 2025. PANGAEA: a global and inclusive benchmark for geospatial foundation models. arXiv:2412.04204.

Mendieta, M., Han, B., Shi, X., Zhu, Y., Chen, C., 2023. Towards geospatial foundation models via continual pretraining. In: Proceedings of the IEEE/CVF International Conference on Computer Vision, pp. 16806–16816.

Miller, L., Pelletier, C., Webb, G.I., 2024. Deep learning for satellite image time-series analysis: a review. IEEE Geosci. Remote Sens. Mag. 12 (3), 81–124.

Persello, C., Grift, J., Fan, X., Paris, C., Hänsch, R., Koeva, M., Nelson, A., 2023. AI4SmallFarms: a dataset for crop field delineation in southeast asian smallholder farms. IEEE Geosci. Remote Sens. Lett. 20, 1–5.

Qin, X., Guo, H., Su, X., Zhao, Z., Wang, D., Zhang, L., 2025. Spatiotemporal masked pre-training for advancing crop mapping on satellite image time series with limited labels. Int. J. Appl. Earth Obs. Geoinf. 137, 104426.

Qiu, B., Hu, X., Chen, C., Tang, Z., Yang, P., Zhu, X., Yan, C., Jian, Z., 2022. Maps of cropping patterns in China during 2015–2021. Sci. Data 9 (1), 479.

Qiu, B., Luo, Y., Tang, Z., Chen, C., Lu, D., Huang, H., Chen, Y., Chen, N., Xu, W., 2017. Winter wheat mapping combining variations before and after estimated heading dates. ISPRS J. Photogramm. Remote Sens. 123, 35–46.

Reed, C.J., Gupta, R., Li, S., Brockman, S., Funk, C., Clipp, B., Keutzer, K., Candido, S., Uyttendaele, M., Darrell, T., 2023. Scale-MAE: a scale-aware masked autoencoder for multiscale geospatial representation learning. In: Proceedings of the IEEE/CVF International Conference on Computer Vision, pp. 4088–4099.

Rußwurm, M., Courty, N., Emonet, R., Lefèvre, S., Tuia, D., Tavenard, R., 2023. End-to-end learned early classification of time series for in-season crop type mapping. ISPRS J. Photogramm. Remote Sens. 196, 445–456.

Schneider, M., Schelte, T., Schmitz, F., Körner, M., 2023. EuroCrops: the largest harmonized open crop dataset across the European union. Sci. Data 10 (1), 612.

Simonyan, K., Zisserman, A., 2015. Very deep convolutional networks for large-scale image recognition. arXiv:1409.1556.

Singh, B.K., Delgado-Baquerizo, M., Egidi, E., Guirado, E., Leach, J.E., Liu, H., Trivedi, P., 2023. Climate change impacts on plant pathogens, food security and paths forward. Nat. Rev. Microbiol. 21 (10), 640–656.

Sumbul, G., Xu, C., Dalsasso, E., Tuia, D., 2025. Smarties: spectrum-aware multi-sensor auto-encoder for remote sensing images. arXiv:2506.19585, https://arxiv.org/abs/2506.19585.

Tan, C., Cao, Q., Li, Y., Zhang, J., Yang, X., Zhao, H., Wu, Z., Liu, Z., Yang, H., Wu, N., Tang, T., Ye, X., Chai, L., Liu, N., Li, C., Mu, L., Liu, T., Mai, G., 2023. On the promises and challenges of multimodal foundation models for geographical, environmental, agricultural, and urban planning applications. arXiv:2312.17016, https: //arxiv.org/abs/2312.17016..

Tarvainen, A., Valpola, H., 2017. Mean teachers are better role models: weight-averaged consistency targets improve semi-supervised deep learning results. Adv. Neural Inf. Process. Syst. 30.

Tseng, G., Fuller, A., Reil, M., Herzog, H., Beukema, P., Bastani, F., Green, J.R., Shelhamer, E., Kerner, H., Rolnick, D., 2025. Galileo: learning global & local features of many remote sensing modalities. arXiv:2502.09356, https://arxiv.org/abs/2502.09356.

Turkoglu, M.O., D’Aronco, S., Perich, G., Liebisch, F., Streit, C., Schindler, K., Wegner, J.D., 2021. Crop mapping from image time series: deep learning with multi-scale label hierarchies. Remote Sens. Environ. 264, 112603.

Van Tricht, K., Degerickx, J., Gilliams, S., Zanaga, D., Battude, M., Grosu, A., Brombacher, J., Lesiv, M., Bayas, J.C.L., Karanam, S., et al., 2023. WorldCereal: a dynamic open-source system for global-scale, seasonal, and reproducible crop and irrigation mapping. Earth Syst. Sci. Data 15 (12), 5491–5515.

Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A.N., Kaiser, Ł., Polosukhin, I., 2017. Attention is all you need. Adv. Neural Inf. Process. Syst. 30.

Waldner, F., Diakogiannis, F.I., 2020. Deep learning on edge: extracting field boundaries from satellite images with a convolutional neural network. Remote Sens. Environ. 245, 111741.

Wang, Y., Albrecht, C.M., Zhu, X.X., 2024. Multilabel-guided soft contrastive learning for efficient earth observation pretraining. IEEE Trans. Geosci. Remote Sens. 62, 1–16.

Wheeler, T., Von Braun, J., 2013. Climate change impacts on global food security. Science 341 (6145), 508–513.

Xuan, F., Dong, Y., Li, J., Li, X., Su, W., Huang, X., Huang, J., Xie, Z., Li, Z., Liu, H., et al., 2023. Mapping crop type in northeast China during 2013–2021 using automatic sampling and tile-based image classification. Int. J. Appl. Earth Obs. Geoinf. 117, 103178.

Yang, G., Li, X., Liu, P., Yao, X., Zhu, Y., Cao, W., Cheng, T., 2023. Automated in-season mapping of winter wheat in China with training data generation and model transfer. ISPRS J. Photogramm. Remote Sens. 202, 422–438.

Yin, H., Brandão Jr, A., Buchner, J., Helmers, D., Iuliano, B.G., Kimambo, N.E., Lewińska, K.E., Razenkova, E., Rizayeva, A., Rogova, N., et al., 2020. Monitoring cropland abandonment with landsat time series. Remote Sens. Environ. 246, 111873.

Yu, Y., Si, X., Hu, C., Zhang, J., 2019. A review of recurrent neural networks: LSTM cells and network architectures. Neural Comput. 31 (7), 1235–1270.

Yuan, Q., Shen, H., Li, T., Li, Z., Li, S., Jiang, Y., Xu, H., Tan, W., Yang, Q., Wang, J., et al., 2020. Deep learning in environmental remote sensing: achievements and challenges. Remote Sens. Environ. 241, 111716.

Zhang, J., Huang, J., Jin, S., Lu, S., 2024a. Vision-language models for vision tasks: a survey. IEEE Trans. Pattern Anal. Mach. Intell. 46 (8), 5625–5644. https://doi.org/10.1109/TPAMI.2024.3369699

Zhang, M., Yang, B., Hu, X., Gong, J., Zhang, Z., 2024b. Foundation model for generalist remote sensing intelligence: potentials and prospects. Sci. Bull. 69 (23), 3652–3656.

Zhang, X., Zhao, T., Xu, H., Liu, W., Wang, J., Chen, X., Liu, L., 2024c. GLC_FCS30D: the first global 30 m land-cover dynamics monitoring product with a fine classification system for the period from 1985 to 2022 generated using dense-time-series landsat imagery and the continuous change-detection method. Earth Syst. Sci. Data 16 (3), 1353–1381.

Zhou, C., Li, Q., Li, C., Yu, J., Liu, Y., Wang, G., Zhang, K., Ji, C., Yan, Q., He, L., et al., 2024a. A comprehensive survey on pretrained foundation models: a history from BERT to ChatGPT. Int. J. Mach. Learn. Cybern. 1–65.

Zhou, Y., Feng, L., Ke, Y., Jiang, X., Yan, J., Yang, X., Zhang, W., 2024b. Towards vision-language geo-foundation model: a survey. arXiv:2406.09385.

Zhu, X.X., Xiong, Z., Wang, Y., Stewart, A.J., Heidler, K., Wang, Y., Yuan, Z., Dujardin, T., Xu, Q., Shi, Y., 2024. On the foundations of earth and climate foundation models. arXiv:2405.04285.
