# 面向通用地理空间人工智能的基础模型

**预印本** arXiv:2310.18660v2 [cs.CV]，2023 年 11 月 8 日。

**作者** Johannes Jakubik<sup>1,‡</sup>, Sujit Roy<sup>3,†,‡</sup>, C. E. Phillips<sup>3,†</sup>, Paolo Fraccaro<sup>1,†</sup>, Denys Godwin<sup>4</sup>, Bianca Zadrozny<sup>1</sup>, Daniela Szwarcman<sup>1</sup>, Carlos Gomes<sup>1</sup>, Gabby Nyirjesy<sup>1</sup>, Blair Edwards<sup>1</sup>, Daiki Kimura<sup>1</sup>, Naomi Simumba<sup>1</sup>, Linsong Chu<sup>1</sup>, S. Karthik Mukkavilli<sup>1</sup>, Devyani Lambhate<sup>1</sup>, Kamal Das<sup>1</sup>, Ranjini Bangalore<sup>1</sup>, Dario Oliveira<sup>1</sup>, Michal Muszynski<sup>1</sup>, Kumar Ankur<sup>3</sup>, Muthukumaran Ramasubramanian<sup>3</sup>, Iksha Gurung<sup>3</sup>, Sam Khallaghi<sup>4</sup>, Hanxi (Steve) Li<sup>4</sup>, Michael Cecil<sup>4</sup>, Maryam Ahmadi<sup>4</sup>, Fatemeh Kordi<sup>4</sup>, Hamed Alemohammad<sup>4,5</sup>, Manil Maskey<sup>2</sup>, Raghu Ganti<sup>1</sup>, Kommy Weldemariam<sup>1,‡</sup>, Rahul Ramachandran<sup>2,‡</sup>

**作者单位**

1. IBM 研究院。
2. NASA 马歇尔太空飞行中心，美国阿拉巴马州亨茨维尔。
3. 阿拉巴马大学亨茨维尔分校地球系统科学中心，美国阿拉巴马州亨茨维尔。
4. 克拉克大学地理空间分析中心，美国马萨诸塞州伍斯特。
5. 克拉克大学地理学研究生院，美国马萨诸塞州伍斯特。

† 同等贡献。‡ 通信作者 johannes.jakubik@ibm.com、sujit.roy@nasa.gov、kommy@ibm.com、rahul.ramachandran@nasa.gov。

## 摘要

高度可适配、可复用的人工智能（AI）模型取得了显著进展，预计将对地球科学和遥感产生重要影响。基础模型先通过自监督学习在大规模无标签数据集上预训练，再用少量有标签数据针对不同下游任务微调。科研界越来越关注这种方法能否应用到自然语言处理以外的领域，从而有效构建能够利用多传感器数据的通用 AI 模型。本文提出一种首创框架，用于在大量地理空间数据上高效预训练和微调基础模型。我们用该框架创建了 Prithvi。这是一个基于 Transformer 的地理空间基础模型，使用 Harmonized Landsat-Sentinel 2（HLS）数据集中超过 1 TB 的多光谱卫星影像进行预训练。研究表明，该框架能够将 Prithvi 成功微调至多项此前基础模型研究尚未涉及的地球观测任务，包括多时相云遮挡缺口填补、洪水制图、野火过火区分割，以及多时相作物分割。我们详细评估了 Prithvi 预训练权重对下游任务的影响，并比较三种设置的学习曲线，即微调整个模型、只微调下游任务的解码器，以及不使用 Prithvi 预训练权重来训练模型。实验表明，与使用随机初始化权重相比，预训练模型可加快微调。预训练 Prithvi 在下游任务上的表现也能与当时的先进方法相比。例如，在多时相云缺口填补中，其结构相似性指数最多比条件生成对抗网络高 5 个百分点（或 5.7%）。由于地球观测领域的有标签数据有限，我们逐步减少可供微调的有标签数据以评估数据利用效率，并证明可以大幅减少数据而不影响模型准确率。含 1 亿参数的预训练模型及对应的微调流程已在 Hugging Face 上公开发布，作为对全球地球科学界的开源贡献[^hf]。

## 1 引言

随着可用数据量与人工智能（AI）模型规模不断增长，模型开发和训练的成本越来越高。这一点对由观测驱动的地球科学尤其重要。在遥感数据量庞大的今天，探索和处理无标签数据是研究面临的一大障碍。因此，人们越来越多地使用机器学习和深度学习，更高效地分析这些数据集。不过，绝大多数面向地球科学和遥感的 AI 模型仍采用监督式方法，需要成本可能很高的有标签数据 [1]。为特定任务构建的模型在空间和时间上的泛化能力也有限，每项应用往往都要重新建模 [1]。基础模型通过自监督学习在大规模无标签数据集上预训练，以应对这些问题。随后可利用较小的有标签数据集，将基础模型微调至多种下游任务。这种与具体任务无关的范式近期在自然语言处理等领域带来了新的性能水平和涌现行为。科研界因此越来越希望了解，如何在地球科学和遥感领域使用这一方法，构建能完成多种任务的通用模型。

本文提出首创的地理空间基础模型构建框架，旨在加快气候和可持续发展应用的开发与部署。框架提供分布式、可扩展的训练、微调和推理基础设施，并通过采样、预处理等智能数据发现操作直接连接地理空间数据源。图 1 概述了框架。我们用它训练了 Prithvi[^1]，这是一个使用 NASA Harmonized Landsat Sentinel-2（HLS）多光谱卫星测量数据的地理空间基础模型。预训练模型随后被微调至多项下游应用，例如多时相云缺口填补、洪水制图、过火区分割及多时相作物分割。为全面研究和评估模型表现，我们从地球科学 AI 的开发、影响及协作角度提出了若干关键研究问题。

**RQ1** 哪些因素对地球科学基础模型的设计和评估起关键作用？

**RQ2** 大量遥感数据可能包含不同生态系统和景观之间的重复信息，也存在云遮挡或传感器故障等采集过程固有的噪声。如何高效预训练基础模型，同时去除噪声并避免冗余？

**RQ3** 基础模型能否利用训练数据中的不同特征，泛化到不同地球科学领域，并用显著更少的有标签数据达到基准水平？

在本文下文，我们全面回答大规模自监督学习和基础模型背景下的这些地球科学 AI 问题。我们分享研究认识，并在 Hugging Face 上开放模型架构、预训练权重和推理服务，以推动 AI 在地球科学中的应用。

## 2 背景

基础模型是通用 AI 模型，利用大规模无标签数据进行自监督预训练，再面向不同下游任务微调。近年来，基础模型在自然语言处理 [2] 和计算机视觉任务 [3] 中被证明非常有效。近期研究常将图像与语言结合，构建多模态基础模型（例如 [4–6]）。这促使科研界考察这种方法能否推广到其他领域，并有效构建可利用文本和图像以外多种数据的通用 AI 模型，例如 [7–12]。关于天气和气候基础模型的更详细讨论，见我们的综述 [12]。虽然已有很多深度学习框架用于地球科学任务，这里只回顾与本文框架最相关的对照方法 [13, 14]。第一种是 Ronneberger 等人于 2015 年提出的卷积神经网络 U-Net [15]。U-Net 包含两个分支，一个负责特征提取，另一个负责上采样 [16]。在每一层级，采样分支将上一层输出与特征提取器对应层的输出融合。该架构已成功用于建筑物 [16] 和水体 [17] 等对象的分割，这些任务使用过可见光和高光谱影像。

掩蔽自编码器（MAE）[18] 旨在用部分观测重建原始信号。MAE 将影像划分为互不重叠的图块，随机保留部分图块并掩蔽其余图块，以减少冗余。其编码器基于视觉 Transformer（ViT）[19]，只处理可见图块，以提高计算效率。解码器利用编码后的可见图块和掩蔽标记重建图像，主要用于预训练。重建过程预测被掩蔽图块的像元值，以均方误差（MSE）衡量原始与重建影像之间的差异。MAE 的预训练设计高效，无需专门操作，为图像处理提供了一种新方法。

在地球科学领域，已有研究表明，最初面向计算机视觉的自监督学习方案可以调整后用于多光谱、多时相卫星影像的模型预训练 [7]。近期也有研究提出用于遥感的基础模型 [8, 9, 20]，并展示了一个十亿参数级模型 [10]。不过，这些模型聚焦于面向目标检测的基准数据集中的航空影像，仅使用红、绿、蓝可见光波段。它们忽略了卫星影像的地理空间、多光谱和时间特性，因而不适合大规模地球观测任务。Presto [21] 是较早在自监督预训练中引入这类数据的方法之一。Presto 面向轻量计算，参数量不到 100 万，约为 Prithvi 的百分之一。Presto 不对图块做卷积来应用空间图块之间的注意力。因此，Presto 的作者指出，对图像的预测「高度依赖图像子区域中是否存在对象，能够原生处理这类重要空间信息的模型可能更为适合」[21，第 17 页]。因此，我们认为 Presto 与 Prithvi 互补，在利用更长的卫星影像时间序列方面很有效。

因此，迄今科研人员通常使用为当前任务专门构建的监督学习模型。我们考察若干关于过火区识别、洪水制图和作物识别的研究，建立与 Prithvi 比较的基线，并说明地球科学界面临的挑战。

地球科学界关注过火区制图，用于追踪野火严重程度和农业用火的变化趋势，以及监测火后恢复。随机森林 [22, 23]、纹理和光谱分析 [24] 以及支持向量机 [25] 等机器学习技术易于实现，因而常用于地球科学，同时也有研究采用深度学习。仅用光学影像 [26] 或结合光学及雷达数据 [27] 训练的 U-Net 表现良好，最高 Kappa 和 F1 分别达到 0.9 和 0.84。此外，已有研究引入可缓解灾难性遗忘的持续学习机制，在获得新信息后微调模型，为预训练多任务模型的发展提供了先例 [27]。也有研究使用深度神经网络检测过火区，总体准确率达到 97%，但过火区漏检率达 30% [28]。

至少在 2006 年，深度学习就已用于洪水检测。当时有研究根据水文测站观测，利用人工神经网络检测夏威夷河流洪水 [29]。2015–2016 年间，研究者将深度学习与卫星遥感结合以检测洪水 [30, 31]。为缓解有标签数据不足，有研究引入堆叠稀疏自编码器 [30]，总体准确率为 85%–96%。随后，研究者构建 U-Net 架构，使用合成孔径雷达（SAR）[32]、光学影像 [33] 或两者结合 [34] 来检测洪水。结合 SAR 和光学影像时，总体准确率约为 95%，最高 Kappa 为 0.92 [34]。使用 Sentinel-2 光学影像及改进的 U-Net [33] 时，模型的最高总体准确率为 93%，IoU 为 0.96，F1 为 0.80。

最后，我们考察作物分割。作物分割对精准农业和产量估计等实践很重要。此前多种深度学习方法被用于此问题，包括深度语义分割（DSS）网络 [35]、U-Net [36] 和卷积神经网络（CNN）[37]。在 WorldView RGB 影像上训练的 DSS 成功划出作物区域，Kappa 为 0.90–0.97 [35]。同一研究中，U-Net 的 Kappa 为 0.67–0.92。采用 CNN 分割作物类型时，各类别的平均 IoU 为 0.74–0.87，F1 为 0.85–0.97 [37]。此外，利用多时相 Sentinel-2 影像训练的语义分割模型总体准确率为 85% [38]。这些研究都依赖有标签数据，模型可覆盖的范围受可生成标签的范围制约。

这些方法需要实地调查和当地知识，具有地域特异性，扩大应用规模往往会增加大量成本。鉴于当前地球科学遥感依赖针对单项任务定制的模型，且可能受地面真值数据可用性限制，我们希望证明 Prithvi 能以较少的有标签样本适配这些任务，并取得相当或更好的结果。

## 3 预训练数据

本节介绍 HLS-2 数据源、地理瓦片分层采样的新方法、预处理流程，以及与 Prithvi 大规模预训练相关的数据加载问题。

### 3.1 Harmonized Landsat Sentinel-2 数据集

Harmonized Landsat Sentinel-2（HLS）项目源于 NASA 戈达德太空飞行中心在马里兰州格林贝尔特开展的研究 [39]。项目使用 NASA 和美国地质调查局（USGS）的 Landsat 8、9 及欧洲空间局（ESA）的 Sentinel-2A、2B 卫星数据，生成经过协调的地表反射率产品，约每两至三天提供一次观测。HLS 数据的创建源于卫星需求工作组 2016 年的评估。评估期间，联邦机构和用户提出了对高频 Landsat 类观测的需求。这些观测有助于监测植被和其他地表要素的短期变化，旨在支持农业监测及精细土地覆盖分类，覆盖电磁波谱中的可见光及热红外波段。

Landsat 8 陆地成像仪（OLI）、Landsat 9 OLI-2 及 Sentinel-2 多光谱仪（MSI）的光谱特性相似，因此可对它们的数据进行协调，提供对地表监测至关重要、时间间隔更规律的影像产品。HLS 包含两种产品，从 Landsat 8、9 数据生成的 L30，以及从 Sentinel-2 数据生成的 S30。两种产品均可通过 Earthdata Search 和 NASA 陆地过程分布式活动档案中心获取 [40, 41]。HLS 增强了现有公共遥感数据开展陆地监测的能力，特别是提高了观测频率。经过 HLS 整合，Landsat 8、9 的数据（30 m 分辨率，16 天重访）可与 Sentinel-2A/B 的数据（10–20 m 分辨率，5 天重访）作为统一的数据集合使用。HLS 使地表观测能以 30 m 分辨率、约每两至三天获取一次。

HLS L30 由所有 Landsat-8 L1T 产品推导的地表反射率组成，并包含天底视角校正。研究使用 NASA 陆地过程分布式活动档案中心（LP DAAC）的 HLS 子集提取、处理及格式转换导出脚本 HLS-SuPER [42]，以云优化 GeoTIFF 格式访问并下载数据。每个 HLS 瓦片可按 UTM 分区和纬度带识别。各瓦片为 3,660 × 3,660 像元，覆盖约 109.8 km × 109.8 km，相邻瓦片略有重叠。HLS 提供从可见光到热红外的多达 15 个成像通道，模型训练仅用 6 个通道，即 Sentinel 波段 2、3、4、8A、11 和 12。全文使用 Sentinel 波段命名，这些通道在 L30 和 S30 产品中均可获得。

本研究选用 HLS 训练基础模型，原因是它从 2015 年起积累了 3.61 PB 的大规模档案，且用户群广泛。非政府用户占 90%。其中，教育领域用户占用户总数的 65%，使用了 82% 的数据，体现了 HLS 的教育和研究价值。商业用户和非营利用户分别占 10% 和 8%，体现了更广泛的社会和经济影响。HLS 也具有全球覆盖的用户群，美国、中国、印度、巴西、哥伦比亚、加拿大、德国、智利和英国均列在原文所述的前十用户国之中，是国际研究的重要资源 [43]。可用波段、跨行业用户群和全球参与度使 HLS 成为众多用户开展多种应用的重要资源，为将它用于基础研究及其他用途提供了理由。HLS 已用于多种下游应用，包括德国全国尺度的草地管理 [44]、澳大利亚东南部的短时洪水检测 [45]、美国半干旱牧场管理中的生物量估算 [46]、美国中部的湿地动态、草地火灾和物候监测 [47]，以及灾害应对与恢复 [48]。

### 3.2 高效数据采样

跨地区和年份的卫星数据存在冗余，在全部可用数据上预训练基础模型效率不高。预训练需要具有代表性、不会偏向最常见景观的样本。例如，随机采样可能集中在常见景观，忽略较少见的景观，造成偏差。为此，我们实现了基于地理空间汇总统计的灵活分层采样流程，以抽取多样化的预训练数据。算法使用地理时空数据集的概览图层进行高效查询 [49]。

本方法首先以较低空间分辨率自动汇总整个目标区内的多项地理空间统计量，再按这些统计量将低分辨率瓦片分组，最后从这些组均匀采样，确保样本具有适当的代表性。

图 2 展示了按温度和降水统计对美国本土连续 48 州（CONUS）分组的例子。首先，我们用上述方法，以 4 km 分辨率计算 1980–2022 年日均温度和降水数据的多项统计量，两类变量均来自 PRISM 数据集 [50]。随后，利用 42 年间汇总的平均温度和降水统计值，将美国本土连续区域分为 20 组，考虑了第 99 百分位数。最后，从各组抽取样本构成预训练数据集，以确保温度和降水统计方面的多样性。此类统计量可作为不同景观类型的代理指标。

### 3.3 预处理流程

与自然图像和常见的遥感基准数据集相比，大规模预处理原始卫星影像需要额外的工作流程。下面介绍最相关的几项。

HLS 数据可能包含大量云覆盖或无数据像元。为确保预训练数据的质量，我们开发了排除缺失值或有云覆盖影像的预处理流程。流程使用每个 HLS 瓦片在各可用日期对应的云掩膜文件 FMask。文件逐像元记录类别，包括云、云影、邻近云或云影以及无数据 [51]。据此可判断瓦片中哪些区域数据有效且无云。

使用云掩膜评价影像并不复杂，但必须处理抽样数据集的所有瓦片与时间戳。数据集规模很大，操作耗时，难以在训练过程中完成。因此，我们在训练前离线评估和筛选数据，记录预处理后质量合格的索引。若训练影像大小为 X × Y 像元，先将采样所得每个 M × M 的 HLS 瓦片划分为大小为 X × Y 的不重叠窗口，再计算每个子区内含缺失值或云的像元比例。按阈值剔除不符合条件的子区，仅保留入选子影像的索引。最终文件列出了识别各子区所需的全部信息，包括瓦片名称、时间戳和子区左上角像元的坐标（x, y）。

为提高预处理效率，我们实现了支持多进程并行运行的云原生流程。数据到达云对象存储后，计算并保存索引文件以及预训练所需的数据统计量（均值和标准差）。最后将训练数据存为 Zarr 文件，详见下节。

#### 3.3.1 Zarr 预处理

得到合格子区的索引后，可以直接据此从 GeoTIFF 文件加载子区，并将样本送入模型。但构造一批训练样本需要打开多个文件。例如，一批含 128 个样本，每个样本包含三个时相和六个波段，就需要打开 2304 个文件。若采用流式方式加载训练数据，即使只读取一部分，也要下载全部这些 GeoTIFF。部分实验表明，大量文件句柄会显著限制数据加载效率。

考虑到这些问题，我们决定把质量合格的子区保存为专供预训练的 Zarr 文件。处理时仅加载索引文件列出的子区，并存入 Zarr。Zarr 支持 N 维数据，允许多个线程或进程并发读写数组，适用于本研究的预训练。另外，Zarr 文件还保存位置坐标、时间戳和其他可识别子区的信息。考虑到数据集规模，创建 Zarr 文件也可能耗时很长。因此，我们还构建了可在多个进程中运行的云原生方法，用来生成训练数据。

## 4 模型架构与预训练

基础模型采用掩蔽自编码器（MAE）[52] 预训练。MAE 是一种成功的自监督学习方法，已广泛用于不同数据类型并得到拓展，包括视频 [53] 和多光谱影像 [7]。MAE 使用以 ViT 为骨干的非对称编码器–解码器架构重建被掩蔽的影像 [52]。本文主要研究已在 Hugging Face 开源的 Prithvi 100M 版本。每幅输入影像被划分为大小一致、不相互重叠的图块，随机掩蔽其中一部分。编码器只接收未掩蔽图块并生成潜在表征。随后，解码器接收潜在标记和掩蔽标记，完成影像重建 [52]。预训练任务是重建掩蔽标记。与原始 MAE [52] 一样，损失函数为像元空间中被掩蔽标记与其预测结果之间的均方误差（MSE）。

图 3 给出了 Prithvi 预训练所用 MAE 的整体结构。我们调整了原始 MAE，使其支持多时相、多光谱输入。与视频不同，卫星数据的采集间隔可能不规律，频率也较低，通常以天计，而且通道数可以超过 RGB 的三个通道。我们对 ViT 架构的主要修改是采用三维位置嵌入和三维图块嵌入，以处理时空数据。下文说明具体修改。

### 4.1 时空数据的处理

训练地理空间 AI 模型需要妥善处理三维时空数据。为此，我们调整了 ViT 架构的位置嵌入与图块嵌入。已有研究提出多种三维数据（二维空间加时间）的位置编码方法。例如，[54] 分别为空间和时间维度编码，[7] 根据数据时间戳构建相对时间编码。我们提出一种简单有效的方法，把原始 MAE 的二维正弦余弦位置编码拓展到三维。先分别对高度、宽度和时间生成一维正弦余弦位置编码，再将这些编码组合成一个三维位置编码。具体实现见代码[^2]。对于图块嵌入，我们沿用视频处理中的 MAE 研究（[54] 和 [53]），采用三维图块嵌入。我们将三维输入划分为大小相同、互不重叠的立方块。另一种做法是对每个时相生成二维图块，再将它们堆叠成一个标记序列（见 [7]）。我们具体使用三维卷积处理数据。由于数据采集频率相对较低，实现在时间维度上的图块长度（tubelet size）设为 1。

### 4.2 预训练

我们使用 AdamW 优化器，β₁ = 0.9，β₂ = 0.999，批大小为 1024，采用单周期余弦学习率调度，最大学习率为 5e-4。实验采用 ViT-base 和 ViT-large 骨干网络，每个模型训练 1000 轮。输入影像大小为 224 × 224，图块大小为 1 × 16 × 16（时间 × x × y）。预训练共使用 HLS L30 的六个波段，即 B02、B03、B04、B05、B06 和 B07。所有预训练均在 IBM watsonx 平台上进行，最多使用 64 块 NVIDIA A100 GPU。大规模时空数据训练中，数据加载可能成为明显瓶颈。例如，单个样本远大于一个词元，整体数据量也很大，简单的数据加载方法可能降低训练效率和 GPU 利用率。如第 3.3.1 节所述，我们把训练数据保存为 Zarr 文件。加载时使用 PyTorch 原生 DataLoader，并结合 xarray 和 dask，在训练期间读取时空样本。表 1 的实验表明，该方法提高了数据加载效率，其中一个原因是只存储筛选后的样本，减少了需要传输到训练环境的数据量。表 1 记录了使用 Zarr 加载时的每轮耗时。GeoTIFF 加载器需要打开多个文件构造样本，Zarr 加载器明显更快。在 8 块 GPU 上，使用四分之一数量的加载工作进程，Zarr 方法将每轮耗时缩短超过 40%，速度与在 64 块 GPU 上加载 GeoTIFF 相当。该加载方法支持框架开展大规模地理空间基础模型预训练。

## 5 下游任务

我们将预训练基础模型用于多项下游任务。本文聚焦多时相云缺口填补、洪水范围分割、野火过火区分割和多时相作物分割。下文先介绍任务及其数据，再说明如何将预训练的 MAE 用于下游任务。

### 5.1 数据集

**多时相云缺口填补。**[^3] 研究收集了覆盖美国本土连续区域的 2022 年 Harmonized Landsat-Sentinel 2（HLS）影像。与作物分割数据相同，每个 TIFF 文件覆盖 224 × 224 像元，空间分辨率为 30 m。每个时相的六个光谱波段在三个时相上堆叠，共 18 个通道。影像之间的时间间隔为 1–200 天。对初始的 10,000 个影像切片逐一检查，确保各时相的云量低于 5% 且无缺失值，最终得到 7,852 个均匀分布在美国本土连续区域的影像切片。

**洪水制图。** Sen1Floods11 [55] 是一个地表水数据集，包含已分类的永久水体、洪水水体，以及原始 Sentinel-1、Sentinel-2 影像。数据集包含 4,831 个 512 × 512 像元的切片，总覆盖面积 120,406 km²，涵盖全球 6 大洲发生的 11 次洪水事件，涉及全部 14 种生物群系和 357 个生态区。Sen1Floods11 的基准结果包括在不同输入和标签数据设置下训练的全卷积神经网络，考虑 Sentinel-1 与 Sentinel-2 影像。基准还给出了仅对雷达后向散射设阈值来识别地表水的结果。数据集以及参考训练和评估代码可在 GitHub 获取[^4]。

**野火过火区制图。**[^5] 我们使用火烧严重度趋势监测（MTBS）历史火灾数据库收集野火过火区数据。该数据库由美国地质调查局地球资源观测与科学中心（EROS）和美国农业部林务局地理空间技术与应用中心（GTAC）创建，包含自 1984 年至论文撰写时的野火和人为燃烧边界矢量文件。受 HLS 观测可用性限制，本研究仅使用 2018–2021 年的数据。为每次火灾选择开始后一个月以上、三个月以内的第一幅 HLS 影像，以确保火已被完全控制，影像呈现了完整的过火范围，同时植被尚未恢复。如果首景影像云量超过 10%，或卫星过境观测覆盖瓦片不足 50%，则弃用该图，选择最早满足条件的影像。找到 HLS 影像后，以过火区为中心裁出 512 × 512 像元的影像，并由火灾矢量文件生成对应的 GeoTIFF 掩膜。人工检查过火区清晰可见且无云后，得到 805 景可供训练与验证的影像。

**多时相作物分割。**[^6] 研究收集了 2022 年 Sentinel 卫星影像，涵盖美国本土连续区域的多种土地覆盖和作物类型，类别标签来自美国农业部的作物数据图层（CDL）。该数据集主要用于训练完成分割任务的地理空间机器学习模型。每个 TIFF 覆盖 224 × 224 像元，空间分辨率为 30 m。每个输入影像文件包含 18 个波段，由三个时相各六个光谱波段堆叠而成。对应 GeoTIFF 掩膜文件含一个波段，用于标记每个像元的目标类别。

创建数据集时，先根据美国农业部 CDL 样本划定 5,000 个初始切片，确保美国本土连续区域得到均衡覆盖。随后，为每个切片查找对应的 2022 年 3–9 月 HLS S30 影像，并选择云量最低的影像。从低云量影像中选出三景，分别覆盖季节早期、中期和末期。采用双线性插值将选中的影像重投影至 CDL 投影网格（EPSG:5070）。再按各切片的边界裁出三景影像，并堆叠成 18 个光谱波段。此外，利用 HLS 的 Fmask 图层逐个检查切片质量，丢弃含有云、云影、邻近云像元或缺失值的切片，最终得到 3,854 个切片。

从 HLS 的 Fmask 通道提取二值云掩膜，在微调和推理时用作合成云遮挡。云像元标记为 1，无云像元标记为 0。云掩膜与影像切片来自美国相同的区域，覆盖 224 × 224 像元，空间分辨率为 30 m。该过程共生成 21,648 个二值云掩膜。

### 5.2 下游建模

预训练采用掩蔽自编码器方案，模型学习使用编码器特征重建被掩蔽的输入影像，如图 4.1 所示。微调模块复用或微调编码器的预训练权重，并学习针对具体任务的解码器权重（图 4.2）。微调模块使用 PyTorch，并基于原生支持语义分割的 mmsegmentation 库 [56]。为满足复杂时空遥感数据的需求，我们扩充了 mmsegmentation 处理时空数据的功能，还将其调整至回归与分类等其他任务。本文聚焦于扩展后库的分割功能。

对于任务专用的解码头，我们提出轻量架构以便微调。具体采用四层 ConvTranspose2D 构成的中间网络，最后接一层二维卷积。微调超参数根据一系列先导实验确定。在最终实验中，洪水和野火过火区制图的批大小为 4（多时相作物分割为 8）。洪水制图最多微调 60 轮（野火过火区为 50 轮，多时相作物分割为 80 轮）。洪水制图的学习率为 6e-5（野火过火区为 1.3e-05，多时相作物分割为 1.5e-05）。洪水制图和多时相作物分割使用加权交叉熵损失处理类别不平衡，野火过火区分割使用不加权的 Dice 损失。按照此前研究 [56]，分割任务采用交并比（IoU）、F1 和准确率评估。按类别平均，得到 mIoU、mF1 和 mAcc。对于云缺口填补，我们调整 Prithvi 的预训练流程，在给定输入云掩膜时进行推理，并从预训练权重出发微调编码器，不加解码头。最终实验中，批大小为 16，学习率为 1e-4，最多微调 200 轮。训练损失采用均方根误差（RMSE）。填补表现使用 RMSE、平均绝对误差（MAE）和结构相似性指数（SSIM）评估。

## 6 结果

我们通过一系列实验全面评估 Prithvi 的预训练表现及其在四个下游任务中的表现。下游任务侧重多时相云缺口填补，以及洪水制图、野火过火区制图、多时相作物分割等分割任务。

### 6.1 预训练结果

图 5a 给出了预训练期间的重建损失。总体上损失稳定收敛，其中峰值可归因于学习率更新。模型最低训练 MSE 损失为 0.0283，相应验证损失为 0.0364。预训练期间，模型学习重建输入数据中被掩蔽的像元。为定性验证预训练，我们在图 5b 和图 5c 中展示测试数据（未见过的区域）的可视化重建结果。图 5b 侧重重建的时间特性，特别关注图中三个时相之间发生变化的部分，例如影像右上角的圆形区域。虽然三个时相中这一圆形区域大部分都被掩蔽，模型仍成功预测了其在 t₂ 时的颜色变化，直观展示了模型在时间维度上的重建能力。图 5c 展示了不同掩蔽比例如何影响重建结果。输入影像被随机掩蔽一半时，像元重建结果很准确。正如预期，掩蔽比例越高，重建能力越弱。但即使掩蔽 90% 的输入影像，可见像元周边仍能准确重建，例如第三列影像的右下角区域。总体而言，模型能在不同掩蔽比例下重建各时相的 RGB 和红外波段。

### 6.2 下游应用结果

下文给出 Prithvi 用于多时相云缺口填补、洪水和野火过火区分割，以及多时相作物分割的结果。NASA 和 IBM 也已公开这些应用的代码和演示，可在 Hugging Face[^7] 和 GitHub[^8] 获取。

#### 6.2.1 多时相云缺口填补

对于缺口填补任务，Prithvi 100M 的编码器改为接收中间时相的输入掩膜，对所有含云图块进行掩蔽，不再随机掩蔽。模型随后填补云缺口数据集中被掩蔽的部分[^9]。我们采用改进的条件生成对抗网络（CGAN）作为基线，该架构基于 Pix2Pix [57] 并沿用此前研究 [58]。使用同一云缺口填补数据集从头训练该基线。CGAN 将三个时相的已知像元值作为条件，生成中间时相的掩蔽像元值。模型使用卷积式多尺度图块判别器，仅对含云像元的图块计算判别损失。均方误差（MSE）损失也只在掩蔽像元上计算，并与带掩膜的判别器合页损失结合，用于更新生成器。超参数 α 决定 MSE 相对于合页损失的权重。所有 CGAN 实验中，生成器和判别器使用不同的学习率 [59]。判别器学习率为 1.0e-4，生成器为 5.0e-4，α 为 5，即更新模型时 MSE 的权重是合页损失的 5 倍。优化采用学习率恒定的 Adam 优化器。

为比较模型表现，我们在不同大小的数据子集上训练。首先保留 1621 个影像切片，作为两种模型所有实验共用的验证集。另选 1621 个云掩膜，覆盖率在 1%–100% 之间，分布保持一致。所有实验中，验证影像和云掩膜的配对完全相同。随后，对随机抽取的 6231、3200、1600、800 和 400 个切片分别进行实验，训练时将切片与云掩膜随机配对。微调编码器时，图 6a 显示损失在最初 20 轮内收敛至第一个极小值，随后突然上升并收敛到略低的第二个极小值。如图 6b 所示，Prithvi 在几轮后 SSIM 就超过 0.9。图 7a 和图 7b 显示，在所有样本子集上，Prithvi 的平均绝对误差和 SSIM 都优于 CGAN。尤其是 Prithvi 仅用 400 个样本微调时，SSIM 仍比使用全部 6,231 个样本微调的 CGAN 高 1.2%。我们也对结果进行可视化以作定性比较。

图 8a 中，使用完整训练集微调后的 Prithvi 填补验证影像中间时相的缺失像元。即使不知道各时相的日期，模型仍能推断中间季节的像元值。图 8b 给出同样输入下的 CGAN 输出。该模型将像元值约束在合理范围内的能力较弱。比较两个模型输出的像元值范围和波段间关系，也能看出这一点。

#### 6.2.2 洪水制图

下文给出 Prithvi 泛化至不同分辨率的 Sentinel-2（S2）数据（10 m）时的实验性能和数据利用效率。图 9a 表明，先在 30 m 分辨率 HLS 数据上预训练，可明显加快 Prithvi 在 10 m 影像上进行洪水制图的微调，相较之下未预训练的同构模型收敛较慢。初步实验中，预训练模型平均微调 25 轮后便超过 ViT-base 模型（另见表 2），相同架构使用随机初始化权重时需要 55 轮。这表明预训练使 Prithvi 达到该参考性能的速度提高到两倍以上。总体来看，图 9a 的实验表明，即使微调使用全球洪水事件数据，在美国数据上预训练也能加快模型准确率提升，体现了 Prithvi 的泛化能力。结果还支持 Prithvi 可泛化到与预训练不同的微调分辨率，本例由 30 m 切换到 10 m。

图 9b 表明，Prithvi 可在保持性能的同时大幅减少所需的有标签影像。例如，微调时将有标签影像数量减半，由 252 幅减至 126 幅，性能与使用全部有标签训练影像微调时很接近。数据覆盖 11 个地理区域，126 幅约为每个区域 11 幅有标签影像。即使继续将有标签影像数量减少近 90%，模型平均仍能收敛至 80% 以上的 IoU。

表 2 将 Prithvi 的洪水制图表现与 [55] 的基线及当时常见的现成视觉 Transformer 架构比较。ViT 和 Swin 采用 [56] 所述标准参数。训练 50 轮后，Prithvi 在水体类别上的 IoU 为 81.26，高于采用随机权重或预训练权重的标准 ViT 和 Swin 等现成视觉 Transformer。Prithvi 在 500 轮后获得最佳表现，目标类别即水体的 IoU 为 82.99。经过足够多轮微调后，预训练和未预训练 Prithvi 的表现趋于一致，符合预期。

#### 6.2.3 野火过火区制图

在野火过火区分割中，如图 10a 所示，预训练模型再次优于相同架构的未预训练模型。实验也确认，不更新编码器权重时表现较差。由于解码头相对较小，这符合我们的预期。所有模型都能稳定收敛，使用预训练权重时收敛最快。

图 10b 确认，Prithvi 可显著减少有标签数据，同时保持相近表现。例如，微调使用的有标签影像数量从 540 幅减至 252 幅，再减至 135 幅，达到原数据集的四分之一。结果与用完整数据集、三分之二数据集及一半数据集运行时相当。这体现了 Prithvi 在有标签数据稀少时的稳定性。

表 3 给出 Prithvi 与基线模型的比较。总体而言，预训练 Prithvi 超过了其随机权重版本，也超过使用 [56] 标准超参数的 U-Net 和 Transformer 基线。预训练 Prithvi 在野火过火区类别上的 IoU 为 73.62，比 U-Net 基线高 2.61 个百分点，比 ViT 基线高 4.58 个百分点。综合指标也有所改善，不过由于正类（野火过火区）和负类（其他陆地）极不平衡，改善幅度较小。在 HLS 瓦片上预训练使 Prithvi 的过火区 IoU 最多提高 1.36 个百分点。

#### 6.2.4 多时相作物分割

研究在预训练 Prithvi 100M 的基础上，用多时相作物分割数据集[^10]的 HLS 数据和 CDL 标签进一步微调，区分作物和其他土地覆盖类型。微调输入切片大小为 224 × 224 × 18，两个 224 分别表示高和宽，18 为三个时相各六个光谱波段堆叠得到的通道数。六个波段为蓝、绿、红、窄带近红外、短波红外 1 和短波红外 2。数据集的标签分为 13 类。

为进行对比，我们使用累计下采样倍数为 32 的原始 U-Net 架构 [62]，在与地理空间基础模型微调相同的数据集上训练。对训练子集进行翻转和旋转增强。训练使用 Tversky-focal 损失函数和归一化类别权重。优化采用带动量的随机梯度下降（SGD），结合尖锐度感知最小化（SAM）框架。此外，采用多项式学习率衰减，使学习率逐步降低，促进模型随训练推进更好地收敛。

表 4 对比了 Prithvi 与 U-Net 在不同作物分割类别上的表现。Prithvi 在玉米、冬小麦、苜蓿、休耕或闲置耕地、棉花等类别上的准确率更高，在玉米和大豆类别上的 IoU 更高。13 个类别的平均准确率，Prithvi 为 64.06%，U-Net 为 61.91%。平均 IoU 分别为 0.426 和 0.420。因此，我们观察到两个模型的 IoU 没有明显差异。

## 7 讨论

本研究展示了基础模型在地球科学中的潜力和适用范围，尤其是在通常需要大量有标签数据的遥感应用中。获取大规模有标签数据集时，常遇到数据冗余或分布不均衡的问题。近期研究越来越多地采用自监督学习来缓解这一瓶颈。不过，据我们所知，此前尚无大规模模型能直接处理原始卫星影像，包括应对云覆盖并实现高效的数据采样和加载。为解决这些问题，我们设计了一套预训练数据准备流程，包括汇集用于预训练的 HLS 数据，以及按统计量分层以便均匀采样。采样、数据平衡和数据质量都是成功训练基础模型的重要环节。我们还引入了 MAE 框架中的自监督学习机制，将 75% 的数据掩蔽，让模型尝试生成被掩蔽的信息。依托地理空间基础模型构建框架，我们开发了一个包含 1 亿参数的紧凑基础模型。该模型在多类下游任务，尤其是分割和生成任务中，相对于当时的先进方法表现较强，并且对微调的有标签影像数量不太敏感。这表明基础模型能够在保持较高性能的同时支持更广泛的任务，有望推进地球科学领域的机器学习应用。

预训练阶段采用若干采样设定，即聚焦美国区域、使用 3 个时相及一年的数据。尽管本模型相较其他模型在多方面表现较强，处理季节变化的表现未显著改善。Presto 是用于地理空间任务的自监督 Transformer，在多种传感器数据上预训练，并特别考虑时间维度 [21]。因此，我们认为 Presto 与本研究互补。Presto 面向轻量化计算，参数量不到 100 万，比 Prithvi-100M 小 100 多倍（见 [21]）。两者关注点也有区别。Prithvi 主要面向依赖影像子区内不同地表类型进行预测的遥感任务。Presto 着重利用更长的像元时间序列，在分类和回归任务中表现尤其强。自开源以来，已有作者在研究中使用 Prithvi。其中，[63] 使用 Sen1Floods11 数据集测试了 Prithvi 的洪水检测能力。在已知区域的测试集上，专用 U-Net 的水体 IoU 比 Prithvi 高 2.5%。由于此类模型可以非常准确地拟合已知区域洪水的分布，这一结果并不意外。在此前未见的地理区域，Prithvi 的水体 IoU 则比 U-Net 高 8.6%。更强的泛化能力是基础模型的一项重要预期，即能快速适配新任务或未见过的区域。Prithvi 的洪水制图体现了这一点。对于同分布数据上的表现，我们认为仍有提升空间，并探索利用多尺度特征等方法（另见 [63]）。

通过开源框架及由此得到的基础模型，我们希望加快衍生模型的开发，以较少的标注和计算投入获得更好的性能，并覆盖更多下游任务。现有数据流程可以处理不同数据，为控制计算开销，Prithvi 预训练聚焦美国数据。实验表明，在全球数据上微调时，模型具有较强的泛化能力。我们预期使用全球 HLS 数据预训练还会提升性能。当前模型仅含 1 亿参数，且只在美国区域数据上训练，仍能泛化到多项下游任务。与其他深度学习算法相比，微调和推理所需的数据量明显较低。部分具体下游任务的表现仍未超过当时的先进模型，因此我们将探索架构改进及训练更大的全球模型。现有模型以三维 ViT 为骨干，未来希望尝试三维 Swin Transformer 等其他骨干网。架构也设计为可接收预训练阶段未使用的其他波段，这需要进一步实验。我们还希望考察高分辨率卫星影像（空间分辨率小于 10 m）上的模型表现。

## 8 结论

基础模型是适用广泛的工具，各有优势和局限。不能期望它们在所有应用类别上都超过先进模型，但它们在有标签数据有限的领域具有突出表现。本框架支持开发 Prithvi 等大规模地理空间基础模型。实验表明，通过在 HLS 数据上进行大规模自监督预训练，Prithvi 具备较高准确率、较快的微调速度和较高的数据利用效率。更重要的是，微调只需少量有标签数据，Prithvi 即可泛化到不同空间分辨率和全球不同地理区域。为推进地球科学和遥感中的 AI 研究，我们已开源代码、模型架构、预训练权重、微调流程及模型应用于下游任务的演示。

## 致谢

我们感谢 Hugging Face 托管 Prithvi、相关演示及对应的微调数据集。也感谢卡尔斯鲁厄理工学院的卡尔斯鲁厄服务研究与创新中心（KSRI）为博士阶段研究提供支持。

## 参考文献

[1] Alemohammad, H., Maskey, M., Estes, L., Gentine, P., Lunga, D., Fang, Z.: Advancing Application of Machine Learning Tools for NASA’s Earth Observation Data (2020). <https://www.earthdata.nasa.gov/s3fs-public/imported/NASA_ML_Workshop_Report.pdf>

[2] Touvron, H., Lavril, T., Izacard, G., Martinet, X., Lachaux, M.-A., Lacroix, T., Rozi`ere, B., Goyal, N., Hambro, E., Azhar, F., Rodriguez, A., Joulin, A., Grave, E., Lample, G.: LLaMA: Open and Efficient Foundation Language Models. Preprint Available on arXiv:2302.13971 (2023)

[3] Yuan, L., Chen, D., Chen, Y.-L., Codella, N., Dai, X., Gao, J., Hu, H., Huang, X., Li, B., Li, C., Liu, C., Liu, M., Liu, Z., Lu, Y., Shi, Y., Wang, L., Wang, J., Xiao, B., Xiao, Z., Yang, J., Zeng, M., Zhou, L., Zhang, P.: Florence: A New Foundation Model for Computer Vision. Preprint Available on arXiv:2111.11432 (2021)

[4] Liu, F., Chen, D., Guan, Z., Zhou, X., Zhu, J., Zhou, J.: RemoteCLIP: A Vision Language Foundation Model for Remote Sensing. Preprint Available on arXiv:2306.11029 (2023)

[5] Yu, J., Wang, Z., Vasudevan, V., Yeung, L., Seyedhosseini, M., Wu, Y.: CoCa: Contrastive Captioners Are Image-Text Foundation Models. Transactions on Machine Learning Research (2022)

[6] Wang, J., Chen, D., Wu, Z., Luo, C., Zhou, L., Zhao, Y., Xie, Y., Liu, C., Jiang, Y.-G., Yuan, L.: OmniVL: One Foundation Model for Image-Language and Video-Language Tasks. Advances in Neural Information Processing Systems 35, 5696–5710 (2022)

[7] Cong, Y., Khanna, S., Meng, C., Liu, P., Rozi, E., He, Y., Burke, M., Lobell, D., Ermon, S.: Satmae: Pre-Training Transformers for Temporal and Multi-Spectral Satellite Imagery. Advances in Neural Information Processing Systems 35, 197–211 (2022)

[8] Xia, G.-S., Bai, X., Ding, J., Zhu, Z., Belongie, S., Luo, J., Datcu, M., Pelillo, M., Zhang, L.: DOTA: A Large-Scale Dataset for Object Detection in Aerial Images. In: The IEEE Conference on Computer Vision and Pattern Recognition (CVPR), pp. 3974–3983 (2018)

[9] Sun, X., Wang, P., Lu, W., Zhu, Z., Lu, X., He, Q., Li, J., Rong, X., Yang, Z., Chang, H., He, Q., Yang, G., Wang, R., Lu, J., Fu, K.: RingMo: A Remote Sensing Foundation Model With Masked Image Modeling. IEEE Transactions on Geoscience and Remote Sensing 61, 1–22 (2023)

[10] Cha, K., Seo, J., Lee, T.: A Billion-Scale Foundation Model for Remote Sensing Images. Preprint available on arXiv:2304.05215 (2023)

[11] Nguyen, T., Brandstetter, J., Kapoor, A., Gupta, J.K., Grover, A.: ClimaX: A Foundation Model for Weather and Climate. Preprint available on arXiv:2301.10343 (2023)

[12] Mukkavilli, S.K., Civitarese, D.S., Schmude, J., Jakubik, J., Jones, A., Nguyen, N., Phillips, C., Roy, S., Singh, S., Watson, C., et al.: AI Foundation Models for Weather and Climate: Applications, Design, and Implementation. Preprint Available on arXiv:2309.10808 (2023)

[13] Ma, L., Liu, Y., Zhang, X., Ye, Y., Yin, G., Johnson, B.A.: Deep Learning in Remote Sensing Applications: A Meta-Analysis and Review. ISPRS Journal of Photogrammetry and Remote Sensing 152, 166–177 (2019)

[14] Aleissaee, A.A., Kumar, A., Anwer, R.M., Khan, S., Cholakkal, H., Xia, G.-S., Khan, F.S.: Transformers in Remote Sensing: A Survey. Remote Sensing 15(7), 1860 (2023)

[15] Ronneberger, O., Fischer, P., Brox, T.: ”U-Net: Convolutional Networks for Biomedical Image Segmentation”. In: Proceedings of the 18th International Conference on Medical Image Computing and Computer-Assisted Intervention (MICCAI), pp. 234–241 (2015)

[16] Wang, Y., Kong, J., Zhang, H.: U-Net: A Smart Application With Multidimensional Attention Network for Remote Sensing Images. Scientific Programming 2022, 1–11 (2022)

[17] Qin, P., Cai, Y., Wang, X.: Small Waterbody Extraction With Improved U-Net Using Zhuhai-1 Hyperspectral Remote Sensing Images. IEEE Geoscience and Remote Sensing Letters 19, 1–5 (2022)

[18] He, K., Chen, X., Xie, S., Li, Y., Doll´ar, P., Girshick, R.: Masked Autoencoders Are Scalable Vision Learners. In: Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, pp. 16000–16009 (2022)

[19] Dosovitskiy, A., Beyer, L., Kolesnikov, A., Weissenborn, D., Zhai, X., Unterthiner, T., Dehghani, M., Minderer, M., Heigold, G., Gelly, S., et al.: An Image Is Worth 16x16 Words: Transformers for Image Recognition at Scale. In: Proceedings of the International Conference on Learning Representations (2021)

[20] Jakubik, J., Muszynski, M., V¨ossing, M., K¨uhl, N., Brunschwiler, T.: Toward Foundation Models for Earth Monitoring: Generalizable Deep Learning Models for Natural Hazard Segmentation. In: Proceedings of the International Geoscience and Remote Sensing Symposium (IGARSS), pp. 5638–5641 (2023)

[21] Tseng, G., Zvonkov, I., Purohit, M., Rolnick, D., Kerner, H.: Lightweight, Pre-Trained Transformers for Remote Sensing Timeseries. Preprint Available on arXiv:2304.14065 (2023)

[22] Deshpande, M.V., Pillai, D., Jain, M.: Agricultural Burned Area Detection Using an Integrated Approach Utilizing Multi Spectral Instrument Based Fire and Vegetation Indices From Sentinel-2 Satellite. MethodsX 9, 101741 (2022)

[23] Bar, S., Parida, B.R., Pandey, A.C.: Landsat-8 and Sentinel-2 Based Forest Fire Burn Area Mapping Using Machine Learning Algorithms on GEE Cloud Platform Over Uttarakhand, Western Himalaya. Remote Sensing Applications: Society and Environment 18, 100324 (2020)

[24] Brovkina, O., Stojanovi´c, M., Milanovi´c, S., Latypov, I., Markovi´c, N., Cienciala, E.: Monitoring of Post-Fire Forest Scars in Serbia Based on Satellite Sentinel-2 Data. Geomatics, Natural Hazards and Risk 11(1), 2315–2339 (2020)

[25] Dimitris, S., Thomas, K., Chara, M., Ioannis, Z.G.: Automated Burned Scar Mapping Using Sentinel-2 Imagery. Journal of Geographic Information System 12(03), 221–240 (2020)

[26] Hu, X., Ban, Y., Nascetti, A.: Uni-Temporal Multispectral Imagery for Burned Area Mapping With Deep Learning. Remote Sensing 13(8), 1509 (2021)

[27] Zhang, P., Ban, Y., Nascetti, A.: Learning U-Net Without Forgetting for Near Real-Time Wildfire Monitoring by the Fusion of SAR and Optical Time Series. Remote Sensing of Environment 261, 112467 (2021)

[28] Arruda, V.L.S., Piontekowski, V.J., Alencar, A., Pereira, R.S., Matricardi, E.A.T.: An Alternative Approach for Mapping Burn Scars Using Landsat Imagery, Google Earth Engine, and Deep Learning in the Brazilian Savanna. Remote Sensing Applications: Society and Environment 22, 100472 (2021)

[29] Sahoo, G.B., Ray, C., Carlo, E.H.D.: Use of Neural Network to Predict Flash Flood and Attendant Water Qualities of a Mountainous Stream on Oahu, Hawaii. Journal of Hydrology 327(3-4), 525–538 (2006)

[30] Yang, L., Tian, S., Yu, L., Ye, F., Qian, J., Qian, Y.: Deep Learning for Extracting Water Body From Landsat Imagery. International Journal of Innovative Computing, Information and Control 11(06), 1913 (2015)

[31] Gong, M., Zhao, J., Liu, J., Miao, Q., Jiao, L.: Change Detection in Synthetic Aperture Radar Images Based on Deep Neural Networks. IEEE Transactions on Neural Networks and Learning Systems 27(1), 125–138 (2016)

[32] Ghosh, B., Garg, S., Motagh, M.: Automatic Flood Detection From Sentinel-1 Data Using Deep Learning Architectures. ISPRS Annals of the Photogrammetry, Remote Sensing and Spatial Information Sciences 3, 201–208 (2022)

[33] Tuyen, D.N., Tuan, T.M., Son, L.H., Ngan, T.T., Giang, N.L., Thong, P.H., Hieu, V.V., Gerogiannis, V.C., Tzimos, D., Kanavos, A.: A Novel Approach Combining Particle Swarm Optimization and Deep Learning for Flash Flood Detection From Satellite Images. Mathematics 9(22), 2846 (2021)

[34] Zhang, L., Xia, J.: Flood Detection Using Multiple Chinese Satellite Datasets During 2020 China Summer Floods. Remote Sensing 14(1), 51 (2021)

[35] Du, Z., Yang, J., Ou, C., Zhang, T.: Smallholder Crop Area Mapped With a Semantic Segmentation Deep Learning Method. Remote Sensing 11(7), 888 (2019)

[36] Wang, L., Wang, J., Zhang, X., Wang, L., Qin, F.: Deep Segmentation and Classification of Complex Crops Using Multi-Feature Satellite Imagery. Computers and Electronics in Agriculture 200, 107249 (2022)

[37] Mohammadi, S., Belgiu, M., Stein, A.: Improvement in Crop Mapping From Satellite Image Time Series by Effectively Supervising Deep Neural Networks. ISPRS Journal of Photogrammetry and Remote Sensing 198, 272–283 (2023)

[38] Khan, A.H., Zafar, Z., Shahzad, M., Berns, K., Fraz, M.M.: Crop Type Classification Using Multi-Temporal Sentinel-2 Satellite Imagery: A Deep Semantic Segmentation Approach. In: Proceedings of the International Conference on Robotics and Automation in Industry (ICRAI), pp. 1–6 (2023)

[39] Claverie, M., Ju, J., Masek, J.G., Dungan, J.L., Vermote, E.F., Roger, J.-C., Skakun, S.V., Justice, C.: The Harmonized Landsat and Sentinel-2 Surface Reflectance Data Set. Remote Sensing of Environment 219, 145–161 (2018)

[40] Masek, J., Ju, J., Roger, J., Skakun, S., Vermote, E., Claverie, M., Dungan, J., Yin, Z., Freitag, B., Justice, C.: HLS Operational Land Imager Surface Reflectance and TOA Brightness Daily Global 30 M v2.0. NASA EOSDIS Land Processes DAAC (2021)

[41] Masek, J., Ju, J., Roger, J., Skakun, S., Vermote, E., Claverie, M., Dungan, J., Yin, Z., Freitag, B., Justice, C.: HLS Sentinel-2 MSI Surface Reflectance Daily Global 30m v2.0. NASA EOSDIS Land Processes DAAC (2021)

[42] Krehbiel, C., Jami, M.: HLS Subsetting, Processing, and Exporting Reformatted Data Prep Script. <https://git.earthdata.nasa.gov/projects/LPDUR/repos/hls-super-script/browse>

[43] NASA: HLS Overview. <https://lpdaac.usgs.gov/data/get-started-data/collection-overview/missions/harmonized-landsat-sentinel-2-hls-overview/>

[44] Griffiths, P., Nendel, C., Pickert, J., Hostert, P.: Towards National-Scale Characterization of Grassland Use Intensity From Integrated Sentinel-2 and Landsat Time Series. Remote Sensing of Environment 238, 111124 (2020)

[45] Tulbure, M.G., Broich, M., Perin, V., Gaines, M., Ju, J., Stehman, S.V., Pavelsky, T., Masek, J.G., Yin, S., Mai, J., et al.: Can We Detect More Ephemeral Floods With Higher Density Harmonized Landsat Sentinel 2 Data Compared to Landsat 8 Alone? ISPRS Journal of Photogrammetry and Remote Sensing 185, 232–246 (2022)

[46] Kearney, S.P., Porensky, L.M., Augustine, D.J., Gaffney, R., Derner, J.D.: Monitoring Standing Herbaceous Biomass and Thresholds in Semiarid Rangelands From Harmonized Landsat 8 and Sentinel-2 Imagery to Support Within-Season Adaptive Management. Remote Sensing of Environment 271, 112907 (2022)

[47] Zhou, Q., Rover, J., Brown, J., Worstell, B., Howard, D., Wu, Z., Gallant, A.L., Rundquist, B., Burke, M.: Monitoring Landscape Dynamics in Central Us Grasslands With Harmonized Landsat-8 and Sentinel-2 Time Series Data. Remote Sensing 11(3), 328 (2019)

[48] Zhu, Z., Ye, S.: AI satellite mapping can quickly pinpoint hurricane damage across an entire state to spot where people may be trapped. <https://phys.org/news/2022-10-ai-satellite-quickly-hurricane-entire.html>

[49] Freitag, M.O., Albrecht, C.M., Marianno, F.J., Lu, S., Hamann, H.F., Schmude, J.W.: Efficient Querying Using Overview Layers of Geospatial-Temporal Data in a Data Analytics Platform. Google Patents. US Patent 11,360,970 (2022)

[50] PRISM Climate Group, O.S.U.: Prism. <https://prism.oregonstate.edu>

[51] Claverie, M., Masek, J.G., Ju, J., Dungan, J.L.: Harmonized Landsat-8 Sentinel-2 (HLS) Product User’s Guide. National Aeronautics and Space Administration (NASA): Washington, DC, USA (2017)

[52] He, K., Chen, X., Xie, S., Li, Y., Doll´ar, P., Girshick, R.: Masked Autoencoders Are Scalable Vision Learners. In: Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, pp. 16000–16009 (2022)

[53] Tong, Z., Song, Y., Wang, J., Wang, L.: Videomae: Masked Autoencoders Are Data-Efficient Learners for Self-Supervised Video Pre-Training. Preprint Available on arXiv:2203.12602 (2022)

[54] Feichtenhofer, C., fan, h., Li, Y., He, K.: Masked Autoencoders as Spatiotemporal Learners. In: Advances in Neural Information Processing Systems, vol. 35, pp. 35946– 35958 (2022)

[55] Bonafilia, D., Tellman, B., Anderson, T., Issenberg, E.: Sen1Floods11: A Georeferenced Dataset to Train and Test Deep Learning Flood Algorithms for Sentinel-1. In: Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition Workshops, pp. 210–211 (2020)

[56] Contributors, M.: MMSegmentation: OpenMMLab Semantic Segmentation Toolbox and Benchmark. <https://github.com/open-mmlab/mmsegmentation> (2020)

[57] Isola, P., Zhu, J.-Y., Zhou, T., Efros, A.A.: Image-to-Image Translation With Conditional Adversarial Networks. In: Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition, pp. 1125–1134 (2017)

[58] Baier, G., Deschemps, A., Schmitt, M., Yokoya, N.: Synthesizing Optical and SAR Imagery From Land Cover Maps and Auxiliary Raster Data. IEEE Transactions on Geoscience and Remote Sensing 60, 1–12 (2022)

[59] Heusel, M., Ramsauer, H., Unterthiner, T., Nessler, B., Klambauer, G., Hochreiter, S.: GANs Trained by a Two Time-Scale Update Rule Converge to a Nash Equilibrium. Advances in Neural Information Processing Systems 30, 1–12

[60] Liu, Z., Lin, Y., Cao, Y., Hu, H., Wei, Y., Zhang, Z., Lin, S., Guo, B.: Swin Transformer: Hierarchical Vision Transformer Using Shifted Windows. In: Proceedings of the IEEE/CVF International Conference on Computer Vision, pp. 10012–10022 (2021)

[61] Chen, L.-C., Papandreou, G., Schroff, F., Adam, H.: Rethinking Atrous Convolution for Semantic Image Segmentation. Preprint Available on arXiv:1706.05587 (2017)

[62] Ronneberger, O., Fischer, P., Brox, T.: U-net: Convolutional networks for biomedical image segmentation. In: Proceedings of the 18th International Conference on Medical Image Computing and Computer-Assisted Intervention (MICCAI), pp. 234–241 (2015)

[63] Li, W., Lee, H., Wang, S., Hsu, C.-Y., Arundel, S.T.: Assessment of IBM and NASA’s Geospatial Foundation Model in Flood Inundation Mapping. Preprint Available on arXiv:2309.14500 (2023)

## 脚注

[^hf]: <https://huggingface.co/ibm-nasa-geospatial>

[^1]: Prithvi 在梵语中意为地球。

[^2]: <https://github.com/NASA-IMPACT/hls-foundation-os>

[^3]: <https://github.com/ClarkCGA/gfm-gap-filling-td/tree/main>

[^4]: <https://github.com/cloudtostreet/Sen1Floods11>

[^5]: <https://huggingface.co/datasets/ibm-nasa-geospatial/hlsburnscars>

[^6]: <https://huggingface.co/datasets/ibm-nasa-geospatial/multi-temporal-crop-classification>

[^7]: <https://huggingface.co/ibm-nasa-geospatial>

[^8]: <https://github.com/NASA-IMPACT/hls-foundation-os>

[^9]: <https://github.com/ClarkCGA/gfm-gap-filling-td/tree/main>

[^10]: <https://huggingface.co/datasets/ibm-nasa-geospatial/multi-temporal-crop-classification>
