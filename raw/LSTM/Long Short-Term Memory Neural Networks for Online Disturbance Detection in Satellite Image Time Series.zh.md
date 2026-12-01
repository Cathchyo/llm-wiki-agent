# 用于卫星影像时间序列在线扰动检测的长短期记忆神经网络

**技术简报**

Yun-Long Kong, Qingqing Huang, Chengyi Wang, Jingbo Chen, Jiansheng Chen, Dongxu He

中国科学院遥感与数字地球研究所，中国北京 100101

kongyl@radi.ac.cn (Y.-L.K.), wangcy@radi.ac.cn (C.W.), chenjb@radi.ac.cn (J.C.), chenjs@radi.ac.cn (J.C.), hedx@radi.ac.cn (D.H.)

**通讯作者** Qingqing Huang，huangqq@radi.ac.cn，+86-10-6484-7442

2017 年 12 月 27 日收稿。2018 年 3 月 12 日录用。2018 年 3 月 13 日发表。

*Remote Sensing* 2018, 10, 452. DOI 10.3390/rs10030452.

## 摘要

卫星影像时间序列（SITS）包含丰富的时间信息。通过分析这类数据，可以探索研究对象的变化规律。地表的自然变化相对缓慢，且具有明显的规律。火灾、洪水、植物病虫害等自然事件，以及毁林、城市化等人类活动，会打破这一规律，造成较为显著的地表变化。这类事件通常称为扰动。然而，SITS 同时包含扰动、物候变化和遥感数据噪声的信息，因而难以从中检测生态系统扰动。本文提出一种基于长短期记忆网络（LSTM）的 SITS 在线扰动检测框架。首先，利用历史 SITS 训练 LSTM 网络，然后用训练好的网络预测新的时间序列数据，最后将预测值与实际观测值进行比较，以明显偏差识别扰动。利用中分辨率成像光谱仪的 16 天合成产品（MOD13Q1）开展的实验表明，该方法可有效、稳定地实现在线扰动检测。

**关键词** 长短期记忆、LSTM、循环神经网络、RNN、在线扰动检测、卫星影像时间序列、SITS

## 1. 引言

近年来，长时间序列遥感数据分析受到广泛关注。研究人员利用多时相遥感影像构建时间序列，并用时间序列分析方法开展变化检测 [1]。时间序列分析是数据挖掘的一个重要研究方向，已成功应用于经济学、医学、气象学、语音识别和视频分析等领域 [2–6]。在遥感领域，各国研究人员已将卫星影像时间序列（SITS）用于自然物候、景观、灾害和农业等方面的动态监测 [7–10]。

按检测目标划分，SITS 变化检测技术可分为两类 [11]。（1）检测土地覆盖或土地利用类型变化的方法。（2）检测突发、意外事件引起的异常信息的方法。后一类方法用于检测毁林、火灾、植物病虫害等突发事件引起的骤变，这类变化也称为扰动 [12]。扰动检测依靠识别时间序列曲线中的异常。按时效性划分，时间序列异常检测方法有离线和在线两类 [13]。离线检测假定整条时间序列已存在，通过检测序列特征的变化识别异常子序列。在线检测力求以最短延迟发现异常，因此属于实时或近实时检测。对扰动检测而言，在线检测的优势在于，许多情况下需要及时发现异常以便迅速采取应对措施，例如应对野火和洪水。

多种用于在线变化检测的时间序列分析算法已成功应用于 SITS，包括累积和（CUSUM）[14]、差分自回归移动平均（ARIMA）[15]、加权移动平均（EWMA）[16]、支持向量机（SVM）[17]、随机森林（RF）[17,18]、隐马尔可夫模型（HMM）[19]、季节与趋势加性分解断点检测（BFAST）[12] 等。

近年来深度学习发展迅速，并越来越多地应用于时间序列分析 [20]。深度学习通过串联多个处理层，学习不同抽象层次的数据特征或表示 [21]。深度学习只需少量先验假设，甚至无需先验假设，即可从非线性、高维数据中发现复杂结构的规律。它对离群值、缺失数据和噪声具有鲁棒性 [22]。在深度学习模型中，循环神经网络（RNN）在网络单元的结构设计中引入了序列概念，因此更适合分析时间序列 [23]。然而，梯度消失和梯度爆炸使传统 RNN 难以捕捉长时间序列中的信息 [24]。为克服这一困难，研究者提出具有特殊隐藏单元的长短期记忆网络（LSTM），用于学习跨越较长时段的时间序列 [25]。凭借记住长序列信息的能力，LSTM 已在语音识别、视频分析和生物学等领域得到成功应用 [26–28]。

LSTM 也已应用于遥感领域。Wu 和 Prased [29] 将卷积 RNN 用于高光谱数据分类。Rubwurm 和 Korner [30] 基于 LSTM 从 SITS 提取时间特征，取得了优异的分类精度。Lyu 等 [31] 提出了一种利用 SITS 进行土地覆盖变化离线检测的方法。You 等 [32] 利用 LSTM 的时间序列预测能力，提出了一个基于 SITS 的作物产量预测框架。预测方法适合在线变化检测，但 LSTM 在 SITS 在线扰动检测中的应用仍不充分。

本研究提出一种基于 LSTM 的 SITS 在线扰动检测框架。我们用历史时间序列训练 LSTM 网络，再用训练好的网络预测新数据。通过比较预测数据与实际观测数据，可以逐像元、按时间顺序发出异常告警。根据检测结果，可以实时评估扰动的时间和空间范围。我们将所提框架应用于一项具有挑战性的 SITS 森林火灾检测案例。实验表明，这种方法能够取得良好的检测效果。

第 2 节介绍实验数据，并详述基于 LSTM 的框架。第 3 节展示实验结果，第 4 节讨论实验结果，第 5 节给出结论。

## 2. 材料与方法

本节详细介绍基于 LSTM 的 SITS 在线扰动检测框架。第 2.1 节介绍用于说明流程和检验框架性能的案例，第 2.2 节说明算法步骤。

### 2.1. 案例研究

森林火灾是一种典型的扰动，因此选用森林火灾数据验证所提方法。案例研究对象是 2009 年发生在中国黑龙江省伊南河林场附近（东经 128°30′、北纬 48°40′）的特大森林火灾（图 1）。火灾始于 2009 年 4 月 27 日。

图 2 展示了三个时点的林场假彩色影像，由 Landsat 专题制图仪（TM）的第 4、3、2 波段数据合成。图 2a 为火灾前的林场影像。图 2b 为火灾发生约一个月后的影像，可见明显的火烧痕迹。图 2c 为火灾发生约五个月后的影像。大气条件、太阳高度角和观测角度等成像条件的差异造成了这些影像的色彩差异。图 2 展示了这场森林火灾的变化过程。火灾造成了严重破坏，植被在火灾后迅速恢复。

用来检验框架的火灾实验数据来自中分辨率成像光谱仪（MODIS）陆地产品 MOD13Q1。该产品为植被指数最大值的 16 天合成数据，空间分辨率为 250 m。本研究使用 2001 年 1 月 1 日至 2009 年 12 月 31 日期间 h26v04 分块的 207 景 MOD13Q1 影像，每年 23 景。我们利用这些数据计算了全球环境监测指数（GEMI）[33]，并将数据统一转换为以 WGS 84 椭球为基准的通用横轴墨卡托（UTM）投影第 52 北带。沿时间轴堆叠这些影像后，每个像元都对应一条含 207 个时间步的 GEMI 时间序列。我们对每条序列运行基于 LSTM 的扰动检测算法，由逐像元的检测结果生成空间结果，即火烧迹地分布图。

### 2.2. 方法

第 2.2.1 节介绍 LSTM。基于 LSTM 网络的在线扰动检测框架由训练（第 2.2.2 节）、预测（第 2.2.3 节）和检测（第 2.2.4 节）组成。

#### 2.2.1. 长短期记忆（LSTM）

相比传统深度神经网络，RNN 的一项改进是将隐藏层设计为连续的循环结构（图 3 左侧）。沿时间轴展开这一结构，可以得到神经元单元序列在输入时间序列各个离散时间步上的输出（图 3 右侧）。这种结构使 RNN 能够捕捉输入序列先前元素中蕴含的历史信息，并将其保留一段时间 [24]。

图 3 为 RNN 的示意图。记忆状态向前传递的过程可用以下公式表示。

$$
h_t = \sigma(Wx_t + Uh_{t-1} + b^{(h)}) \tag{1}
$$

$$
o_t = \sigma(Vh_t + b^{(o)}) \tag{2}
$$

其中，$x_t$ 为输入向量，$h_{t-1}$ 为 RNN 上一时刻的隐藏状态，$h_t$ 为与 $x_t$ 对应的隐藏状态，$o_t$ 为输出向量，$W$、$U$ 和 $V$ 为权重矩阵，$b$ 为偏置向量，$\sigma$ 为激活函数。

RNN 的结构使其能够根据当前时间步的输入预测下一时间步的数据。然而，对长时间序列使用反向传播训练 RNN 有一定困难。反向传播的梯度在每个时间步上的放大或缩小会逐步累积，经过许多时间步后会导致梯度爆炸或消失 [24]。长短期记忆机制旨在克服这一困难，使 RNN 具备长期记忆能力 [25]。LSTM 在隐藏层使用一种特殊的隐藏单元（LSTM 单元）替代简单的 RNN 单元（图 3 中的绿色节点 $h$），使网络能够长期保留输入信息。

本研究使用文献 [34] 所描述的 LSTM 单元。其结构见图 4，包含遗忘门（$f_t$）、输入门（$i_t$）、输入调制门（$m_t$）、输出门（$o_t$）、记忆状态（$c_t$）和隐藏状态（$h_t$）。各门的计算见下列公式。

$$
f_t = \sigma(W^{(f)}x_t + U^{(f)}h_{t-1} + b^{(f)})\quad \text{(遗忘门)} \tag{3}
$$

$$
i_t = \sigma(W^{(i)}x_t + U^{(i)}h_{t-1} + b^{(i)})\quad \text{(输入门)} \tag{4}
$$

$$
m_t = \tanh(W^{(m)}x_t + U^{(m)}h_{t-1} + b^{(m)})\quad \text{(输入调制门)} \tag{5}
$$

$$
o_t = \sigma(W^{(o)}x_t + U^{(o)}h_{t-1} + b^{(o)})\quad \text{(输出门)} \tag{6}
$$

其中，$x_t$ 为输入向量，$h_{t-1}$ 是 LSTM 网络上一时刻的隐藏状态，$W$ 和 $U$ 为权重矩阵，$\sigma$ 为逻辑 sigmoid 函数，$\tanh$ 为双曲正切函数，$b$ 为偏置向量。根据这些门的输出，可计算记忆状态（$c_t$）和隐藏状态（$h_t$）。

$$
c_t = i_t \cdot m_t + f_t \cdot c_{t-1} \tag{7}
$$

$$
h_t = o_t \cdot \tanh(c_t) \tag{8}
$$

其中，$\cdot$ 表示两个向量逐元素相乘。记忆状态（$c_t$）包含两部分。（1）经遗忘门（$f_t$）调节的上一时刻记忆状态（$c_{t-1}$）的信息。（2）经输入调制门（$m_t$）调节的当前输入（$x_t$）和上一时刻隐藏状态（$h_{t-1}$）的信息。遗忘门（$f_t$）使 LSTM 能够有选择地遗忘先前的记忆（$c_{t-1}$）。输入门（$i_t$）控制 LSTM 对当前输入的接纳程度。输入调制门（$m_t$）对输入门（$i_t$）的信息进行调节。输出门（$o_t$）控制从记忆状态（$c_t$）传递到隐藏状态（$h_t$）的信息。

LSTM 网络是由 LSTM 单元组成的循环神经网络，可以学习长时间序列的波动规律并据此预测。

#### 2.2.2. 使用 SITS 训练 LSTM

本研究使用第 2.1 节所述的 SITS 训练 LSTM 网络。堆叠影像中，每个像元沿时间轴对应一条一维 GEMI 时间序列，分别用每条序列独立训练一个 LSTM 网络。为了在线检测扰动，将包含 207 个时间步（2001 年 1 月 1 日至 2009 年 12 月 31 日）的序列分为两部分。（1）前 184 个时间步（2001 年 1 月 1 日至 2008 年 12 月 31 日）构成长历史时间序列，用作 LSTM 的训练输入。（2）最后 23 个时间步（2009 年 1 月 1 日至 2009 年 12 月 31 日）构成测试时间序列，用于验证 LSTM 的预测结果并检测异常。

采用文献 [35] 建议的滑动时间窗口方法，从单条历史 SITS 获取多个训练样本。对于有 $n$ 个时间步的序列 $(x_1,x_2,\ldots,x_n)$，若窗口长度为 $l$（$l<n$），则第一个样本以子序列 $(x_1,x_2,\ldots,x_l)$ 为输入，以 $x_{l+1}$ 为输出。窗口每次向前滑动一个时间步，生成一个训练样本。窗口内的子序列 $(x_{t-l},\ldots,x_{t-2},x_{t-1})$ 对应下一时间步的输出 $x_t$。这样可获得 $n-l+1$ 个用于训练 LSTM 网络的样本。本研究在 LSTM 的隐藏层加入丢弃率为 0.5 的 dropout 层，以防止过拟合 [36]。训练还采用均方误差（MSE）损失函数和均方根传播（RMSprop）优化器 [37]。

#### 2.2.3. 使用训练后的 LSTM 进行预测

根据上一节所述的训练方法，LSTM 每次只能预测一个时间步。使用长度为 $l$ 的滑动时间窗口时，以序列 $(x_{t-l+1},\ldots,x_{t-1},x_t)$ 为输入，预测输出 $y_{t+1}$。

要预测未来第 $n$ 个时间步，可采用迭代策略，将先前各步的预测输出纳入下一步的输入序列。因此，预测 $y_{t+n}$ 时使用的输入序列为 $(x_{t+n-l},\ldots,x_t,y_{t+1},\ldots,y_{t+n-1})$。

本研究分别实现并比较了单步预测和多步预测。

#### 2.2.4. 在线扰动检测

若发生扰动，其对地面的影响会体现为 SITS 的相应变化。因此，出现异常时，实际观测数据会明显偏离呈现规律性波动的预测数据。本研究为预测值与观测值之间的偏差设定阈值，用于检测可能的异常。

噪声也可能触发异常告警。为减少误报，可以使用新获得的观测数据核验已检测到的异常。扰动对地表的影响通常持续较长时间，可达数月或数年。因此，如果预测数据与新观测数据的偏差连续超过阈值，就可以确认确实发生了扰动。减少误报的代价是降低检测的时效性。

## 3. 结果

本节将第 2.2 节所述框架应用于案例数据，以检验方法的有效性。首先使用一条 GEMI 时间序列示例说明检测流程（第 3.1 节），然后对第 2.1 节所述堆叠影像中的 SITS 逐像元应用该方法，生成空间检测结果（第 3.2 节）。

### 3.1. SITS 中的森林火灾检测

我们用一条受到火灾影响的 GEMI 时间序列说明检测过程。为了更清晰地展示过程，采用合成时间序列代替单像元 SITS。首先在火烧迹地内选取一个 10 × 10 像元窗口，获得 100 个像元各自对应的受火灾影响的时间序列。然后，在每个时间步对这 100 条时间序列取平均值，生成一条均值时间序列。图 5 所示的合成序列是一条噪声较少的典型火灾影响下的 GEMI 时间序列，覆盖 2001 至 2009 年。2001 至 2008 年的历史序列（图 5 蓝线）用于训练 LSTM 网络，2009 年的 GEMI 实际观测序列（图 5 红线）用于检测火灾。

作为植被指数，GEMI 在一年中具有明显的季节变化规律。要用 LSTM 进行准确预测，就需要充分学习这一季节规律。采用滑动时间窗口训练时，窗口长度应覆盖一个季节变化周期。本案例的 16 天合成数据每年有 23 个时间步，因此用长度为 23 个时间步的滑动窗口训练 LSTM。如第 2.2.3 节所述，LSTM 通常预测下一时间步的数据，也可以通过迭代预测多个时间步。本研究同时测试并比较了单步预测与多步预测。图 6 展示了 LSTM 使用 2001 至 2008 年时间序列（图 5）得到的预测结果。红线表示单步预测，黄线表示使用第 2.2.3 节所述方法得到的 23 步预测，蓝线表示实际观测数据。两种预测方法的结果相似。随着时间步推进，单步预测受实际数据调整，逐渐接近实际数据。不过，本案例的实际数据中含有火灾造成的异常，影响了单步预测，使预测曲线的波峰提前出现。因此，23 步预测避免了异常数据的影响，更能反映季节性波动规律。

火灾、虫害和毁林等森林扰动都会使植被指数下降。因此，时间序列中的 GEMI 骤降可用于检测扰动。如果 GEMI 观测值比预测值低，且差值超过阈值，则触发扰动告警。考虑到这场森林火灾的影响较强，本研究将阈值设为 0.1，约为训练后 LSTM 网络平均绝对误差的 1.5 倍。图 7 展示了 GEMI 示例序列的检测结果。图 7a 和图 7b 中，偏差均从第 9 个时间步开始超过阈值，因此两种预测方法都在第 9 个时间步检测到扰动。可以利用更多观测数据进一步核实这一扰动。

我们利用辅助数据进一步核实了检测到的扰动。研究区的森林火灾始于 2009 年 4 月 27 日，对应第 8 个时间步（4 月 23 日至 5 月 8 日）。检测结果将火灾定位在 2009 年第 9 个时间步（5 月 9 日至 5 月 24 日），比实际起火时间滞后一个时间步（16 天）。MOD13Q1 数据按植被指数最大值合成，且按文中所述，火灾发生在第 8 个时间步所覆盖时段的后期。因此，第 8 个时间步的合成值可能取自火灾发生前，导致检测到的扰动时间滞后于实际扰动时间。该方法的时间精度因而受到时间序列合成方法和原始数据时间分辨率的限制。

### 3.2. 空间应用

将第 3.1 节所述流程逐像元应用于第 2.1 节所述的 MODIS 数据，生成了检测到的火烧迹地分布图。

由于缺少能确定火灾准确空间范围的地面真值数据，我们使用一景 Landsat TM 影像识别火灾范围，以验证检测结果。该影像摄于 2009 年 5 月 23 日。通过目视解译，选取火烧面积指数（BAI）[38] 小于 1.15 的像元，生成漏检误差较低的火烧迹地分布图。随后用目视解译进行人工修订，以减少误检。用于验证的影像共识别出 769.95 km² 的火烧迹地。

分别将本方法检测到的火烧迹地和验证影像中的火烧迹地矢量化，再叠加比较两张矢量图。比较结果见图 8a 和图 8b。红色表示正确检出的区域（实际火烧迹地）。黄色表示本研究提出的算法检出、半自动解译法未检出的区域（误检的火烧迹地）。橙色表示验证影像识别出、基于 LSTM 的算法未检出的区域（漏检的火烧迹地）。

此外，我们还实现了一种基于 BFAST [12] 预测的检测方法，以便与所提方法比较。BFAST 是专门为 SITS 变化检测（包括扰动检测）设计的算法，表现优良。基于 BFAST 的检测结果也用 Landsat TM 验证影像进行了验证（图 8c）。

上述方法的验证结果见表 1。

基于 LSTM 单步预测的检测结果与验证影像的对比见图 8a。LSTM 单步预测方法共检测到 838.75 km² 的火烧迹地，其中正确检出的面积为 529.61 km²。正确检出率为 68.8%，误检率为 36.9%，总体检测精度为 85.3%。

另一份检测图来自 LSTM 的 23 步预测。该方法检测到 860.88 km² 的火烧迹地。与目视解译影像相比，正确检出的面积为 550.21 km²。总体精度为 85.9%，火烧迹地检出率为 71.5%，误检率为 36.1%。比较结果见图 8b。

基于 BFAST 的方法检测到 827.38 km² 的火烧迹地。与验证影像相比，正确检出率为 70.5%，正确检出的面积为 542.60 km²，误检率为 34.4%，总体检测精度为 86.3%。

## 4. 讨论

除方法本身带来的误差外，TM 影像的目视误判、MODIS 数据较粗的空间分辨率以及影像配准误差也会引入误差。对于在线检测，较高的误报率是可以接受的。基于 LSTM 的检测结果表明发生了严重扰动，可以据此发出明确的告警。后续可利用更多观测数据进行后处理，获得更精确的评估。

对两种基于 LSTM 的检测方法的评估表明，多步预测在扰动检测中的表现优于单步预测。单步预测不断受到观测数据的影响。多步预测则更多地反映从历史数据中学到的波动规律，有利于发现异常。

基于 LSTM 多步预测的检测方法与基于 BFAST 的检测方法精度相近。LSTM 方法的正确检出率略高，BFAST 方法的总体检测精度更高、误检率更低。BFAST 通过监测结构性变化来检测扰动 [12]。使用更多观测数据检测结构性变化，有助于减少误报。然而，在本研究中，植被的快速恢复减弱了火灾在 GEMI 时间序列中引起的结构性变化，也影响了 BFAST 的正确检出。

基于 BFAST 的在线扰动检测在本案例中表现良好。BFAST 使用三角函数拟合季节分量，能够有效检测季节变化背景下的扰动，但适用范围限于有植被覆盖的区域 [12]。对于季节规律不明显的 SITS，例如水体观测序列，BFAST 的效果欠佳。LSTM 也能学习和预测不具备季节规律的时间序列 [22]，因此基于 LSTM 的方法有望获得更广泛的应用。图 9 展示了一条 2009 年水体时间序列的观测和预测结果。蓝线代表实际观测数据，其变化规律难以用三角函数拟合，因此基于 BFAST 的预测结果（红线）并不理想。黄线代表基于 LSTM 的预测，其变化规律与实际观测数据相似。

结合 SITS 扰动检测中仍存在的问题以及 LSTM 的其他能力，可以从以下几个方面开展后续研究。

（1）所提方法假定历史数据不含扰动，这一假设限制了方法的应用。如果训练序列覆盖期间发生了扰动，就会影响 LSTM 网络训练，进而降低预测精度。BFAST 提供了选择无扰动训练序列和检测同一时间序列中多次扰动的策略。结合这些策略有助于提高基于 LSTM 的算法的检测能力和精度。

（2）本研究采用 MOD13Q1 数据，因为它能提供时间间隔均匀、无效数据较少的时间序列。本案例中火后植被恢复迅速，采用 16 天内的植被指数最大值增加了检测难度。使用不同空间分辨率的数据（如 30 m 的 Landsat 影像）和不同时间分辨率的数据（如每日 MODIS 数据），可拓宽 LSTM 的适用范围。然而，遥感影像常受云和噪声影响，剔除这些数据会使 SITS 出现缺测。从高空间分辨率或高时间分辨率的影像中取得无缺测的 SITS 较为困难。许多算法无法分析存在缺测的时间序列，而 LSTM 可以从含缺测的训练序列中学习。因此，本方法有望扩展到使用不等时间间隔的 SITS 检测扰动，有助于利用更高空间分辨率和时间分辨率的数据开展扰动检测。

（3）本研究的方法仅使用了 SITS 中的时间信息。对单条时间序列进行扰动检测时，精度容易受到随机噪声影响。遥感影像包含丰富的空间信息，引入空间信息有助于提高检测稳定性。一种做法是利用相邻像元构建多维时间序列。LSTM 具备学习和预测高维数据的能力，后续可研究利用多维 SITS 检测扰动。

## 5. 结论

本文提出了一种将 LSTM 神经网络用于 SITS 在线扰动检测的方法。该方法利用 LSTM 根据历史时间序列预测新数据，再比较实际观测值和预测结果以检测扰动。以森林火灾检测为例，验证结果表明该方法有效。基于 LSTM 的多步预测比单步预测表现更好，因此作者建议采用多步预测。

凭借 LSTM 的适应性和鲁棒性，该方法可以扩展到不同类型的时间序列分析。根据具体目标，也可将该方法调整后用于不同空间或时间分辨率的遥感数据。

## 致谢

本研究由中国国家重点研发计划（项目编号 2016YFB0502503）、中国科学院遥感与数字地球研究所“一三五”战略规划（项目编号 Y7SG0800CX）和国家科技重大专项（项目编号 30-Y20A04-9001-17/18、21-Y20A06-9001-17/18）共同资助。

## 作者贡献

Yun-Long Kong 提出研究构想并撰写初稿。Qingqing Huang 指导研究，并审阅和编辑稿件。Chengyi Wang 和 Jingbo Chen 开展实验并分析数据。Jiansheng Chen 和 Dongxu He 负责数据收集与检查。所有作者均阅读并批准了最终稿件。

## 利益冲突

作者声明无利益冲突。

## 参考文献

1. Boriah, S. Time Series Change Detection: Algorithms for Land Cover Change. Ph.D. Thesis, University of Minnesota, Minneapolis, MN, USA, 2010.
2. Lahmiri, S. A variational mode decompoisition approach for analysis and forecasting of economic and financial time series. Expert Syst. Appl. 2016, 55, 268–273. [CrossRef]
3. Sharon, I.; Morowitz, M.J.; Thomas, B.C.; Costello, E.K.; Relman, D.A.; Banfield, J.F. Time series community genomics analysis reveals rapid shifts in bacterial species, strains, and phage during infant gut colonization. Genome Res. 2013, 23, 111–120. [CrossRef] [PubMed]
4. Rheinwalt, A.; Boers, N.; Marwan, N.; Kurths, J.; Hoffmann, P.; Gerstengarbe, F.W.; Werner, P. Non-linear time series analysis of precipitation events using regional climate networks for Germany. Clim. Dyn. 2016, 46, 1065–1074. [CrossRef]
5. Audhkhasi, K.; Osoba, O.; Kosko, B. Noisy Hidden Markov Models for Speech Recognition. Int. Jt. Conf. Neural Netw. 2013, 2738–2743. [CrossRef]
6. Chattopadhyay, C.; Maurya, A. Multivariate time series modeling of geometric features of spatio-temporal volumes for content based video retrieval. Int. J. Multimed. Inf. Retr. 2014, 3, 15–28. [CrossRef]
7. Zhang, X.; Friedl, M.A.; Schaaf, C.B.; Strahler, A.H.; Hodges, J.C.F.; Gao, F.; Reed, B.C.; Huete, A. Monitoring vegetation phenology using MODIS. Remote Sens. Environ. 2003, 84, 471–475. [CrossRef]
8. Gómez, C.; White, J.C.; Wulder, M.A. Optical remotely sensed time series data for land cover classification: A review. ISPRS J. Photogramm. Remote Sens. 2016, 116, 55–72. [CrossRef]
9. Kuenzer, C.; Guo, H.; Huth, J.; Leinenkugel, P.; Li, X.; Dech, S. Flood mapping and flood dynamics of the mekong delta: ENVISAT-ASAR-WSM based time series analyses. Remote Sens. 2013, 5, 687–715. [CrossRef]
10. Bellón, B.; Bégué, A.; Seen, D.L.; de Almeida, C.A.; Simões, M. A remote sensing approach for regional-scale mapping of agricultural land-use systems based on NDVI time series. Remote Sens. 2017, 9, 600. [CrossRef]
11. Verbesselt, J.; Hyndman, R.; Newnham, G.; Culvenor, D. Detecting trend and seasonal changes in satellite images time series. Remote Sens. Environ. 2010, 114, 106–115. [CrossRef]
12. Verbesselt, J.; Zeileis, A.; Herold, M. Near real-time disturbance detection using satellite image time series. Remote Sens. Environ. 2012, 123, 98–108. [CrossRef]
13. Zhu, Z. Change detection using landsat time series: A review of frequencies, preprocessing, algorithms, and applications. ISPRS J. Photogramm. Remote Sens. 2017, 130, 370–384. [CrossRef]
14. Grobler, T.L.; Ackermann, E.R.; Van Zyl, A.J.; Olivier, J.C.; Kleynhans, W.; Salmon, B.P. Using page’s cumulative sum test on MODIS time series to detect land-cover changes. IEEE Geosci. Remote Sens. Lett. 2013, 10, 332–336. [CrossRef]
15. Han, P.; Wang, P.X.; Zhang, S.Y.; Zhu, D.H. Drought forecasting based on the remote sensing data using ARIMA models. Math. Comput. Model. 2010, 51, 1398–1403. [CrossRef]
16. Fang, Y.; Ganguly, A.R.; Singh, N.; Vijayaraj, V.; Feierabend, N.; Potere, D.T. Online change detection: Monitoring land cover from remotely sensed data. In Proceedings of the Sixth IEEE International Conference on Data Mining Workshops, Hong Kong, China, 18–22 December 2006.
17. Yu, P.S.; Yang, T.C.; Chen, S.Y.; Kuo, C.M.; Tseng, H.W. Comparison of random forests and support vector machine for real-time radar-derived rainfall forecasting. J. Hydrol. 2017, 552, 92–104. [CrossRef]
18. Belgiu, M.; Drăgu, L. Random forest in remote sensing: A review of applications and future directions. ISPRS J. Photogramm. Remote Sens. 2016, 114, 24–31. [CrossRef]
19. Yuan, Y.; Meng, Y.; Lin, L.; Sahli, H.; Yue, A.; Chen, J.; Zhao, Z.; Kong, Y.; He, D. Continuous change detection and classification using hidden Markov model: A case study for monitoring urban encroachment onto farmland in Beijing. Remote Sens. 2015, 7, 15318–15339. [CrossRef]
20. Längkvist, M.; Karlsson, L.; Loutfi, A. A review of unsupervised feature learning and deep learning for time-series modeling. Pattern Recognit. Lett. 2014, 42, 11–24. [CrossRef]
21. Lecun, Y.; Bengio, Y.; Hinton, G. Deep learning. Nature 2015, 521, 436–444. [CrossRef] [PubMed]
22. Ma, X.; Tao, Z.; Wang, Y.; Yu, H.; Wang, Y. Long short-term memory neural network for traffic speed prediction using remote microwave sensor data. Transp. Res. Part C Emerg. Technol. 2015, 54, 187–197. [CrossRef]
23. Elman, J. Finding structure in time. Cogn. Sci. 1990, 14, 179–211. [CrossRef]
24. Bengio, Y.; Simard, P.; Frasconi, P. Learning Long-Term Dependencies with Gradient Descent is Difficult. IEEE Trans. Neural Netw. 1994, 5, 157–166. [CrossRef] [PubMed]
25. Hochreiter, S.; Schmidhuber, J.J. Long short-term memory. Neural Comput. 1997, 9, 1–32. [CrossRef] [PubMed]
26. Zeyer, A.; Doetsch, P.; Voigtlaender, P.; Schlüter, R.; Ney, H. A Comprehensive Study of Deep Bidirectional LSTM RNNs for Acoustic Modeling in Speech Recognition. In Proceedings of the 2017 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP), New Orleans, LA, USA, 5–9 March 2017; pp. 3–7.
27. Lu, Y.; Lu, C. Online Video Object Detection using Association LSTM. In Proceedings of the 2017 IEEE International Conference on Computer Vision (ICCV), Venice, Italy, 22–29 October 2017; pp. 2344–2352.
28. Li, S.; Chen, J.; Liu, B. Protein remote homology detection based on bidirectional long short-term memory. BMC Bioinf. 2017, 18. [CrossRef] [PubMed]
29. Wu, H.; Prasad, S. Convolutional recurrent neural networks for hyperspectral data classification. Remote Sens. 2017, 9. [CrossRef]
30. Rubwurm, M.; Korner, M. Temporal Vegetation Modelling Using Long Short-Term Memory Networks for Crop Identification from Medium-Resolution Multi-spectral Satellite Images. In Proceedings of the IEEE Computer Society Conference on Computer Vision and Pattern Recognition Workshops, Honolulu, HI, USA, 21–26 July 2017; pp. 1496–1504.
31. Lyu, H.; Lu, H.; Mou, L. Learning a transferable change rule from a recurrent neural network for land cover change detection. Remote Sens. 2016, 8, 506. [CrossRef]
32. You, J.; Li, X.; Low, M.; Lobell, D.; Ermon, S. Deep Gaussian Process for Crop Yield Prediction Based on Remote Sensing Data. In Proceedings of the 31th AAAI Conference on Artificial Intelligence, San Francisco, CA, USA, 4–9 February 2017; pp. 4559–4565.
33. Pinty, B.; Verstraete, M.M. GEMI: A non-linear index to monitoring global vegetation from satellite. Vegetation 1992, 101, 15–20. [CrossRef]
34. Donahue, J.; Hendricks, L.A.; Rohrbach, M.; Venugopalan, S.; Guadarrama, S.; Saenko, K.; Darrell, T. Long-Term Recurrent Convolutional Networks for Visual Recognition and Description. IEEE Trans. Pattern Anal. Mach. Intell. 2017, 39, 677–691. [CrossRef] [PubMed]
35. Cheng, M.; Xu, Q.; Lv, J.; Liu, W.; Li, Q.; Wang, J. MS-LSTM: A multi-scale LSTM model for BGP anomaly detection. In Proceedings of the 2016 IEEE 24th International Conference on the Network Protocols (ICNP), Singapore, 8–11 November 2016; pp. 1–6.
36. Srivastava, N.; Hinton, G.; Krizhevsky, A.; Sutskever, I.; Salakhutdinov, R. Dropout: A Simple Way to Prevent Neural Networks from Overfitting. J. Mach. Learn. Res. 2014, 15, 1929–1958.
37. Mosca, A.; Magoulas, G.D. Training Convolutional Networks with Weight-wise Adaptive Learning Rates. In Proceedings of the ESANN 2017 proceedings, European Symposium on Artificial Neural Networks, Computational Intelligence and Machine Learning, Bruges, Belgium, 26–28 April 2017.
38. Chuvieco, E.; Martín, M.P.; Palacios, A. Assessment of different spectral indices in the red-near-infrared spectral domain for burned land discrimination. Int. J. Remote Sens. 2002, 23, 5103–5110. [CrossRef]

© 2018 版权归作者所有。被许可方为瑞士巴塞尔的 MDPI。本文为开放获取文章，按 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可条款发布。
