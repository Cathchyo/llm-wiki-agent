# 基于光谱指数时间序列的森林火烧迹地时空检测算法

Yunhao Li、Jinxiu Liu、Eduardo Eiji Maeda、Xuecao Li、Petri Pellikka、Janne Heiskanen

*IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing*, 18 (2025), 28971–28985. DOI <https://doi.org/10.1109/JSTARS.2025.3629696>.

2025 年 5 月 12 日收稿，9 月 19 日和 10 月 20 日修订，11 月 1 日接收，11 月 5 日发表，当前版本日期为 11 月 24 日。本研究部分由国家自然科学基金（42401439）和国家重点研发计划（2023YFD1501300）资助。通讯作者为 Jinxiu Liu。

Yunhao Li 任职于中国地质大学（北京）人工智能学院，北京 100083。电子邮箱 <yunhaoli@email.cugb.edu.cn>。

Jinxiu Liu 任职于中国地质大学（北京）人工智能学院及该校地理空间数字孪生与协同优化河北省重点实验室，北京 100083。电子邮箱 <jinxiuliu@cugb.edu.cn>。

Eduardo Eiji Maeda 和 Janne Heiskanen 任职于芬兰赫尔辛基大学地球科学与地理系（邮编 00014）及芬兰气象研究所（邮编 00101）。电子邮箱 <eduardo.maeda@helsinki.fi>、<janne.heiskanen@helsinki.fi>。

Petri Pellikka 任职于芬兰赫尔辛基大学地球科学与地理系（邮编 FI-00014）及武汉大学测绘遥感信息工程国家重点实验室（武汉 430072）。电子邮箱 <petri.pellikka@helsinki.fi>。

Xuecao Li 任职于中国农业大学土地科学与技术学院，北京 100083。电子邮箱 <xuecaoli@cau.edu.cn>。

© 2025 作者。本文采用[知识共享署名 4.0 国际许可协议](https://creativecommons.org/licenses/by/4.0/)。

## 摘要

及时、准确地检测野火，对生态监测和灾害应对至关重要。用同一个模型处理长时间序列和多尺度空间特征，仍是一项挑战。本研究提出一种基于 CL-UNet（ConvLSTM-U-Net）的火烧迹地检测算法。CL-UNet 将卷积长短期记忆（ConvLSTM）单元与多尺度编码器–解码器架构结合，以捕捉卫星影像时间序列固有的空间和时间依赖关系。训练模型预测目标年份的光谱指数值，再用预测值与观测值之间的差异识别异常变化。我们以均方根误差（RMSE）为依据确定阈值，检测火烧迹地，为选择最优阈值提供数学基础。利用时间覆盖长达 9 年的 MODIS 产品，我们用多种光谱指数构建了光谱指数时间序列。两起大规模森林火灾的实验表明，火烧迹地指数（BAI）的表现最好且最稳定。在不同条件下，使用 BAI 时间序列作为输入时，模型的召回率、精确率和 F1 分数均超过 80%。CL-UNet 在两个研究区均表现出色。以 BAI 时间序列为输入时，它的召回率、精确率和 F1 分数比其他模型高 1% 至 10%。所提算法也有望用于野火监测之外的遥感时空扰动检测任务。

**关键词**　火烧迹地、卷积长短期记忆（ConvLSTM）、近实时扰动检测、卫星影像时间序列。

## I. 引言

野火会释放空气污染物 [1]，降低生物多样性 [2]，并排放加剧气候变化的温室气体 [3]。在全球气候变化背景下，干旱频率和强度的增加提高了野火发生的可能性 [4]、[5]、[6]。森林火灾是野火的主要类型之一，其全球威胁日益加重 [7]、[8]。瞭望塔和传统传感器等森林火灾监测手段效率偏低 [9]。因此，及时监测森林火灾、绘制火烧迹地范围十分重要 [10]。

遥感在满足上述需求方面具有独特优势 [11]、[12]、[13]。卫星影像用于火烧迹地制图已有很长历史，至今仍是活跃的研究方向，并越来越多地借助机器学习和深度学习等分析技术 [14]。例如，Belenguer-Plomer 等 [15] 以 Sentinel-1 的雷达数据和 Sentinel-2 的光学数据为基础，用 CNN 绘制火烧迹地。Seydi 等 [16] 设计了 QMDNN-Net，使用 Sentinel-1 与 Sentinel-2 的融合数据时，其准确性和稳健性优于其他深度学习模型。Cho 等 [17] 用 PlanetScope 影像和 U-Net 绘制火烧迹地。Seydi 等 [18] 尝试分别使用火灾前的 Sentinel-2 多光谱影像和火灾后的 PRISMA 高光谱影像，提出 DSMNN-Net 进行火烧迹地制图。Cui 等 [19] 提出了 SSU-Net，该模型在 Landsat 和 Sentinel 数据上的效果优于 U-Net。Sui 等 [20] 在 U-Net 基础上添加注意力机制，利用 Sentinel-2 影像绘制火烧迹地。

多数火烧迹地制图研究使用单期影像，或使用火灾前后各一期影像，因而难以排除季节变化、森林砍伐等因素的干扰。近年来，遥感已从检测两个时点之间的变化转向连续跟踪 [21]。对地观测数据的高时间分辨率使时间序列分析成为遥感的关键方法之一 [22]，尤其适用于火烧迹地监测等近实时扰动检测任务 [23]。

目前已开发出多种利用遥感影像时间序列进行变化检测的算法 [24]，例如基于 Landsat 的扰动与恢复趋势检测（LandTrendr）[25]、植被变化跟踪（VCT）[26]、加性季节与趋势突变检测（BFast）[23]，以及连续变化检测与分类（CCDC）[27]。这些算法已广泛用于变化检测 [28]。近年来，土地扰动连续监测（COLD）[29] 和基于多变量时间序列的断点检测（DRMAT）[30] 等改进模型取得了更好的表现。

随着遥感影像更易获取、人工智能技术不断发展，利用这些技术开展遥感时间序列变化检测受到广泛关注 [31]。在火烧迹地制图方面，Roy 等 [32] 将随机森林与 Landsat-8 和 Sentinel-2 数据结合，开展多时相制图。Gholamrezaie 等 [33] 利用 Landsat-8 时间序列，通过遗传算法和神经网络选取最适合制图的光谱波段和指数。Pinto 等 [34] 用 VIIRS 影像开发 BA-Net，在火烧迹地制图和确定燃烧日期方面取得了有竞争力的结果。Shirvani 等 [35] 将 Sentinel-2 时间序列影像输入残差 U-Net，对小范围火烧迹地制图，使模型能够适应季节变化。不过，单时相输入的局限削弱了模型捕捉时间上下文关系的能力。Kong 等 [24] 使用 LSTM 实现近实时森林扰动监测，Yuan 等 [36] 在 LSTM 中引入自注意力并取得更好的结果。Zhang 等 [37] 利用中国云南八年的地理空间与遥感数据训练 CNN，以预测该地区未来的森林火灾发生情况。

RNN 和类似的时序模型主要针对一维数据设计，因而难以利用像元之间的空间信息。CNN 等卷积模型擅长提取空间特征，但难以考虑同一像元变化的时间上下文。目前，基于卫星影像时间序列的火烧迹地检测多采用传统方法，或使用 RNN、CNN 等深度学习方法 [38]。这些方法难以同时利用时空信息，因而会产生一定的错分和漏分。

近期研究着重结合 RNN 与 CNN 的优势，使模型能够学习时空数据。Shi 等 [39] 提出 ConvLSTM 用于降水临近预报。ConvLSTM 将标准 LSTM 的全连接运算改为卷积运算，更有效地学习时间序列中的时空特征。此后大量研究将 ConvLSTM 及其变体用于气象预测及相关任务，包括降水临近预报 [39]、[40]、[41]、[42]、气温预测 [43]、[44]、空气污染估算 [45] 和植被指数预测 [46]。这些研究展示了 ConvLSTM 捕捉时空动态的能力。

不过，ConvLSTM 主要应用于气象分析。相关气象数据的空间分辨率往往粗于 1 km，影像通常小于 128 × 128 像元。土地变化监测涉及分辨率更高、范围更大的影像，因此面临明显挑战。困难主要来自 ConvLSTM 中卷积运算的高计算成本和内存需求。此外，ConvLSTM 采用单一固定尺度的卷积，主要学习局部空间特征，难以刻画全局空间依赖，限制了对整体空间格局的捕捉能力 [47]。在用 MODIS 影像预测 NDVI 的研究中，ConvLSTM 未显示出比 RNN 更好的表现 [48]。因此，火烧迹地检测仍缺少有效的时空分析方法。

为使 ConvLSTM 能处理空间分辨率更高、范围更大的影像，本研究将其与 U-Net 架构结合 [49]。U-Net 已广泛用于变化检测等领域 [50]、[51]。它利用上采样、下采样和跳跃连接，在降低卷积计算量的同时提取不同尺度的空间特征。此前已有研究尝试将 ConvLSTM 模块嵌入 U-Net 进行时空预测。例如，Adewoyin 等 [52] 提出 TRU-NET，用于英国降雨预报。Zhang 等 [53] 改进 U-Net 以预测海表盐度，Ren 等 [54] 开发 ST-UNET 以预测海表温度。这些方法虽取得较好结果，但主要应用于粗分辨率气象数据，限制了对 U-Net 潜力的检验。此前尚未有研究将类似方法用于近实时扰动检测，例如使用长期陆地卫星影像序列检测森林火灾。

本研究首次将这类模型用于近实时扰动检测，开发了近实时检测森林火烧迹地的 CL-UNet。结合 ConvLSTM 与 U-Net 后，模型能学习长期序列特征和多尺度空间特征。模型在历史光谱指数时间序列（SITS）上训练，再输入上一年的时间序列生成预测影像。随后，用基于预测影像和观测影像之间 RMSE 的阈值识别候选异常区域，并用过滤掩膜排除误报，得到最终的火烧迹地。我们在中国东北和韩国东南部的两起大规模森林火灾中检验了所提算法。

## II. 研究区与数据集

### A. 研究区

第一个研究区位于中国黑龙江省伊南河林场（见图 1）。该地属大陆性季风气候，年均降水量为 607.5 mm，年均气温为 −0.5 °C。春季平均最高气温约 10 °C，平均相对湿度处于全年较低水平。当地通常从 11 月到次年 3 月有积雪。受季风影响，冬春两季相对干燥。春季还常发生雷击等可能引发森林火灾的事件，因此该地区春季尤其容易发生森林火灾。

2009 年 4 月 27 日，北纬 48°38′、东经 128°33′ 附近发生森林火灾。火灾持续约五天，影响约 90,000 公顷林地。

第二个研究区位于朝鲜半岛东南端的庆尚北道（见图 2）。庆北地区位于原文所称 Baekbaek 山脉、太白山脉及其支脉形成的盆地内，温差比同纬度其他地区更大，降水更少。庆尚北道的春季平均气温约为 7 °C，也是韩国降水量最少的地区。

2025 年 3 月，庆尚北道发生了一系列严重森林火灾，造成大量人员伤亡。原文称这是韩国历史上最严重的森林火灾。

本研究将感兴趣区域定义为 512 × 512 像元，覆盖全部火烧迹地及周围的植被、水体和人工构筑物。

### B. 数据集

本研究使用一组中分辨率成像光谱仪（MODIS）合成影像作为实验数据。所选 MOD13Q1 产品以最大植被指数为依据生成 16 天合成影像，空间分辨率为 250 m。数据从 Google Earth Engine 平台获取。我们选取四个波段进一步分析，详见表 I。MOD13Q1 每年提供从 1 月到 12 月的 23 幅合成影像。受积雪影响，研究区每年 11 月到次年 3 月的影像质量较差 [36]。为保证数据质量，我们选取每年 3 月 1 日至 11 月 1 日的 14 幅影像构建时间序列。

两个研究区均使用 9 年时间序列。第一个研究区为 2001 至 2009 年，第二个为 2017 至 2025 年。前 8 年的序列用于模型训练与验证，最后一年的序列仅用于测试。

我们还将全球火烧迹地产品 MCD64A1 和 FireCCI51 与实验结果进行比较，两者均基于 MODIS 数据 [55]、[56]。由于这两个产品按月提供，我们分别选取第一个研究区 2009 年 5 月 1 日和第二个研究区 2025 年 3 月 1 日的影像。两种产品均无专门标示火烧迹地的波段。对于 MCD64A1，使用 BurnDate 波段，将数值晚于火灾发生日期的像元视作火烧迹地。对于 FireCCI51，将 ConfidenceLevel 波段中数字值为 100 的像元视作火烧迹地，因为该值代表较高的火灾检测置信度。FireCCI51 数据只更新到 2020 年，因此本文仅在第一个研究区使用它。所有选取的影像均重投影至 WGS84 坐标系（EPSG:4326）。

## III. 方法

图 3 概述了火烧迹地检测算法。流程分为数据采集与预处理、模型构建与测试、火烧迹地检测以及精度评价四步。首先，从输入数据计算 BAI 等光谱指数，构建相应的影像时间序列，再划分为训练与验证集和测试集。其次，用训练与验证集中的时间序列影像训练 CL-UNet，再用训练好的模型生成目标年份的预测时间序列影像，并与观测影像比较以识别差异。第三，利用基于预测值与观测值之间 RMSE 的阈值提取火烧迹地。最后，先过滤明显不属于火烧迹地的孤立像元，以减轻遥感影像质量导致的错分，再用观测影像目视解译得到的参考数据评价精度，比较不同模型和光谱指数的表现。

### A. 构建光谱指数时间序列

已有多种与植被和火灾相关的光谱指数。植被指数包括归一化差值植被指数（NDVI）、增强植被指数（EVI）和全球环境监测指数（GEMI），火烧指数包括归一化燃烧比（NBR）和 BAI。这些指数已被证实可用于火烧迹地检测 [57]、[58]、[59]、[60]。植被指数对植被状况的变化敏感，可以通过检测地表植被快速减少来间接反映森林火灾 [61]。火烧指数对炭和灰烬沉积等火灾后特征更敏感 [58]，可增强火烧迹地的光谱信号。

本研究选取 EVI、NBR 和 BAI 构建时间序列。这些指数由前述反射率波段计算，公式如下。

其中，B、R、NIR 和 SWIR 分别表示 MOD13Q1 的蓝光、红光、近红外和中红外波段的反射率。

上述三个光谱指数各自构建一条时间序列，共得到三条 SITS。EVI 和 NBR 的取值范围为 [−1, 1]，BAI 为 [0, +∞)，因此需要归一化以统一尺度。本文用最小–最大归一化将各指数缩放至 [0, 1]。为避免各幅影像的极值不同导致结果不一致，按每个指数在整条时间序列中的全局像元最大值和最小值进行归一化，从而确保各时间步一致且可比较。

训练和测试均以滑动窗口方式向模型输入 SITS 数据。窗口大小和步长均为 14，对应一年的观测数据。以上一年的观测为输入，下一年的观测作为验证目标。以第一个研究区为例，用 2001 年观测预测 2002 年，用 2002 年观测预测 2003 年，以此类推。最后，将 2008 年观测输入已训练的模型，生成 2009 年的预测，并与 2009 年实际观测比较以评估模型。

### B. CL-UNet 模型

为解决多时相遥感影像中的火烧迹地检测问题，本研究提出 CL-UNet。该模型结合时间依赖学习与多尺度空间特征提取，适合遥感中的像元级回归任务，可实现森林火灾近实时检测和火烧迹地精确划定。如图 4 所示，网络由四个层级组件组成。

1. 提取时空模式的时序编码器。
2. 聚合上下文的瓶颈层。
3. 通过跨尺度特征融合恢复空间细节的解码器。
4. 保持时间一致性的输出模块。

模型输入为影像块序列 $X\in\mathbb{R}^{T\times H\times W\times C}$，其中 $T$ 为时间维度，$H\times W$ 为空间维度，$C$ 为光谱通道数。编码器–解码器逐层提取并融合时空特征。输入序列先经两个串联的 ConvLSTM 编码块。第一阶段中，含 32 个滤波器、卷积核为 3 × 3 的 ConvLSTM2D 层捕捉短期时空依赖，随后用批归一化减弱遥感数据常见的辐射差异。采用时间分布式 Conv2D 层（32 个滤波器，ReLU 激活）进一步增强局部光谱与空间特征。2 × 2 最大池化操作将空间尺寸降为原来的四分之一。第二阶段使用含 64 个滤波器的 ConvLSTM2D 层建模中长期时间依赖，尤其适合捕捉季节动态和土地覆盖变化。

如图 4 所示，ConvLSTM2D 层采用典型的 ConvLSTM 结构。与标准 LSTM 相比，它将输入层到隐藏状态、以及隐藏状态之间的全连接运算改为卷积运算。ConvLSTM 的公式如下。

原文将 $*$ 定义为 Hadamard 积，将 $\cdot$ 定义为卷积运算，其余参数见图 4。这项改动使 ConvLSTM 能在描述数据时间动态的同时，利用传统 LSTM 难以捕捉的空间信息。

瓶颈层用一个含 128 个滤波器的 ConvLSTM2D 层，捕捉不规则采集间隔下卫星影像的全局时空相关性，随后用一个含 128 个滤波器的时间分布式 Conv2D 层生成紧凑的潜在特征表征。

解码器通过对称结构恢复空间细节。2 × 2 上采样逐步恢复空间分辨率，跳跃连接将编码器的多尺度特征与对应的解码器输出拼接。该机制利用前面各层保留的道路边缘、农田地块边界等高频信息，提高重构精度。使用含 64 和 32 个滤波器的时间分布式 Conv2D 层逐步融合跨尺度特征，最后由采用 sigmoid 激活的 1 × 1 卷积层将输出归一化至 [0, 1]，保证像元级预测的一致性。

CL-UNet 使用 RMSprop 优化算法训练，学习率为 0.001，动量系数 $\rho=0.9$ [62]。训练目标是最小化观测序列和预测序列的均方误差（MSE），并用平均绝对误差（MAE）评价时间一致性。MSE 和 MAE 的公式如下。

其中，$T$ 为序列的时间步数，$H$ 和 $W$ 为影像高和宽，$X_{thw}$ 和 $\hat X_{thw}$ 分别为相应时间步和空间位置的观测值与预测值。

### C. 火烧迹地检测阈值

若发生森林火灾，对应时间步的观测影像会明显偏离预测影像。本文用 RMSE 量化两者差异，并将 RMSE 的固定倍数作为阈值来识别过火像元。EVI 和 NBR 通常在森林火灾后下降。原文写道，若预测值小于观测值减去阈值，则将像元判为潜在过火像元，否则判为未过火。BAI 等指数在火灾后升高，若观测值超过预测值加上阈值，则判为潜在过火像元。据此生成二值火烧迹地地图。

以往研究通常通过大量实验确定最优常数阈值 [24]，在跨算法或跨光谱指数使用时缺乏统一的理论依据。基于 RMSE 的阈值与模型在输入 SITS 上的拟合精度直接相关，因而可以适应模型表现和数据特征的变化。

### D. 精度评价方法

目视解译是获取火烧迹地提取参考图像的常用方法。但不同人员对同一影像的解译可能有差异，影响评价精度。本研究通过随机抽样减轻这一误差来源。

本研究在参考影像上生成 700 个验证样点，逐一目视解译对应像元，标记为过火或未过火。将这些样点叠加到所提方法生成的二值火烧迹地地图上，并将地图上的分类与参考标签比较，以评估检测精度。

分别计算火烧迹地的召回率和精确率，据此推导漏分误差和错分误差。以总体准确率（OA）衡量总体分类表现，并采用 F1 分数作为兼顾漏分与错分的指标 [29]、[63]。计算公式如下。

其中，TP 为真阳性，即正确分类为过火的像元。FP 为假阳性，即误分为过火的未过火像元。FN 为假阴性，即误分为未过火的过火像元。

此外，将所提方法生成的火烧迹地地图与 FireCCI51 和 MCD64A1 产品比较，以进一步评估方法表现。

## IV. 结果

所提算法以 Python 3.8 编写，在搭载 NVIDIA GeForce RTX 3090 GPU 的设备上运行，使用 TensorFlow 2.9.0 和 CUDA 11.2。

### A. 利用光谱时间序列检测火烧迹地

火烧迹地在不同光谱指数上表现出不同特征。与未过火区域相比，火烧迹地的 EVI 和 NBR 通常较低，BAI 较高。发生森林火灾时，这些光谱指数相对往年同期通常会异常波动。按输入序列长度计算，相邻年份的同期观测相隔 14 个时间步。以第一个研究区为例，2001 年是首个输入年份，没有预测值。为便于比较，图 5 和图 6 的起始值对应 2002 年第一幅影像。森林火灾发生于 2009 年 4 月 27 日，因此可推测，2009 年第二个时间步起的观测值可能受到火灾影响。图 5 以 BAI 为例，其数值比往年同期明显升高。

根据这些特征，用 CL-UNet 拟合未发生森林火灾年份的时间序列，并生成下一年的预测。当发生森林火灾时，观测值与预测值之间会出现显著差异，可用这一差异检测火灾。

本研究用 CL-UNet 分别拟合 EVI、NBR 和 BAI 时间序列。各实验采用相同的超参数，批大小为 16，训练 100 轮。用 RMSE 和 MAE 两个常用指标评估拟合精度。表 II 汇总了第一个研究区 2002 至 2008 年和第二个研究区 2018 至 2024 年的指标平均值。

表 II 显示，模型能较好拟合三种光谱指数的时间序列，MAE 和 RMSE 均接近 0。对不同指数的拟合精度也较稳定，MAE 保持在 0.05 左右，RMSE 约为 0.1。

三种 SITS 的拟合结果见图 6。根据第一个研究区的起火日期，将第 99 个时间步（即 2009 年第二幅影像）确定为起火后的首次观测。自该时点起，观测值和预测值明显分离，表明检测到了显著扰动。大约三个时间步后，差异开始缩小，说明扰动的影响开始减弱。

### B. 确定最优阈值

由于 MOD13Q1 在 16 天区间内根据最大反射率合成像元值，火灾后的第一幅影像可能受到未发生火灾时的像元值影响。为更准确地评估火灾影响并比较结果，我们选择火灾后第二个时间步的影像进行评估，以更清晰地区分火灾前后的状况。

为确定最优阈值，我们比较了不同光谱指数在一系列阈值下的火烧迹地检测表现。图 7 展示了第一个研究区各指数在不同阈值下的误差。随着 RMSE 倍数增大，阈值更加严格，超过阈值的异常值更少，召回率逐渐降低，精确率则升高。F1 分数先升后降，在召回率与精确率交点附近达到最大值，此时漏分和错分均相对较少。

最优阈值应平衡漏分与错分，同时使 F1 分数最大。因此，将召回率与精确率交点附近的阈值视为最优。按此标准，EVI 的最优阈值为 1.2 × RMSE，此时召回率、精确率和 F1 分数均约为 70%，漏分和错分误差约为 30%。NBR 的最优阈值为 1.5 × RMSE，召回率、精确率和 F1 分数均超过 80%，漏分和错分误差均在 20% 以内。BAI 的最优阈值为 1.4 × RMSE，总体准确率、召回率、精确率和 F1 分数均超过 90%，漏分和错分误差均低于 10%。

在第二个研究区，EVI、NBR 和 BAI 的最优阈值分别为 2.1 × RMSE、2.4 × RMSE 和 2.5 × RMSE。使用各自阈值时，三种指数的总体准确率、召回率、精确率和 F1 分数均超过 90%，见表 III。

### C. 精度评价

表 III 显示，在第一个研究区，BAI 的总体准确率、召回率、精确率和 F1 分数均最高，EVI 最低。BAI 的召回率、精确率和 F1 分数超过 90%，EVI 约为 70%。NBR 的这三项指标约为 85%，比 BAI 低约 5 个百分点，比 EVI 高约 15 个百分点。这意味着 EVI 的漏分和错分误差约为 30%，NBR 约为 15%，BAI 低于 10%。第二个研究区中，三种光谱指数的召回率、精确率和 F1 分数均在 92% 左右，漏分和错分误差均在 10% 以内。

我们还使用 III-C 节确定的对应最优阈值生成火烧迹地影像（见图 8），用于定性评估。查看检出火烧迹地的形态特征，可以直观地理解不同 SITS 性能指标的差异。

与观测影像相比，BAI 生成的火烧迹地影像仅在边缘和内部有少量错分。NBR 的结果在影像右下部有少量错分，在中央火烧迹地右侧的水边也有一些错分，中央火烧迹地内部还有多处漏分。EVI 的结果在影像右侧出现了大面积错分，中央火烧迹地右侧相邻的水体几乎全部被错分为过火。此外，与 NBR 相比，EVI 在中央火烧迹地内部漏分更多。

### D. 与其他模型比较

实验加入 ConvLSTM、LSTM 和随机森林模型生成火烧迹地影像。ConvLSTM 由三层 ConvLSTM2D 和随后的一层 Conv3D 组成，LSTM 采用序列到序列（seq2seq）架构。ConvLSTM 和 LSTM 均使用与前述实验相同的数据、方法和超参数。我们评估了拟合精度，生成最终的火烧迹地影像，并计算性能指标。

对这些对照模型的预测结果应用相同的最优阈值确定方法和精度评价方法，所得性能指标见表 IV 和表 V。所提模型整体优于其他深度学习及机器学习模型。在第一个研究区，使用 BAI 时间序列的 CL-UNet 总体准确率、召回率、精确率和 F1 分数均超过 90%。ConvLSTM 次之，原文依次给出 90%、87% 和 88% 三项数值。随机森林表现较差，尤其是在使用 EVI 时间序列时。在第二个研究区，所有模型的总体准确率、召回率、精确率和 F1 分数都接近或超过 80%。模型间的差距小于第一个研究区。用 EVI 时间序列时，随机森林优于 LSTM 等深度学习模型，并与所提模型接近，但总体而言，所提模型的结果更优、更稳定。

实验还引入了全球火烧迹地产品 FireCCI51 和 MCD64A1。第一个研究区的定量结果（见图 9）显示，FireCCI51 的召回率较高（84%），精确率较低（38%）。MCD64A1 的召回率很低（25%），但精确率较高（76%）。原文报告 FireCCI51 的错分误差为 64%，MCD64A1 的漏分误差为 75%。两种产品的 F1 分数均偏低，各项性能指标也明显低于使用 BAI 时间序列的深度学习和机器学习模型。第二个研究区内，MCD64A1 的性能指标同样低于所提模型，见图 9。

我们对 CL-UNet 和其他深度学习、机器学习模型使用 BAI 时间序列生成的火烧迹地影像进行定性评估，并与 FireCCI51 和 MCD64A1 比较。图 10 和图 11 对比了两处研究区里不同方法得到的火烧迹地影像。与深度学习结果相比，两种产品的错分、漏分都更多。MCD64A1 的空间细节较粗，仅识别了两处研究区中一小部分火烧迹地。FireCCI51 在第一个研究区识别范围更大，但也将水体及许多裸地归为火烧迹地。深度学习和机器学习模型对火烧迹地的检测更有效，大部分过火和未过火区域均分类正确。与 CL-UNet 相比，其他模型在第一个研究区会把一些水体错分为火烧迹地，也会漏掉火烧迹地内的一些细小区域。这一现象在 LSTM 的结果中尤其明显。

## V. 讨论

用遥感数据开展森林火灾时序监测仍面临挑战，尤其是如何有效捕捉影像空间特征 [64]。本研究将 CL-UNet 深度学习模型纳入算法，实现较高时间频率的森林火灾监测，同时利用遥感影像中的空间结构和分布等丰富信息。

我们比较了 CL-UNet、ConvLSTM 和 LSTM 深度学习模型、随机森林机器学习模型，以及全球火烧迹地产品 FireCCI51 和 MCD64A1。结果显示，深度学习模型检测火烧迹地时的漏分和错分误差更低。MCD64A1 精度较低可归因于其 500 m 的空间分辨率 [55]，使过火区与未过火区混合在同一像元内的情况更多，难以捕捉火烧迹地细部，最终表现最差。我们认为 FireCCI51 精度较低，可能是因为它只依赖近红外波段和简单的种子生长算法进行检测 [56]。所提算法使用 ConvLSTM 模块，可考虑季节性、趋势效应和附近城镇扩张等潜在空间变化，有助于减少发生火灾时的错分和漏分。与其他深度学习和机器学习模型相比，CL-UNet 在多数评价指标上表现更优。我们将其归因于 U-Net 的编码器–解码器结构，该结构通过上采样、下采样和跳跃连接增强多尺度空间特征提取能力，尤其有利于捕捉区域边界的影像细节。例如，使用 BAI 时，CL-UNet 在第一个研究区能更准确地识别水体。ConvLSTM 较难准确划定水体边界，有些水域被误判为火烧迹地。LSTM 无法捕捉像元间的空间关系，因此这一现象更明显。此外，U-Net 的多层级架构更有利于捕捉时间序列中的长期依赖，这可能解释了为何它比同样可以学习空间特征的 ConvLSTM 更能处理深层网络。原文指出，相较于 LSTM 的门控机制，该架构可缓解梯度消失或爆炸，更适合处理复杂的长期时间依赖。在两个研究区与三种光谱指数上，CL-UNet 均保持较好表现，说明模型具有稳健性。

从不同 SITS 的输入结果看，相较于 EVI 等植被指数，BAI 和 NBR 等火烧指数构建的时间序列在不同场景和模型下表现更好且更稳定。这与先前研究一致 [65]、[66]。在 IV-C 节的结果中，EVI 在第一个研究区较难将云影和水库与火烧迹地区分开。

EVI 在不同情况下的表现差异明显，主要源于植被指数本身的特性。EVI 等植被指数常将火烧迹地与阴影、水体等较暗的地表混淆 [58]。火烧指数的整体表现更好、更稳定，但各火烧指数间也有明显差异。BAI 通过增强火灾后影像中的炭信号来突出火烧迹地 [58]，表现优于 NBR。它可有效识别火灾后的高含碳残余物，尤其适合检测大规模森林火灾 [67]、[68]。

最优阈值同时受到模型和 SITS 的影响，文献 [69] 也观察到这种现象。因此，若改变输入数据或模型，需要按 III-C 节的方法重新确定最优阈值。与任意设置阈值或使用复杂的概率模型相比，这种阈值确定方法有科学依据，实施也较直接。

U-Net 在处理高空间分辨率影像方面的效果已得到广泛认可 [70]。因此，所提算法在 Landsat、Sentinel-2 等高空间分辨率影像上可能比同类算法表现更好。Landsat、Sentinel 和 PlanetScope 数据虽然广泛用于火烧迹地制图，但多数机器学习和深度学习应用依赖单期或双期影像 [15]、[17]、[19]、[20]、[32]、[71]、[72]、[73]。MODIS 凭借较高的光谱和时间分辨率、标准化产品以及二十多年的连续观测，在时序变化检测中仍很重要 [74]。另外，MOD13Q1 的 16 天时间分辨率会导致火灾检测延迟 [24]。例如，第一个研究区的火灾实际发生于 2009 年 4 月 27 日，算法于 2009 年 5 月 7 日首次检出，相差 10 天。随着 Sentinel 等遥感数据的空间和时间分辨率不断提高、相关产品持续完善，预计该算法有望更快响应，并更精确地划定范围。

## VI. 结论

本研究提出一种基于深度学习的算法，将 CL-UNet 与 MODIS 时间序列相结合，近实时检测森林火烧迹地。CL-UNet 采用 U-Net 的上采样、下采样和跳跃连接提取多尺度特征，让 ConvLSTM 更好地捕捉空间细节和全局空间特征。在相同条件下，CL-UNet 的预测精度高于 ConvLSTM 和随机森林等深度学习或机器学习模型。算法引入基于 RMSE 的阈值确定方法，为阈值选择提供数学依据。用随机抽取的验证样点进行精度评价，有助于减轻目视解译产生的系统误差。我们分别使用 EVI、NBR 和 BAI 构建 SITS。三种指数均有效，但 BAI 的表现更好、更稳定，尤其适合检测大规模森林火灾。用不同 SITS 检测火烧迹地时，CL-UNet 在实验区域的大多数情况下优于其他深度学习和机器学习模型，以及 FireCCI51 和 MCD64A1。所提算法有望用于火烧迹地检测以及其他类型的近实时扰动识别。未来可引入 Landsat 或 Sentinel 等空间分辨率更高的影像，以进一步改善空间细节与精度。

## 致谢

作者感谢匿名审稿人对各版稿件提出的意见。

$$
\mathrm{EVI}=2.5\frac{\mathrm{NIR}-R}{\mathrm{NIR}+6R-7.5B+1}\tag{1}
$$

$$
\mathrm{NBR}=\frac{\mathrm{NIR}-\mathrm{SWIR}}{\mathrm{NIR}+\mathrm{SWIR}}\tag{2}
$$

$$
\mathrm{BAI}=\frac{1}{(0.1-R)^2+(0.06-\mathrm{NIR})^2}\tag{3}
$$

$$
f_t=\sigma(W_{xf}*X_t+W_{hf}*H_{t-1}+W_{cf}\cdot C_{t-1}+b_f)\tag{4}
$$

$$
i_t=\sigma(W_{xi}*X_t+W_{hi}*H_{t-1}+W_{ci}\cdot C_{t-1}+b_i)\tag{5}
$$

$$
C_t=f_t\cdot C_{t-1}+i_t\cdot\tanh(W_{xc}*X_t+W_{hc}*H_{t-1}+b_c)\tag{6}
$$

$$
o_t=\sigma(W_{xo}*X_t+W_{ho}*H_{t-1}+W_{co}\cdot C_t+b_o)\tag{7}
$$

$$
H_t=o_t\cdot\tanh(C_t)\tag{8}
$$

$$
\mathrm{MSE}=\frac{1}{T\cdot H\cdot W}\sum_{t=1}^{T}\sum_{h=1}^{H}\sum_{w=1}^{W}(X_{thw}-\hat{X}_{thw})^2\tag{9}
$$

$$
\mathrm{MAE}=\frac{1}{T\cdot H\cdot W}\sum_{t=1}^{T}\sum_{h=1}^{H}\sum_{w=1}^{W}|X_{thw}-\hat{X}_{thw}|\tag{10}
$$

$$
\mathrm{OA}=\frac{\mathrm{TP}+\mathrm{TN}}{\mathrm{TP}+\mathrm{TN}+\mathrm{FP}+\mathrm{FN}}\tag{11}
$$

$$
\mathrm{Recall}=\frac{\mathrm{TP}}{\mathrm{TP}+\mathrm{FN}}\tag{12}
$$

$$
\mathrm{Precision}=\frac{\mathrm{TP}}{\mathrm{TP}+\mathrm{FP}}\tag{13}
$$

$$
\mathrm{F1\ score}=2*\frac{\mathrm{Recall}*\mathrm{Precision}}{\mathrm{Recall}+\mathrm{Precision}}\tag{14}
$$

$$
\mathrm{omission\ errors}=1-\mathrm{Recall}\tag{15}
$$

$$
\mathrm{commission\ errors}=1-\mathrm{Precision}\tag{16}
$$

## 参考文献

- [1] C. E. Reid, M. Brauer, F. H. Johnston, M. Jerrett, J. R. Balmes, and C. T. Elliott, “Critical review of health impacts of wildfire smoke exposure,” Environ. Health Perspectives, vol. 124, no. 9, pp. 1334–1343, 2016, doi:10.1289/ehp.1409277.
- [2] M. Senande-Rivera, D. Insua-Costa, and G. Miguez-Macho, “Spatial and temporal expansion of global wildland fire activity in response to climate change,” Nature Commun., vol. 13, no. 1, 2022, Art. no. 1208, doi: 10.1038/s41467-022-28835-2.
- [3] G. López-Saldaña, I. Bistinas, and J. M. C. Pereira, “Global analysis of radiative forcing from fire-induced shortwave albedo change,” Biogeosciences, vol. 12, no. 2, pp. 557–565, 2015, doi: 10.5194/bg-12-557-2015.
- [4] M. W. Jones et al., “State of wildfires 2023–2024,” Earth Syst. Sci. Data, vol. 16, no. 8, pp. 3601–3685, Aug. 2024, doi: 10.5194/essd-16-3601-2024.
- [5] C. X. Cunningham, G. J. Williamson, and D. Bowman, “Increasing frequency and intensity of the most extreme wildfires on Earth,” Nature Ecol. Evol., vol. 8, no. 8, pp. 1420–1425, Aug. 2024, doi: 10.1038/s41559-024-02452-2.
- [6] K. Amrutha et al., “Demarcation of forest fire risk zones in Silent Valley National Park and the effectiveness of forest management regime,” J. Geovis. Spatial Anal., vol. 6, no. 1, 2022, Art. no. 8, doi: 10.1007/s41651-022-00103-3.
- [7] S. Milanovic´, N. Markovic´, D. Pamucˇar, L. Gigovic´, P. Kostic´, and S. D. Milanovic´, “Forest fire probability mapping in eastern Serbia: Logistic regression versus random forest method,” Forests, vol. 12, no. 1, 2021, Art. no. 5.
- [8] S. Nikhil et al., “Application of GIS and AHP method in forest fire risk zone mapping: A study of the Parambikulam Tiger Reserve, Kerala, India,” J. Geovis. Spatial Anal., vol. 5, no. 1, 2021, Art. no. 14, doi: 10.1007/s41651-021-00082-x.
- [9] P. Barmpoutis, P. Papaioannou, K. Dimitropoulos, and N. Grammalidis, “A review on early forest fire detection systems using optical remote sensing,” Sensors, vol. 20, no. 22, 2020, Art. no. 6442.
- [10] S. T. Seydi, M. Hasanlou, and J. Chanussot, “A novel deep Siamese framework for burned area mapping Leveraging mixture of experts,” Eng. Appl. Artif. Intell., vol. 133, 2024, Art. no. 108280, doi: 10.1016/j.engappai.2024.108280.
- [11] P. Liu, Y. Liu, X. Guo, W. Zhao, H. Wu, and W. Xu, “Burned area detection and mapping using time series Sentinel-2 multispectral images,” Remote Sens. Environ., vol. 296, 2023, Art. no. 113753, doi: 10.1016/j.rse.2023.113753.
- [12] S. T. Seydi, M. Hasanlou, and J. Chanussot, “Burnt-Net: Wildfire burned area mapping with single post-fire Sentinel-2 data and deep learning morphological neural network,” Ecol. Indicators, vol. 140, 2022, doi: 10.1016/j.ecolind.2022.108999.
- [13] A. A. Saim and M. Aly, “Enhancing tree species mapping in Arkansas’ forests through machine learning and satellite data fusion: A Google Earth Engine–based approach,” J. Geovis. Spatial Anal., vol. 9, no. 1, 2025, Art. no. 20, doi: 10.1007/s41651-025-00220-9.
- [14] E. Chuvieco et al., “Historical background and current developments for mapping burned area from satellite Earth observation,” Remote Sens. Environ., vol. 225, pp. 45–64, 2019, doi: 10.1016/j.rse.2019.02.013.
- [15] M. A. Belenguer-Plomer, M. A. Tanase, E. Chuvieco, and F. Bovolo, “CNN-based burned area mapping using radar and optical data,” Remote Sens. Environ., vol. 260, 2021, Art. no. 112468, doi: 10.1016/j.rse.2021.112468.
- [16] S. T. Seydi, M. Hasanlou, and J. Chanussot, “A quadratic morphological deep neural network fusing radar and optical data for the mapping of burned areas,” IEEE J. Sel. Topics Appl. Earth Observ. Remote Sens., vol. 15, pp. 4194–4216, 2022, doi: 10.1109/jstars.2022.3175452.
- [17] A. Y. Cho, S. E. Park, D. E. Kim, J. Kim, C. Li, and J. Song, “Burned area mapping using unitemporal PlanetScope imagery with a deep learning based approach,” IEEE J. Sel. Topics Appl. Earth Observ. Remote Sens., vol. 16, pp. 242–253, 2023, doi: 10.1109/JSTARS.2022.3225070.
- [18] S. T. Seydi, M. Hasanlou, and J. Chanussot, “DSMNN-Net: A deep siamese morphological neural network model for burned area mapping using multispectral Sentinel-2 and hyperspectral PRISMA images,” Remote Sens., vol. 13, no. 24, 2021, Art. no. 5138, doi: 10.3390/rs13245138.
- [19] S. Cui et al., “SSU-Net: A model for mapping burned areas using Landsat-8 and Sentinel-2,” IEEE Trans. Geosci. Remote Sens., vol. 62, 2024, Art. no. 4414512, doi: 10.1109/TGRS.2024.3457543.
- [20] T. Sui, Q. Huang, M. Wu, M. Wu, and Z. Zhang, “BiAU-Net: Wildfire burnt area mapping using bi-temporal Sentinel-2 imagery and U-Net with attention mechanism,” Int. J. Appl. Earth Observ. Geoinf., vol. 132, 2024, Art. no. 104034, doi: 10.1016/j.jag.2024.104034.
- [21] Z. Zhu, S. Qiu, and S. Ye, “Remote sensing of land change: A multifaceted perspective,” Remote Sens. Environ., vol. 282, 2022, Art. no. 113266, doi: 10.1016/j.rse.2022.113266.
- [22] C. E. Woodcock, T. R. Loveland, M. Herold, and M. E. Bauer, “Transitioning from change detection to monitoring with remote sensing: A paradigm shift,” Remote Sens. Environ., vol. 238, 2020, Art. no. 111558, doi: 10.1016/j.rse.2019.111558.
- [23] J. Verbesselt, A. Zeileis, and M. Herold, “Near real-time disturbance detection using satellite image time series,” Remote Sens. Environ., vol. 123, pp. 98–108, 2012, doi: 10.1016/j.rse.2012.02.022.
- [24] Y.-L. Kong, Q. Huang, C. Wang, J. Chen, J. Chen, and D. He, “Long short-term memory neural networks for online disturbance detection in satellite image time series,” Remote Sens., vol. 10, no. 3, 2018, Art. no. 452, doi: 10.3390/rs10030452.
- [25] R. E. Kennedy, Z. Yang, and W. B. Cohen, “Detecting trends in forest disturbance and recovery using yearly Landsat time series: 1. LandTrendr — Temporal segmentation algorithms,” Remote Sens. Environ., vol. 114, no. 12, pp. 2897–2910, 2010, doi: 10.1016/j.rse.2010.07.008.
- [26] C. Huang, S. N. Goward, J. G. Masek, N. Thomas, Z. Zhu, and J. E. Vogelmann, “An automated approach for reconstructing recent forest disturbance history using dense Landsat time series stacks,” Remote Sens. Environ., vol. 114, no. 1, pp. 183–198, 2010, doi: 10.1016/j.rse.2009.08.017.
- [27] Z. Zhu, C. E. Woodcock, and P. Olofsson, “Continuous monitoring of forest disturbance using all available Landsat imagery,” Remote Sens. Environ., vol. 122, pp. 75–91, 2012, doi: 10.1016/j.rse.2011.10.030.
- [28] Z. Zhu, “Change detection using Landsat time series: A review of frequencies, preprocessing, algorithms, and applications,” ISPRS J. Photogramm. Remote Sens., vol. 130, pp. 370–384, 2017, doi: 10.1016/j.isprsjprs.2017.06.013.
- [29] Z. Zhu et al., “Continuous monitoring of land disturbance based on Landsat time series,” Remote Sens. Environ., vol. 238, 2020, Art. no. 111116, doi: 10.1016/j.rse.2019.03.009.
- [30] Y. Li et al., “DRMAT: A multivariate algorithm for detecting breakpoints in multispectral time series,” Remote Sens. Environ., vol. 315, 2024, Art. no. 114402, doi: 10.1016/j.rse.2024.114402.
- [31] M. Reichstein et al., “Deep learning and process understanding for datadriven Earth system science,” Nature, vol. 566, no. 7743, pp. 195–204, 2019, doi: 10.1038/s41586-019-0912-1.
- [32] D. P. Roy et al., “Landsat-8 and Sentinel-2 burned area mapping - A combined sensor multi-temporal change detection approach,” Remote Sens. Environ., vol. 231, 2019, Art. no. 111254, doi: 10.1016/j.rse.2019.111254.
- [33] H. Gholamrezaie, M. Hasanlou, M. Amani, and S. M. Mirmazloumi, “Automatic mapping of burned areas using Landsat 8 time-series images in Google Earth Engine: A case study from Iran,” Remote Sens., vol. 14, no. 24, 2022, Art. no. 6376, doi: 10.3390/rs14246376.
- [34] M. M. Pinto, R. Libonati, R. M. Trigo, I. F. Trigo, and C. C. DaCamara, “A deep learning approach for mapping and dating burned areas using temporal sequences of satellite images,” ISPRS J. Photogramm. Remote Sens., vol. 160, pp. 260–274, 2020, doi: 10.1016/j.isprsjprs.2019.12.014.
- [35] Z. Shirvani, O. Abdi, and R. C. Goodman, “High-resolution semantic segmentation of woodland fires using residual attention UNet and time series of Sentinel-2,” Remote Sens., vol. 15, no. 5, 2023, Art. no. 1342.
- [36] Y. Yuan et al., “Using an attention-based LSTM encoder–decoder network for near real-time disturbance detection,” IEEE J. Sel. Topics Appl. Earth Observ. Remote Sens., vol. 13, pp. 1819–1832, 2020, doi: 10.1109/jstars.2020.2988324.
- [37] G. Zhang, M. Wang, and K. Liu, “Forest fire susceptibility modeling using a convolutional neural network for Yunnan Province of China,” Int. J. Disaster Risk Sci., vol. 10, no. 3, pp. 386–403, 2019, doi: 10.1007/s13753-019-00233-1.
- [38] A. Ferchichi, A. B. Abbes, V. Barra, and I. R. Farah, “Forecasting vegetation indices from spatio-temporal remotely sensed data using deep learning-based approaches: A systematic literature review,” Ecol. Inform., vol. 68, 2022, Art. no. 101552, doi: 10.1016/j.ecoinf.2022.101552.
- [39] X. Shi, Z. Chen, H. Wang, D.-Y. Yeung, W.-K. Wong, and W. Woo, “Convolutional LSTM network: A machine learning approach for precipitation nowcasting,” in Proc. 29th Int. Conf. Neural Inf. Process. Syst., 2015, vol. 1, pp. 802–810.
- [40] S. Sheng, H. Chen, K. Lin, N. Zhou, B. Tian, and C.-Y. Xu, “An integrated framework for spatiotemporally merging multi-sources precipitation based on F-SVD and ConvLSTM,” Remote Sens., vol. 15, no. 12, 2023, Art. no. 3135.
- [41] W. Fang et al., “A method for spatiotemporally merging multi-source precipitation based on deep learning,” Remote Sens., vol. 15, no. 17, 2023, Art. no. 4160.
- [42] B. Hu et al., “Multisource precipitation data merging using a dual-layer ConvLSTM model,” Remote Sens., vol. 17, no. 3, 2025, Art. no. 564, doi: 10.3390/rs17030546.
- [43] L. Shi, N. Liang, X. Xu, T. Li, and Z. Zhang, “SA-JSTN: Self-attention joint spatiotemporal network for temperature forecasting,” IEEE J. Sel. Topics Appl. Earth Observ. Remote Sens., vol. 14, pp. 9475–9485, 2021, doi: 10.1109/jstars.2021.3112131.
- [44] C. Xiao et al., “A spatiotemporal deep learning model for sea surface temperature field prediction using time-series satellite data,” Environ. Model. Softw., vol. 120, 2019, Art. no. 104502, doi: 10.1016/j.envsoft.2019.104502.
- [45] W. Wang, W. Mao, X. Tong, and G. Xu, “A novel recursive model based on a convolutional long short-term memory neural network for air pollution prediction,” Remote Sens., vol. 13, no. 7, 2021, Art. no. 1284.
- [46] R. Ahmad, B. Yang, G. Ettlin, A. Berger, and P. Rodríguez-Bocca, “A machine-learning based ConvLSTM architecture for NDVI forecasting,” Int. Trans. Oper. Res., vol. 30, no. 4, pp. 2025–2048, 2023, doi: 10.1111/itor.12887.
- [47] Y. Wang et al., “PredRNN: A recurrent neural network for spatiotemporal predictive learning,” IEEE Trans. Pattern Anal. Mach. Intell., vol. 45, no. 2, pp. 2208–2225, Feb. 2023, doi: 10.1109/TPAMI.2022.3165153.
- [48] W. Yu et al., “Spatial–temporal prediction of vegetation index with deep recurrent neural networks,” IEEE Geosci. Remote Sens. Lett., vol. 19, 2022, Art. no. 2501105, doi: 10.1109/LGRS.2021.3064814.
- [49] O. Ronneberger, P. Fischer, and T. Brox, “U-Net: Convolutional networks for biomedical image segmentation,” in Proc. Med. Image Comput. Comput.-Assist. Interv., 2015, pp. 234–241.
- [50] P. P. de Bem, O. A. de Carvalho Junior, R. Fontes Guimarães, and R. A. Trancoso Gomes, “Change detection of deforestation in the Brazilian Amazon using Landsat data and convolutional neural networks,” Remote Sens., vol. 12, no. 6, 2020, Art. no. 901.
- [51] D. John and C. Zhang, “An attention-based U-Net for detecting deforestation within satellite sensor imagery,” Int. J. Appl. Earth Observ. Geoinf., vol. 107, 2022, Art. no. 102685, doi: 10.1016/j.jag.2022.102685.
- [52] R. A. Adewoyin, P. Dueben, P. Watson, Y. He, and R. Dutta, “TRUNET: A deep learning approach to high resolution prediction of rainfall,” Mach. Learn., vol. 110, no. 8, pp. 2035–2062, 2021, doi: 10.1007/s10994-021-06022-6.
- [53] X. Zhang, N. Zhao, and Z. Han, “A modified U-Net model for predicting the sea surface salinity over the Western Pacific Ocean,” Remote Sens., vol. 15, no. 6, 2023, Art. no. 1684.
- [54] J. Ren et al., “Prediction of sea surface temperature using U-Net based model,” Remote Sens., vol. 16, no. 7, 2024, Art. no. 1205, doi: 10.3390/rs16071205.
- [55] L. Giglio, L. Boschetti, D. P. Roy, M. L. Humber, and C. O. Justice, “The Collection 6 MODIS burned area mapping algorithm and product,” Remote Sens. Environ., vol. 217, pp. 72–85, 2018, doi: 10.1016/j.rse.2018.08.005.
- [56] J. Lizundia-Loiola, G. Otón, R. Ramo, and E. Chuvieco, “A spatiotemporal active-fire clustering approach for global burned area mapping at 250 m from MODIS data,” Remote Sens. Environ., vol. 236, 2020, Art. no. 11149, doi: 10.1016/j.rse.2019.111493.
- [57] L. A. Hardtke, P. D. Blanco, H. F. D. Valle, G. I. Metternicht, and W. F. Sione, “Semi-automated mapping of burned areas in semi-arid ecosystems using MODIS time-series imagery,” Int. J. Appl. Earth Observ. Geoinf., vol. 38, pp. 25–35, 2015, doi: 10.1016/j.jag.2014.11.011.
- [58] E. Chuvieco et al., “Assessment of different spectral indices in the red-near-infrared spectral domain for burned land discrimination,” Int. J. Remote Sens., vol. 23, no. 23, pp. 5103–5110, 2002, doi: 10.1080/01431160210153129.
- [59] E. A. Storey, D. A. Stow, and J. F. O’Leary, “Assessing postfire recovery of chamise chaparral using multi-temporal spectral vegetation index trajectories derived from Landsat imagery,” Remote Sens. Environ., vol. 183, pp. 53–64, 2016, doi: 10.1016/j.rse.2016.05.018.
- [60] C. Vasilakos, G. E. Tsekouras, P. Palaiologou, and K. Kalabokidis, “Neural-network time-series analysis of MODIS EVI for post-fire vegetation regrowth,” ISPRS Int. J. Geo-Inf., vol. 7, no. 11, 2018, Art. no. 420.
- [61] E. A. L. Salas and G. M. Henebry, “A new approach for the analysis of hyperspectral data: Theory and sensitivity analysis of the moment distance method,” Remote Sens., vol. 6, no. 1, pp. 20–41, 2014.
- [62] T. Tieleman, “Lecture 6.5-rmsprop: Divide the gradient by a running average of its recent magnitude,” COURSERA: Neural Networks for Machine Learning, vol. 4, no. 2, p. 26, 2012.
- [63] S. P. Healey et al., “Mapping forest change using stacked generalization: An ensemble approach,” Remote Sens. Environ., vol. 204, pp. 717–728, 2018, doi: 10.1016/j.rse.2017.09.029.
- [64] J. Liu, J. Heiskanen, E. E. Maeda, and P. K. E. Pellikka, “Burned area detection based on Landsat time series in savannas of southern Burkina Faso,” Int. J. Appl. Earth Observ. Geoinform., vol. 64, pp. 210–220, 2018, doi: 10.1016/j.jag.2017.09.011.
- [65] J. Liu, E. E. Maeda, D. Wang, and J. Heiskanen, “Sensitivity of spectral indices on burned area detection using Landsat time series in Savannas of Southern Burkina Faso,” Remote Sens., vol. 13, no. 13, 2021, Art. no. 2492, doi: 10.3390/rs13132492.
- [66] D. Stroppiana, M. Boschetti, P. Zaffaroni, and P. A. Brivio, “Analysis and interpretation of spectral indices for soft multicriteria burned-area mapping in Mediterranean regions,” IEEE Geosci. Remote Sens. Lett., vol. 6, no. 3, pp. 499–503, Jul. 2009, doi: 10.1109/lgrs.2009.2020067.
- [67] A. Bastarrika, E. Chuvieco, and M. P. Martín, “Mapping burned areas from Landsat TM/ETM+ data with a two-phase algorithm: Balancing omission and commission errors,” Remote Sens. Environ., vol. 115, no. 4, pp. 1003–1012, 2011, doi: 10.1016/j.rse.2010.12.005.
- [68] E. Chuvieco, G. Ventura, M. P. Martín, and I. Gómez, “Assessment of multitemporal compositing techniques of MODIS and AVHRR images for burned land mapping,” Remote Sens. Environ., vol. 94, no. 4, pp. 450–462, 2005, doi: 10.1016/j.rse.2004.11.006.
- [69] J. Liu, D. Wang, E. E. Maeda, P. K. E. Pellikka, and J. Heiskanen, “Mapping cropland burned area in northeastern China by integrating Landsat time series and multi-harmonic model,” Remote Sens., vol. 13, no. 24, 2021, Art. no. 5131, doi: 10.3390/rs13245131.
- [70] Q. Li, R. Zhong, X. Du, and Y. Du, “TransUNetCD: A hybrid transformer network for change detection in optical remote-sensing images,” IEEE Trans. Geosci. Remote Sens., vol. 60, 2022, Art. no. 5622519, doi: 10.1109/TGRS.2022.3169479.
- [71] S. T. Seydi and M. Sadegh, “Improved burned area mapping using monotemporal Landsat-9 imagery and convolutional shift-transformer,” Measurement, vol. 216, 2023, Art. no. 112961, doi: 10.1016/j.measurement.2023.112961.
- [72] M. Wu, Q. Huang, T. Sui, B. Peng, and M. Yu, “A remote sensing spectral index guided bitemporal residual attention network for wildfire burn severity mapping,” IEEE J. Sel. Topics Appl. Earth Observ. Remote Sens., vol. 17, pp. 17187–17206, 2024, doi: 10.1109/JSTARS.2024.3460531.
- [73] M. Sdraka et al., “FLOGA: A machine-learning-ready dataset, a benchmark, and a novel deep learning model for burnt area mapping with Sentinel-2,” IEEE J. Sel. Topics Appl. Earth Observ. Remote Sens., vol. 17, pp. 7801–7824, 2024, doi: 10.1109/JSTARS.2024.3381737.
- [74] M. O. Román et al., “Continuity between NASA MODIS collection 6.1 and VIIRS collection 2 land products,” Remote Sens. Environ., vol. 302, 2024, Art. no. 113963, doi: 10.1016/j.rse.2023.113963.

## 作者简介

Yunhao Li 在中国地质大学（北京）人工智能学院攻读地理信息科学理学学士学位。其研究兴趣包括植被遥感、遥感大数据和人工智能。

Jinxiu Liu 于 2013 年在北京师范大学取得地理信息系统硕士学位，2017 年在芬兰赫尔辛基大学取得地理学博士学位。她现任中国地质大学（北京）人工智能学院副教授，研究兴趣包括利用密集卫星数据进行时间序列分析和植被遥感。

Eduardo Eiji Maeda 于 2008 年在巴西圣若泽杜斯坎普斯的国家空间研究院（INPE）取得遥感硕士学位，2011 年在芬兰赫尔辛基大学取得地理学博士学位。

Xuecao Li 于 2012 年在广州中山大学取得地理信息科学理学学士学位，2016 年在北京清华大学取得生态学博士学位。现任北京的学院教授，已在国际期刊发表 120 余篇文章。其研究兴趣包括土地利用与覆盖变化和建模、全球环境变化及可持续发展。

Petri Pellikka 获德国慕尼黑大学地理遥感博士学位，并于 1998 年获芬兰奥卢大学博士学位。自 2002 年起，他任赫尔辛基大学地球科学与地理系地理信息学教授，2010 年起为芬兰科学与文学院院士。他领导地球变化观测实验室，关注土地变化的成因及其对气候、水资源、生物多样性和生计的影响。他还研究如何使用遥感和其他地理空间数据检测土地覆盖变化，重点关注非洲。

Janne Heiskanen 于 2003 年在芬兰图尔库大学获地理学硕士学位，2008 年在赫尔辛基大学获地理学博士学位。他现任赫尔辛基大学地球科学与地理系及芬兰气象研究所研究员，研究兴趣包括植被参数、土地覆盖变化、水循环和碳循环的遥感研究。
