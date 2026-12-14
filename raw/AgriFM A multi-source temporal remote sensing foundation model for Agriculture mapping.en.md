# AgriFM: A multi-source temporal remote sensing foundation model for Agriculture mapping

Wenyuan Liᵃ, Shunlin Liangᵃ\*, Keyan Chenᵇ, Yongzhe Chenᵃ, Han Maᵃ, Jianglei Xuᵃ, Yichuan Maᵃ, Yuxiang Zhangᵃ, Shikang Guanᵃ, Husheng Fangᶜ, Zhenwei Shiᵇ

- ᵃ Jockey Club STEM Lab of Quantitative Remote Sensing, Department of Geography, The University of Hong Kong, Hong Kong Special Administrative Region of China
- ᵇ Department of Aerospace Intelligent Science and Technology, School of Astronautics, Beihang University, Beijing, China
- ᶜ School of Remote Sensing and Information Engineering, Wuhan University, Wuhan, China

*Corresponding author: Shunlin Liang (<shunlin@hku.hk>).*

*Remote Sensing of Environment*, 334 (2026), 115234. DOI: 10.1016/j.rse.2026.115234

Received 28 May 2025. Received in revised form 22 October 2025. Accepted 4 January 2026. Available online 9 January 2026. Edited by Dr Marie Weiss.

© 2026 Elsevier Inc. All rights are reserved, including those for text and data mining, AI training, and similar technologies.

## Highlights

- A multi-source temporal remote sensing foundation model for agricultural mapping.
- A global pre-training dataset with over 25 million images containing temporal information.
- A unified mapping framework that offers superior versatility and performance.

## Abstract

Climate change and population growth intensify the demand for precise agriculture mapping to enhance food security. Such mapping tasks require robust modeling of multi-scale spatiotemporal patterns from fine field textures to landscape context, and from short-term phenology to full growing-season dynamics. Existing methods often process spatial and temporal features separately, limiting their ability to capture essential agricultural dynamics. While transformer-based remote sensing foundation models (RSFMs) offer unified spatiotemporal modeling ability, most of them remain suboptimal: they either use fixed windows that ignore multi-scale crop characteristics or neglect temporal information entirely. To address these gaps, we propose AgriFM, a multi-source, multi-temporal foundation model for agriculture mapping. AgriFM introduces a synchronized spatiotemporal downsampling strategy within a Video Swin Transformer backbone, enabling efficient handling of long and variable-length satellite time series while preserving multi-scale spatial and phenological information. It is pre-trained on a globally representative dataset comprising over 25 million samples from MODIS, Landsat-8/9, and Sentinel-2 with land cover fractions as pre-training supervision. AgriFM further integrates a versatile decoder specifically designed to dynamically fuse multi-source features from different stages of backbone and accommodate varying temporal lengths, thereby supporting consistent and scalable agriculture mapping across diverse satellite sources and task requirements. It supports diverse tasks including agricultural land mapping, field boundary delineation, agricultural land use/land cover mapping, and specific crop mapping (e.g., winter wheat and paddy rice) with different data sources. Comprehensive evaluations show that AgriFM consistently outperforms existing deep learning models and general-purpose RSFMs across multiple agriculture mapping tasks. Codes and models are available at https://github.com/flyakon/AgriFM and https://glass.hku.hk

**Keywords:** Foundation model; Agriculture mapping; Remote sensing; Deep learning

## 1. Introduction

The dual challenges of rapid population growth and intensifying climate change impacts have elevated global food security to a pressing priority (Wheeler and Von Braun, 2013; Singh et al., 2023). Satellite remote sensing has become indispensable for addressing this challenge, providing effective tools for large-scale agricultural monitoring and precise crop mapping (Van Tricht et al., 2023; Fang et al., 2024; Chen et al., 2025b). Recent technological advances have enhanced both the spatial and temporal resolution of Earth observation data (Yuan et al., 2020; Ma et al., 2025; Liang et al., 2021; Jiang et al., 2023), creating unprecedented opportunities for detailed agricultural mapping. However, it simultaneously demands more sophisticated analytical methods capable of extracting meaningful agricultural intelligence from complex spatiotemporal patterns.

The growing demands for accurate agriculture mapping (e.g., agricultural land mapping, agricultural land use/land cover mapping, and crop mapping) have spurred significant methodological evolution, beginning with phenology-based approaches. They utilize the distinct physical attributes of various crops, including their differing reflectance across spectral bands and their unique phenological traits at various growth phases. Examining and detecting the alterations throughout the crop growth cycle can efficiently differentiate various crops (Qiu et al., 2022; Dong et al., 2020; Qiu et al., 2017; Liang et al., 2024; Ashourloo et al., 2022). Qiu et al. (2022) introduced an innovative approach for generating yearly 500-m MODIS-derived national maps of various cropping systems in China, employing phenology-based mapping algorithms and pixel purity thresholds, resulting in an overall accuracy of 89%. Ashourloo et al. (2022) introduced a novel phenology-based approach utilizing Sentinel-2 time-series data for the efficient differentiation of wheat and barley across extensive regions, attaining an overall accuracy exceeding 76%. The issue with these methods is that they require setting different thresholds based on the mapping task and study area, which significantly affects their applicability. For complex scenarios and tasks, this may lead to erroneous or even failed mapping results.

Machine learning methods (Yin et al., 2020; Yang et al., 2023; Xuan et al., 2023; Van Tricht et al., 2023) have, to a certain extent, resolved the issue of adaptability. They establish the relationship between satellite spectral data and agricultural land use/land cover, utilizing algorithms such as Random Forest (Breiman, 2001) and Support Vector Machine (SVM) (Hearst et al., 1998). The effectiveness of machine learning largely depends on obtaining sufficient ground truth data, which is challenging in many scenarios. Van Tricht et al. (2023) introduced the WorldCereal, a globally applicable, seasonally updated crop and irrigation mapping product, which leverages the Random Forest algorithm. Yin et al. (2020) developed a novel method based on the Random Forest algorithm to map the extent and timing of abandoned cropland using the Landsat time series and tested this approach in 14 diverse global study regions. Despite the wide application in agricultural mapping tasks, machine learning methods struggle to simultaneously understand the spatial and temporal information from satellite observations. As a result, they often underperform in complex tasks and lack sufficient processing capacity for large-scale remote sensing data.

Deep learning, as a subset of machine learning methods, has proven to be a potent tool in processing and understanding big data, propelling significant advancements across diverse fields (Li et al., 2021; Miller et al., 2024; Li et al.). Deep learning models include Convolutional Neural Networks (CNNs) (He et al., 2016), Long Short-Term Memory (LSTM) (Yu et al., 2019), and Transformers (Vaswani et al., 2017). Waldner and Diakogiannis (2020) proposed a data-driven method using ResUNet-a, a deep convolutional neural network with a fully connected UNet backbone, for accurate and scalable extraction of field boundaries from satellite data. As CNNs cannot process temporal remote sensing images, some studies have explored the use of 3D CNNs (Hara et al., 2018) or LSTMs to provide temporal features for these tasks. Gallo et al. (2023) proposed an innovative method using 3D Convolutional Neural Networks to process Sentinel-2 time series data, enabling in-season and dynamic crop mapping with real-time updates. Furthermore, some studies have incorporated LSTM to capture additional temporal information, all of which have yielded promising results (Turkoglu et al., 2021; Rußwurm et al., 2023; Barriere et al., 2024).

Recently, transformer models have achieved breakthrough progress in computer vision (Zhang et al., 2024a), remote sensing image processing (Chen et al., 2024), and earth observation tasks (Li et al., 2024). Remote Sensing Foundation Models (RSFMs), built on the basis of transformers, are considered a superior paradigm for handling multi-source temporal remote sensing data (Zhou et al., 2024a). Vision Transformer (ViT) (Dosovitskiy et al., 2021) and Swin Transformer (Liu et al., 2021, 2022) are two prominent transformer architectures utilized in the construction of foundation models. RSFMs typically use a large volume of remote sensing data for pre-training, and then a small amount of labeled data for fine-tuning to accomplish specific tasks (Tan et al., 2023; Zhu et al., 2024; Zhou et al., 2024b; Lu et al., 2024; Zhang et al., 2024b). The key to pre-training is to help the network learn representations from a large amount of remote sensing data (Cong et al., 2022; Reed et al., 2023). Pre-training methods include masked image modeling (MIM) (Hondru et al., 2025) and contrastive learning (CL) (Chen et al., 2020; He et al., 2020; Hondru et al., 2025). In some cases, if a large amount of labeled remote sensing data can be obtained, supervised pre-training is also an effective pre-training method (Feng et al., 2021; Chen et al., 2025a).

Transformer-based RSFMs have shown strong potential in extracting spatiotemporal features from remote sensing data. This ability to model temporal sequences end-to-end and integrate multi-source data makes them particularly promising for agricultural applications, where capturing complete crop growth cycles is critical for accurate mapping (Tseng et al., 2025; Sumbul et al., 2025). Several pioneering studies have begun exploring RSFMs for crop mapping tasks. Fang et al. (2025) developed a rice mapping method using NASA-IBM’s Prithvi foundation model (Jakubik et al., 2023) with Harmonized Landsat and Sentinel-2 (HLS30) data (Claverie et al., 2018) and successfully generated rice distribution maps across Monsoon Asia. Similarly, Qin et al. (2025) proposed a spatiotemporal masking strategy for pretraining a spatiotemporal collaborative learning network (STCLN) to extract informative representations for crop mapping.

While these approaches demonstrate promising results, they predominantly rely on Vision Transformer (ViT) architectures. This preference stems from ViT’s straightforward temporal data processing and relatively lower computational demands during masked image modeling pretraining. However, ViT’s inherent downsampling mechanism and fixed spatiotemporal patch windows may adversely affect crop mapping performance. Previous research (Chen et al., 2017; Huang et al., 2020) has proven that pixel-wise classification tasks require high spatial feature fidelity, yet ViT’s patch embedding operation typically employs aggressive and fixed downsampling (e.g., 16×16 patches), potentially compromising subtle spatial-temporal differences. Although Fang and Qi’s implementations incorporate specialized modifications to mitigate these limitations, such adaptations increase methodological complexity while limiting generalizability.

In contrast, Swin Transformer’s hierarchical feature extraction capability, resembling CNN’s multi-scale processing, appears better suited for agricultural mapping tasks. Like U-Net architectures, Swin Transformer can effectively fuse features across scales to enhance spatial precision (Cao et al., 2022). However, existing Swin-based RSFMs remain scarce and typically ignore temporal information, severely limiting their applicability for crop monitoring. While Video Swin Transformer (Liu et al., 2022) inherently supports joint spatiotemporal processing, few existing RSFMs have adopted it as the backbone architecture.

To address these gaps, this paper first establishes the necessity of simultaneous hierarchical spatiotemporal feature extraction for agriculture mapping, leading to the development of a modified Video Swin Transformer (Liu et al., 2022) architecture where temporal down-sampling is synchronized with spatial down-sampling operations. This modified backbone enables efficient unified processing of long and variable-length satellite time series while preserving critical multi-scale spatial patterns and phenological dynamics. We then develop AgriFM, a multi-source temporal remote sensing foundation model specifically designed for agriculture mapping.

AgriFM leverages temporally rich data streams from MODIS, Landsat-8/9, and Sentinel-2 satellites, pre-trained on a globally representative dataset with supervision from global land cover products. The pretraining dataset comprises over 25 million globally sampled images from MODIS (250 m & 500 m), Landsat-8/9 (30 m), and Sentinel-2 (10 m & 20 m). Leveraging the synchronized spatio-temporal downsampling strategy, we dynamically sample 3–32 frames from each satellite source during every pre-training iteration. By adaptively adjusting the downsampling ratios across temporal scales, feature maps of consistent dimensions can be obtained while accommodating variable sequence lengths. The foundation model thus learns to extract robust representations from diverse temporal contexts, effectively capturing multi-scale phenological patterns across different agricultural monitoring scenarios.

Unlike other RSFMs relying on MIM or CL for pretraining, we incorporate land cover fraction from GLC_FCS30D data (Zhang et al., 2024c) for supervised pretraining. Specifically, we extract image-level land cover fractions within each sample area as regression targets, optimizing with L1 loss. This approach follows established practices demonstrating land cover priors’ effectiveness (Li et al., 2022; Wang et al., 2024). To mitigate the impact of supervision noise caused by inaccuracies in reference products, we implement an auxiliary teacher network with exponential moving average updates, effectively guiding the model toward robust feature learning while filtering out unreliable supervision signals.

AgriFM incorporates a versatile decoder to dynamically fuse extracted multi-scale spatiotemporal representations, supporting diverse agriculture mapping tasks, including agricultural land mapping, field boundary delineation, agricultural land use/ land cover mapping and specific crop mapping (e.g., winter wheat and paddy rice). For systematic evaluation, we compare AgriFM with three representative approaches: (1) ViT-based RSFMs (Prithvi (Jakubik et al., 2023), SatMAE (Cong et al., 2022), Galileo (Tseng et al., 2025), SMARTIES (Sumbul et al., 2025)), (2) Swin-based models without temporal processing (PIS (An et al., 2024), GFM (Mendieta et al., 2023)), and (3) conventional deep learning methods (CNNs / LSTMs). Experimental results demonstrate AgriFM’s consistent superiority, particularly in two crucial aspects: preserving fine-grained spatial details essential for field-level mapping, and effectively modeling long-term temporal patterns critical for crop type analysis, where existing methods show notable limitations. AgriFM achieves unified processing of heterogeneous data sources, variable temporal sequences, and diverse mapping tasks within a single network architecture. This comprehensive method overcomes the traditional need for task-specific model adaptations while delivering robust performance across various tasks.

## 2. Methodology and data

In this section, we will delve into the implementation specifics surrounding the AgriFM. The entire flowchart is graphically represented in Fig. 1 and can be systematically divided into two primary phases. The first phase involves the creation of a large-scale pre-training dataset and the extraction of land cover fractions to serve as pre-training supervision. The second phase pertains to the development of our multi-source temporal foundation model, along with details of the pre-training process. Based on the foundation model AgriFM, a unified mapping framework is achieved through the construction of a versatile decoder and subsequent fine-tuning with labels.

### 2.1. Pre-training data preparation

We build a global pre-training dataset composed of multi-source temporal satellite data and land cover fractions from global land cover product GLC_FCS30D (Zhang et al., 2024c).

#### 2.1.1. Multi-source satellite data for pre-training

Satellite data, serving as the input for the foundation models during pre-training, are indiscriminately collected on a global scale from Sentinel-2, Landsat-8/9 and MODIS. The spatial distribution of these pre-training samples is depicted in Fig. 2.

The MODIS data from the Terra satellite include the surface reflectance products MOD09A1 and MOD09Q1 with the temporal resolution of 8 days and the spatial resolutions of 500 m and 250 m, respectively. The MOD09Q1 product comprises the first two bands at 250 m, and we extract bands 3–7 at 500 m from the MOD09A1 product and then re-sample them to 250 meters. The MODIS data selected for pretraining are from 2020 to 2022.

The Landsat surface reflectance data at 30 m are extracted from the NASA Harmonized Landsat and Sentinel-2 (HLS) project (Claverie et al., 2018). This is a NASA initiative aimed at creating a harmonized surface reflectance product from the Operational Land Imager (OLI) and Multi-Spectral Instrument (MSI) aboard the Landsat-8/9 (L30) and Sentinel-2A/B (S30) remote sensing satellites, respectively. The initiative involves adapting the original projection of Landsat 8/9 to correspond with the projection of Sentinel-2. For the pre-training phase, we globally collect Landsat 8/9 data from HLS L30, with a 30-meter resolution and six bands: Blue, Green, Red, NIR, SWIR 1, and SWIR 2 in 2022. The HLS L30 dataset enhances the native 16-day revisit cycle of individual Landsat satellites to a nominal 4–7 day effective temporal resolution through dual-satellite synergy (Landsat 8/9) and overlapping orbit observations, which are particularly crucial for capturing rapid crop phenological transitions.

We use the Sentinel-2 data’s four bands at 10-m and six bands at 20 m. These bands encompass visible and near-infrared wavelengths, specifically advantageous for differentiating diverse types of vegetation, identifying water bodies, and monitoring urban areas. They include Blue, Green, Red, Red-Edge 1, Red-Edge 2, Red-Edge 3, NIR B08, NIR B08A, SWIR 1, and SWIR 2, and all of them are re-sampled to 10 m spatial resolution. All samples are collected in 2021 and 2022, and with a 5-day temporal resolution.

#### 2.1.2. Land cover product for pre-training supervision

We utilize the GLC_FCS30D (Zhang et al., 2024c) global land cover product for the extraction of land cover fractions for each pre-training sample. These extracted fractions are then used as the pre-training supervision for the foundational model.

GLC_FCS30D is a product of global land cover maps spanning from 1985 to 2022. These maps, which have been generated using Landsat data at a 30 m resolution, contain three levels of land cover and a total of 35 finely classified types. The basic classification types we use for pre-training encompass cropland, forest, shrubland, grassland, wetland, water bodies, bare land, and impervious surfaces.

During the pre-training phase, we segment the original satellite data into 224×224 sized images. For each image, we determine the land cover distribution within the region it covers, and calculate the fractions accordingly (Li et al., 2021). These land cover fractions will then serve as pre-training supervision during the pre-training phase. For any input remote sensing image 𝐈, we first define its geographic footprint. We denote the coordinates of the upper left corner as $[\mathrm{lon}_{\min},\mathrm{lat}_{\max}]$ and those of the lower right corner as $[\mathrm{lon}_{\max},\mathrm{lat}_{\min}]$. The spatial extent $\Omega$ is then defined as the rectangular region spanning these coordinates. From the land cover product $\mathcal L$, we retrieve the corresponding classification map 𝐋 within Ω:

$$
\mathbf L=\mathcal L(i,j),\quad\forall(i,j)\in\Omega,\tag{1}
$$

where $\mathbf L$ denotes the land cover map and $\mathbf L_{i,j}\in\{1,2,\ldots,K\}$ denotes the land cover class at pixel (𝑖,𝑗), with 𝐾 being the total number of land covers. From this step, we extract all pixels in region Ω with upper left coordinates $[\mathrm{lon}_{\min},\mathrm{lat}_{\max}]$ and lower right coordinates $[\mathrm{lon}_{\max},\mathrm{lat}_{\min}]$. In our implementation, we focus on the eight most frequent land covers in the dataset: (1) cropland, (2) forest, (3) shrubland, (4) grassland, (5) wetland, (6) water, (7) bare land, and (8) urban areas. Pixels belonging to other classes are aggregated as background.

The land cover fraction for the k-th land cover class within Ω is denoted as $p_k$ and is computed as:

$$
p_k=\frac{1}{N}\sum_{i=1}^{H}\sum_{j=1}^{W}\mathbb I(\mathbf L_{i,j}=k).\tag{2}
$$

𝑁 = 𝐻×𝑊 is the total number of pixels in Ω. I(…) is the indicator function (1 if true, 0 otherwise). 𝐻 and 𝑊 represent the spatial dimensions of the classification map.

The final land cover fraction feature vector is constructed as:

$$
\mathbf p=[p_0,p_1,p_2,\ldots,p_8]^{T}\in\mathbb R^9,\tag{3}
$$

where $p_1$ to $p_8$ represent the fractional coverage of their respective land cover classes, while $p_0$ denotes the collective fraction of all other categories not explicitly listed, serving as the background or no-data component.

We employ land cover fractions as supervision instead of the commonly used Masked Image Modeling (MIM) approach for three compelling reasons. First, existing studies (Li et al., 2021) have demonstrated that land cover guidance enables models to acquire valuable geographic priors during pre-training. While the precise mechanistic impact remains challenging to quantify, empirical evidence confirms that this constraint significantly improves pre-training efficiency and stability. Methodologically, supervised pre-training aligns with the proven paradigm of early ImageNet pre-training models (Deng et al., 2009), whose effectiveness has been extensively validated. The predominance of MIM largely stems from the scarcity of natural image annotations - a limitation irrelevant to our case, as geo-referenced remote sensing data automatically provides spatially aligned land cover information through geographic coordinates at near-zero annotation cost. This unique advantage allows us to leverage authoritative land cover products while maintaining full scalability.

#### 2.1.3. Pre-training dataset

After the pre-processing, we have constructed a multi-source temporal remote sensing pre-training dataset, which is derived from MODIS, Landsat 8/9, and Sentinel-2 satellite data at 250 m & 500 m, 30 m, and 10 m & 20 m spatial resolution. To meet the input requirements of deep learning models, we randomly select these satellite data and crop the original satellite data into images of 224×224 pixels. For each image, a sequence of time series data is also generated with a minimum length of 16. Land cover fractions are computed to serve as pre-training supervision and the image with only background land cover is abandoned.

The pre-training dataset is comprehensively detailed in the Table 1. For each data source, we construct temporal sequences using at least one full year of observations per region. This ensures that every sample in our dataset captures complete annual vegetation cycles. Specifically, we define three types of temporal sequences corresponding to the model inputs shown in Fig. 1: Sentinel-2 sequences, Landsat sequences, and MODIS sequences. Due to computational constraints during pre-training, we randomly sample 16 temporally ordered frames from each annual sequence as model inputs.

In Table 1, “sequence number” refers to the count of temporal sequences using at least one full year of observations per region, while “total number” indicates the aggregate count of individual images across all sequences. The final pre-training dataset comprises 25,244,211 images in total. Notably, we intentionally avoid spatial alignment between different data sources. As illustrated in Fig. 1, each pre-training step simultaneously processes temporally and spatially independent Sentinel-2, Landsat, and MODIS sequences from different locations and timestamps. The model estimates land cover fractions separately for each data source, enabling robust cross-sensor feature learning while maintaining computational efficiency.

### 2.2. Method

In this section, we introduce our proposed multi-source temporal remote sensing foundation model AgriFM for agricultural mapping. AgriFM is built based on the modified Video Swin Transformer which can accept multi-source temporal remote sensing images as input and extract spatio-temporal features from various downsampling stages. Upon the pre-training of the foundation model, a versatile decoder is formulated. This decoder is capable of accepting features extracted from various stages of downsampling in the foundation model. It is specifically designed to generate a spectrum of mapping results, each correlating to its unique set of labels. The overall structure of the framework is shown in Fig. 3.

#### 2.2.1. Multi-source temporal foundation model

The input data comprises MODIS data symbolized as $\mathbf I_M\in\mathbb R^{7\times T\times H\times W}$, Landsat-8/9 data represented as $\mathbf I_L\in\mathbb R^{6\times T\times H\times W}$, and Sentinel-2 data denoted as $\mathbf I_S\in\mathbb R^{10\times T\times H\times W}$.

To process these multi-source satellite data consistently, we implement separate 3D convolutional patch embedding modules for each modality. Each module employs a single 3D convolutional layer (Conv3D) that simultaneously performs two operations: dividing the input into non-overlapping spatiotemporal patches and projecting them into an embedding space. The kernel size and stride are set identically to the desired patch size $(S_1,D_1,D_1)$, where $S_1$ denotes the temporal patch dimension and $D_1$ the spatial dimension. This configuration ensures comprehensive coverage of the input data cube (Channels × Time × Height × Width) without overlap.

For each input patch, the Conv3D operation flattens the pixel values and applies a learned linear projection, outputting a vector of dimension $C_1=128$. The resulting sequences of patch embeddings, which are referred to as MODIS tokens $\mathbf F_1^M\in\mathbb R^{C_1\times T_1\times H_1\times W_1}$, Landsat tokens $\mathbf F_1^L\in\mathbb R^{C_1\times T_1\times H_1\times W_1}$, and Sentinel tokens $\mathbf F_1^S\in\mathbb R^{C_1\times T_1\times H_1\times W_1}$, form the standardized input to the AgriFM backbone. The output dimensions are determined by the patch size parameters as $T_1=\lfloor T/S_1\rfloor$, $W_1=\lfloor W/D_1\rfloor$, and $H_1=\lfloor H/D_1\rfloor$.

The backbone of AgriFM is constructed based on a modified Video Swin Transformer (Liu et al., 2022). It is proficient in concurrently extracting spatial and temporal features from the input time-series satellite data. The model comprises four hierarchical stages, each containing 2𝑛 alternating Video Swin Transformer layers: even-numbered layers utilize window-based multi-head self-attention (W-MSA) for local spatiotemporal modeling within non-overlapping 𝑀 × 𝑀 × 𝑁 windows, while odd-numbered layers implement shifted window attention (SW-MSA) with shifts along spatial-temporal axes to establish cross-window connections. This dual-attention mechanism effectively balances computational efficiency with global context modeling capabilities.

Our foundation model backbone is constructed with four hierarchical Video Swin Transformer stages, each designed to progressively extract and refine spatiotemporal features from multi-source satellite data. The first stage begins with the aforementioned patch embedding modules that transform raw satellite imagery from different sources into a unified token representation, establishing a common feature space for subsequent processing. The following three stages (2–4) share a consistent structure, each comprising two key components: a patch merging operation that reduces feature map resolution while increasing channel dimension, followed by a series of transformer blocks that perform spatiotemporal feature learning. These transformer blocks maintain the same architecture as the original Video Swin Transformer, employing shifted window attention mechanisms to efficiently capture both local and global dependencies.

This framework is applied consistently across all three satellite data sources (MODIS, Landsat-8/9, and Sentinel-2), with each source processed through identical architectural components. For notational simplicity, we use $\mathbf F_i$ and $\mathbf X_i$ without superscripts generically to represent the patch merging outputs and transformer block outputs at stage 𝑖 for any satellite source. When referring to specific data source, we use superscript notation: $\mathbf F_i^M$, $\mathbf F_i^L$, $\mathbf F_i^S$ and $\mathbf X_i^M$, $\mathbf X_i^L$, $\mathbf X_i^S$ denote the corresponding features for MODIS, Landsat, and Sentinel-2 data respectively.

Our architectural modification centers on the synchronized spatiotemporal downsampling in patch merging operation between stages, which fundamentally differs from conventional approaches that only reduce spatial dimensions. While conventional approaches typically reduce only spatial dimensions, our patch merging module systematically compresses both spatial and temporal resolutions through a coordinated process.

For spatial downsampling, we employ a comprehensive sampling strategy: along both height and width dimensions, we initiate sampling from starting positions ranging from 0 to $D_i-1$ with a consistent stride of $D_i$. This method generates exactly $D_i\times D_i$ distinct sampling patterns, each characterized by unique spatial offsets that collectively ensure complete coverage of the input feature maps. For temporal reduction, we implement mean pooling across $S_i$ consecutive frames along the temporal dimension, effectively consolidating temporal information while preserving the essential characteristics of the input sequence. We then concatenate all resulting features along the channel dimension. This concatenated representation subsequently undergoes a linear projection that expands the channel dimension to $C_{i+1}=2C_i$, while reducing the spatial dimensions by a factor of $D_i$ in both directions and reducing the temporal dimensions by a factor of $S_i$.

This operation transforms features from stage $i$, denoted as $\mathbf F_i\in\mathbb R^{T_i\times H_i\times W_i\times C_i}$, to $\mathbf X_i\in\mathbb R^{T_{i+1}\times H_{i+1}\times W_{i+1}\times C_{i+1}}$, where the output dimensions are computed as:

$$
T_{i+1}=\lfloor T_i/S_i\rfloor,\quad H_{i+1}=\lfloor H_i/D_i\rfloor,\quad W_{i+1}=\lfloor W_i/D_i\rfloor,\quad C_{i+1}=2C_i.\tag{4}
$$

The proposed synchronized spatiotemporal downsampling strategy enables our foundation model to handle dynamically varying input sequence lengths (3–32 frames), making it particularly suitable for agricultural mapping tasks that require flexible temporal modeling across different crop phenological cycles. In the patch embedding module, we set the temporal patch size to 2 for sequences shorter than 16 frames and to 4 for longer sequences, while maintaining a consistent spatial patch size of 4×4. Subsequent patch merging operations (stages 2–4) uniformly apply a temporal downsampling factor of 2. The inherent property of mean pooling ensures graceful handling of edge cases, when the temporal dimension becomes smaller than the downsampling factor, remaining frames are preserved without information loss. This design enables effective processing of various input sequences (3–32 frames) by progressively learning multi-scale temporal patterns through hierarchical stages, capturing phenological characteristics at varying temporal granularities while maintaining computational efficiency.

#### 2.2.2. Supervised pre-training with land cover fractions

For pre-training the foundation model, we employ land cover fractions as the supervisory signal to guide the learning of semantically meaningful representations. The feature transformation from the final backbone output to land cover fraction prediction involves a carefully designed computational process. The stage 4 output $\mathbf X_4\in\mathbb R^{T_4\times H_4\times W_4\times C_4}$ first undergoes spatiotemporal global average pooling to aggregate information across all temporal and spatial positions:

$$
\mathbf x=\frac{1}{T_4\cdot H_4\cdot W_4}\sum_{t=1}^{T_4}\sum_{h=1}^{H_4}\sum_{w=1}^{W_4}\mathbf X_4[:,t,h,w].\tag{5}
$$

This operation collapses the spatiotemporal dimensions while preserving channel-wise information, producing a compact feature vector $\mathbf x\in\mathbb R^{C_4}$ that encapsulates the global characteristics of the input sequence. The resulting vector subsequently passes through a single-hidden-layer multilayer perceptron (MLP) that performs the final regression:

$$
\hat{\mathbf p}=\sigma(\mathbf W_2\cdot\operatorname{ReLU}(\mathbf W_1\mathbf x+\mathbf b_1)+\mathbf b_2),\tag{6}
$$

where $\mathbf W_1\in\mathbb R^{D\times C_4}$ and $\mathbf W_2\in\mathbb R^{K\times D}$ represent the weight matrices of the hidden and output layers respectively, with 𝐷 denoting the hidden dimension and 𝐾 the number of land cover categories. The non-linear transformation through ReLU activation enables complex feature interactions, while the final sigmoid function 𝜎 constrains each element of 𝐩̂ to the range [0,1], representing valid fraction estimates. This pre-training framework forces the model to develop representations that directly correspond to physically meaningful land surface properties, establishing a strong foundation for various downstream agricultural monitoring tasks.

For training objects, we employ the L1 loss function to compute the pre-training losses, utilizing the land cover fractions extracted from GLC_FCS30D as supervision:

$$
L_p=\sum_{i=1}^{N}|\hat{\mathbf p}_i-\mathbf p_i|,\tag{7}
$$

where $\hat{\mathbf p}_i$ and $\mathbf p_i$ correspond to the estimated fractions and the supervised fractions, respectively.

Furthermore, considering the potential for noise interference in the supervised fractions, we implement the mean-teacher method (Tarvainen and Valpola, 2017; Li et al., 2021) to mitigate the possible impact of noise on foundation model pre-training. We construct a duplicate teacher network, mirroring the structure of the original network, while referring to the original network as the student network. During each iteration of pre-training computation, we calculate the fraction as estimated by the teacher network, denoted as 𝐪. We then compute the loss function between this teacher-estimated fraction and the student network’s output 𝐩̂:

$$
L_t=\sum_{i=1}^{N}|\mathbf q_i-\hat{\mathbf p}_i|,\tag{8}
$$

The parameters of the teacher network are not subjected to updates via gradient descent. Rather, they are updated using a moving average method with a minimal step, derived from the student network:

$$
\theta_t=\alpha\cdot\theta_t+(1-\alpha)\cdot\theta_s,\tag{9}
$$

In this equation, $\theta_t$ denotes the teacher network parameters, $\theta_s$ represents the student network parameters, and 𝛼 is a decay factor that governs the pace at which the teacher network parameters are updated.

The mean-teacher framework establishes a symbiotic learning process where the student network learns from both noisy labels and the teacher’s stable predictions, while the teacher gradually integrates the student’s knowledge through exponential moving average (EMA) updates. This mutual refinement, regulated by a high smoothing coefficient (𝛼), ensures consistent convergence direction. As pre-training progresses, the teacher’s parameters evolve into a robust temporal ensemble of the student’s weights, effectively filtering label noise while maintaining consensus between both models.

#### 2.2.3. Versatile decoder for unified mapping

The multi-source temporal foundation model enables the unified crop mapping to process heterogeneous temporal remote sensing data from multiple sources, facilitating feature extraction at different sampling stages. While the foundation model provides powerful feature extraction capabilities, it cannot directly generate mapping results. To effectively utilize these multi-scale temporal features, we design a versatile decoder architecture that unifies various agriculture mapping tasks.

For a given mapping task with 𝐾 input data sources (where 𝐾 represents any combination of MODIS, Landsat-8/9, and Sentinel-2 data sources), the foundation model first extracts features from each source independently. The decoder reconstructs a single crop map through three upsampling layers, each doubling the resolution via upsampling and convolutional layers. Decoder layer 𝑗 fuses two inputs: 1) upsampled features $U_{j-1}$ from the previous layer (initialized with stage 4 encoder outputs $X_4$), and 2) skip-connected features $X_i$ from encoder stage 𝑖 = 4 − 𝑗. Each decoder layer contains four key operations: rearrange, interpolate, concatenate, and feature fusion. Given features $\mathbf F_i\in\mathbb R^{T_i\times H_i\times W_i\times C_i}$ from the $i$-th stage of the foundation model, the rearrange operation combines the temporal and channel dimensions to produce $\mathbf F_i^{\prime}\in\mathbb R^{H_i\times W_i\times(T_i\times C_i)}$. The interpolate function then performs upsampling to match the required spatial dimensions. The concatenate operation merges the upsampled features with the previous decoder layer’s output along the channel dimension, yielding $\mathbf U_j^c\in\mathbb R^{H_i\times W_i\times(K\times C_i+C_{i-1})}$. Finally, the feature fusion module, implemented with two convolutional layers and a batch normalization layer, processes the concatenated features to generate the decoder layer output $\mathbf U_j$.

For tasks requiring auxiliary data inputs, our framework can directly integrate additional feature maps (e.g., from CNNs) by bypassing the rearrange operation. The final decoder output is processed through a classification layer to produce mapping results. The training objective minimizes the cross-entropy loss:

$$
L=-\sum_i y_i\log(\hat y_i)\tag{10}
$$

where $y_i$ denotes the ground truth label and $\hat y_i$ represents the predicted probability. To address the prevalent class imbalance in agriculture mapping tasks, we implement a hard sample mining strategy that focuses learning on challenging examples during training.

### 2.3. Downstream mapping tasks and validation

Since our goal is to construct the foundation model for agriculture mapping, our validation emphasis lies in ensuring the optimal performance of our method when labels are available. On one hand, we seek to validate the efficacy of our proposed AgriFM in handling a variety of agriculture mapping tasks, while on the other hand, we aim to demonstrate that it outperforms the existing remote sensing foundation models. To this end, we have selected five representative tasks across three regions for validation, including 1) agricultural land mapping, 2) field boundary delineation 3) fine-grained agricultural land use/land cover mapping, 4) paddy field mapping, and 5) winter wheat mapping. The satellite data and other detailed information required for validating these tasks are shown in Table 2. The table provides detailed information on all downstream tasks used for evaluating AgriFM. For each task, we specify the geographic region, data split (training/validation/testing), acquisition year, satellite sources, spatial resolution, spectral bands, temporal length (number of observations per sample), number of images, and spatial size (pixel dimensions). The temporal length indicates the input sequence size for each task. The images column represents the total sample count for each split, while size denotes the spatial dimensions of input patches in pixels. The spatial distribution of these data is illustrated in Fig. 4.

#### 2.3.1. Agricultural land mapping, field boundary delineation and agricultural land use/Land cover mapping

For the tasks of agricultural land mapping, field boundary delineation and agricultural land use/land cover mapping in the Auvergne-Rhône-Alpes (ARA) region of France, we derive labels from the EuroCrops dataset (Schneider et al., 2023). EuroCrops is an all-encompassing dataset featuring geo-referenced polygons of agricultural croplands that cover 16 countries within the European Union (EU). It also provides data on specific crop types cultivated across these regions. This dataset allows us to obtain a comprehensive distribution of crops in the region from 2018 to 2020. Using this information, we generate labels for both agricultural land areas and boundaries, and select 16 agricultural land use/land cover types as labels for the agricultural land use/land cover mapping task. We utilize Sentinel-2 data from three consecutive years, 2018, 2019, and 2020, for training, validation, and testing respectively. Similar to the pre-training data processing, we aggregate the 10-meter and 20-meter resolution bands of the Sentinel-2 satellite into a unified 10-meter resolution, resulting in data across 10 spectral bands. For each task, we randomly select 2327 images, each measuring 256 × 256 pixels.

For agricultural land mapping and field boundary delineation, we utilize the first 32 available scenes from the first six months of each year as model inputs. In contrast, the agricultural land use/land cover mapping task employs a distinct temporal sampling strategy: we select 4 scenes per month to construct a 24-scene time series. This design serves dual purposes: (1) to explicitly validate our model’s capability in handling variable-length temporal inputs, and (2) to incorporate prior knowledge from previous year’s cropping patterns. The prior information, extracted using a ResNet50 (He et al., 2016) backbone, is concatenated with the foundation model’s output features. To maintain computational efficiency while ensuring feature richness, we deliberately limit the input sequence to 24 frames for this specific task. These experiments are designed to assess the effectiveness of our method in addressing high-resolution mapping tasks over extended temporal scales.

#### 2.3.2. Paddy rice mapping in monsoon Asia

For the task of rice mapping, we adopt the method proposed by Fang et al. (2025) to generate labels from areas of high confidence by comparing and integrating existing products. We select five HLS30 (Harmonized Landsat and Sentinel-2) images from the first six months of 2019, prioritizing those with minimal cloud coverage, to serve as input data. Given that rice is typically cultivated in regions with high cloud coverage, the inclusion of additional temporal data is generally advantageous. Thus, we enrich our dataset with MODIS data, which boasts a higher temporal resolution. Both data sources, despite their differing resolutions, are effectively harnessed for rice mapping. This task is designed to evaluate the efficacy of our method in rice mapping and demonstrate how our proposed method can effectively leverage the benefits of integrating multiple data sources.

Specifically, the rice mapping tasks are conducted in the Monsoon Asia region, utilizing 2019 data for training, validation, and testing. The input data are sourced from both HLS30 and MODIS, with respective resolutions of 30 m and 250 m, and providing 6 and 7 spectral bands. The sequence length for the HLS30 and MODIS data is 5 and 46, respectively. In total, 3039 images are used for training, while 1013 images are used for both validation and testing. The image sizes for the HLS30 and MODIS data are 224 and 56, respectively.

#### 2.3.3. Winter wheat mapping in Asia

For the task of winter wheat mapping, we follow the method proposed by Li et al. to generate labels for winter wheat in Asia based on the WorldCereal product (Van Tricht et al., 2023). In accordance with the growth cycle of winter wheat in Asia, we select one MODIS image per month from August 2020 to June 2021 to form the training input sequence. Specifically, the winter wheat mapping tasks are carried out in Asia, using MODIS data for training, validation, and testing. The input data are derived from MODIS with a resolution of 250 m, providing 7 spectral bands. The sequence length for the MODIS data is 11. In total, 2711 images are used for training, 636 images for validation, and 569 images for testing. The image size for the MODIS data is 512.

#### 2.3.4. Multi-source mapping tasks

To evaluate the cross-spatial generalization capabilities of AgriFM, we construct a multi-source dataset incorporating Sentinel-2, Landsat 8/9, and MODIS satellite imagery with varying temporal configurations. For Sentinel-2, we utilize 32 temporal observations for agricultural land mapping and field boundary delineation, and 24 observations for agricultural land use/cover mapping. Landsat 8/9 data contain 12 frames, while MODIS provides 44 temporal observations. This configuration enables systematic analysis of model performance across different spatial resolutions and temporal densities.

The dataset design specifically addresses cross-spatial generalization by including both single-source and multi-source combinations. We evaluate pure Sentinel-2 scenarios against Landsat-only, Landsat-MODIS, and Landsat-Sentinel fusion setups, allowing direct comparison of how different spatial and temporal characteristics affect mapping accuracy across all agricultural tasks. This structured approach provides comprehensive insights into the model’s ability to leverage complementary information from multi-resolution satellite systems.

#### 2.3.5. Validation

We use precision (P), recall (R), F1 score (F1), and Overall Accuracy (OA) as our validation metrics:

$$
\begin{aligned}P&=\frac{TP}{TP+FP},\\R&=\frac{TP}{TP+FN},\\F1&=2\cdot\frac{P\cdot R}{P+R},\\OA&=\frac{TP+TN}{TP+FP+TN+FN}.\end{aligned}\tag{11}
$$

where 𝑇𝑃,𝐹𝑃,𝑇𝑁,𝐹𝑁 represent the number of true positive samples, false positive samples, true negative samples and false negative samples.

To comprehensively evaluate AgriFM’s performance, we conduct comparisons across three distinct methodological categories. First, we examine conventional deep learning architectures widely adopted in various mapping tasks: (1) A CNN (VGG16 variant (Simonyan and Zisserman, 2015)) treating temporal observations as additional input channels; (2) A CNN-LSTM hybrid extracting spatial features per timestep using VGG16 followed by temporal modeling through LSTM; and (3) A 3D CNN processing spatiotemporal cubes (height × width × time × bands). All baselines employ identical decoder structures and training protocols to isolate architectural differences, ensuring fair comparison of their spatiotemporal representation capabilities. While more advanced CNN variants (e.g., ResNet50 (He et al., 2016)) exist, VGG16 provides a balanced representation of CNN capabilities through its straightforward yet effective hierarchical feature extraction design. This choice allows us to focus on comparing fundamental architectural paradigms, CNNs versus transformer-based foundation models, rather than optimizing performance through model-specific refinements.

Second, we compare against ViT-based foundation models that incorporate temporal information during pretraining. Specifically, we evaluate SatMAE (Cong et al., 2022) (using Landsat-8 data) and Prithvi (Jakubik et al., 2023) (trained on HLS30 data), which represent the most temporally-aware open-source RSFMs currently available, despite their limited sequence lengths. In addition, we also incorporate some recently released RSFMs, Galileo (Tseng et al., 2025) and SMARTIES (Sumbul et al., 2025) to verify our method’s effectiveness. These comparisons reveal how feature fusion strategies and hierarchical representations impact mapping precision, particularly for crops with subtle spectral-temporal signatures.

Third, we analyze PIS (An et al., 2024) and GFM (Mendieta et al., 2023), two Swin Transformer-based foundation models lacking explicit temporal processing. While sharing similar backbone architecture and pretraining data scale with our approach, their non-temporal designs help isolate the benefits of our temporal-aware pretraining strategy. Although they use the Swin Transformer as their backbone, we can reuse some weights as pre-trained weights of the video Swin Transformer and adopt the same architecture as our method for comparison.

#### 2.3.6. Implementation details

We develop our codes using Python 3.11 and PyTorch-2.0. During the pre-training phase, the network learning rate is set to 1e-5. To ensure the stability of pre-training, the learning rate gradually increases from 1e-7 to 1e-5 over the first 5000 iterations, after which it gradually decreases throughout the pre-training process until it reaches 1e-6. The pre-training phase lasts for 50 epochs. The training is carried out on ten L40 GPUs, with a batch size of 80. The coefficient for the moving average is set to 0.001.

For downstream mapping tasks, we employ the same network structure, that is, the unified mapping framework that we constructed. The learning rate is set to 6e-5. All experiments are conducted on four L40 GPUs, with a batch size of 16, and last for 50 epochs. We select the model that performs best on the validation dataset as our final result.

## 3. Agricultural land mapping and field boundary delineation

This experiment evaluates the AgriFM’s performance for cropland mapping and field boundary delineation with time series Sentinel-2 images. Utilizing three consecutive years (2018-2020) of Sentinel-2 data over France’s Auvergne-Rhône-Alpes (ARA) region, we process 10 spectral bands aggregated to 10 m resolution, with 32 temporal steps per annual sequence. The dataset comprises 2327 geo-referenced tiles (256×256 pixels) per year, strictly partitioned by temporal years: 2018 for training, 2019 for validation, and 2020 for testing. Boundary delineation presents distinct challenges compared to cropland mapping, requiring precise field edge detection that demands higher spatial granularity (d’Andrimont et al., 2023; Persello et al., 2023).

As detailed in Tables 3 and 4, we systematically evaluate three methodological categories: (1) CNN variants (CNN, CNN-LSTM, 3DCNN) representing conventional deep learning approaches; (2) ViT-based methods (SatMAE, Prithvi, Galileo and SMARTIES) as current mainstream remote sensing foundation models pretrained with temporal data; and (3) Swin transformer-based methods (PIS, GFM, AgriFM-scratch) demonstrating hierarchical feature extraction’s impact on agricultural mapping. Notably, backbones of PIS and GFM are Swin transformers and don’t adopt temporal data. We adaptively rearrange their partial parameters to initialize our Video Swin Transformer, enabling comparison of temporal-agnostic pretraining effects. AgriFM-scratch serves as the randomly initialized control. The “Positive” column specifies agricultural land / boundary-specific metrics, while “Average” incorporates background class performance. Fig. 5 visually contrasts core metrics (Precision / Recall / F1) across methods, and Fig. 7 showcases regional mapping outputs where green area denotes cropland and red area indicates boundaries.

For agricultural land mapping (Table 3), CNN architectures demonstrate strong baseline performance, with CNN-LSTM leading at 80.39% F1-score due to its explicit spatiotemporal fusion design. 3DCNN achieves only 77.93% F1 despite 3D convolutions. This shows that simply adding 3D convolution does not guarantee better spatiotemporal modeling, and also shows that the 3D convolution in traditional deep learning methods for processing spatiotemporal data may have insufficient information extraction capabilities for mapping tasks. ViT-based foundation models trail slightly at 73.69%, 75.73%, 76.80% and 74.76% respectively, confirming ViT’s architectural constraints. The 16×16 patch embedding causes irreversible spatial detail loss (evident in Fig. 7’s blurred boundaries). While increasing input resolution could theoretically mitigate this issue, the computational cost becomes prohibitive for temporal sequences while distorting original resolution relationships. The Swin-based PIS and GFM achieve 79.01% and 81.06% F1, outperforming all ViT variants and underscoring hierarchical features’ importance, despite their non-temporal pretraining. AgriFM dominates with 83.09% F1, affirming both Video Swin’s architectural superiority for agricultural mapping and the added value of temporal-aware pretraining.

Boundary delineation (Table 4) further accentuates methodological differences. ViT-based methods performance plummets (Prithvi: 53.45% F1; Galileo: 62.51%; SatMAE: 62.50% F1; SMARTIES: 59.92% F1), consistent with Fig. 6’s oversmoothed edges—ViT’s aggressive downsampling struggles with sub-pixel boundary variations. CNN-LSTM maintains relative robustness (72.20% F1). PIS and GFM show architectural promise (71.20% F1 and 72.38% F1) but still trail AgriFM by 5.07% and 3.89%, primarily due to lacking temporal pretraining. Intriguingly, randomly initialized AgriFM-scratch achieves 72.13% F1, merely 4.14% below AgriFM, suggesting hierarchical backbone inherently excels at spatial sensitivity while temporal pretraining provides systematic refinement. The underperformance of PIS and GFM versus Agri-scratch highlights incompatibilities when rearranging non-temporal pretrained weights, justifying our dedicated spatiotemporal pretraining strategy.

Three principal conclusions emerge from above experiments and analysis: (1) ViT’s aggressive downsampling fundamentally limits agricultural applications requiring fine spatial outputs; (2) Video Swin transformer’s hierarchical design shows superior potential when combined with temporal pretraining; (3) AgriFM synergizes architectural and pretraining innovations to deliver both global spatiotemporal understanding and pixel-level precision.

We utilize our trained AgriFM to generate a map of cropland and its boundaries in the ARA region of France for the year 2020, as illustrated in Fig. 7. The green areas represent cropland, while the red areas delineate the boundaries of this cropland.

As indicated in the generated maps, our proposed model AgriFM demonstrates high effectiveness in mapping cropland and delineating its boundaries. However, it is worth noting that in areas where cropland is less dense, instances of under-detection may occur. Furthermore, while the method excels at defining boundaries within the cropland, the discontinuity at the borders of the cropland presents a challenge. This is an inherent limitation of the approach we have employed, as the paradigm rooted in semantic segmentation cannot ensure the continuity of the segmentation results.

## 4. Agricultural land use / land cover mapping

This experiment specifically assesses AgriFM’s capability to recognize agricultural land use / land cover during early growth stages—a critical requirement for proactive agricultural management. Leveraging the same Sentinel-2 dataset (10 m resolution, 10 spectral bands) and spatial coverage (ARA region, France) as the agricultural land mapping task, we specifically target classification of 16 major classes during their initial six-month growth phases using 2018–2020 data. The temporal sequence construction adopts a stratified sampling approach: four observations per month are selected, generating 24 temporal observations that capture early phenological development. The 2327 tiles per year maintain strict temporal isolation: 2018 (training), 2019 (validation), and 2020 (testing).

As shown in Table 5, we systematically compare various methods using four metrics: precision, recall, F1-score, and overall accuracy (OA). Fig. 8 presents three complementary visualizations: (a) bar charts comparing F1 scores, (b) radar plots showing metric balance, and (c) line graphs analyzing F1-scores across land cover / land use ordered by training sample frequency (low to high). Fig. 9 further displays spatial mapping comparisons in representative regions.

The results demonstrate AgriFM’s clear superiority with 60.49% F1 and 77.38% OA. Architecturally similar approaches (PIS: 54.51% F1; GFM: 57.75%; AgriFM-scratch: 54.82% F1) also significantly outperform alternatives. Notably, the performance gaps between CNN / ViT methods and AgriFM (13-15% F1) are markedly larger than in the agricultural land mapping task, underscoring the heightened challenge of agricultural land use/land cover mapping requiring precise spatiotemporal feature coordination. Three key observations emerge: (1) CNN variants (best: CNN-LSTM 44.29% F1) excel at spatial feature fusion but lack temporal modeling capacity; (2) ViT-based methods (best: SMARTIES 47.65% F1) leverage global attention for temporal modeling but sacrifice spatial detail; (3) AgriFM uniquely integrates both capabilities through multi-source temporal modeling and pretraining.

Fig. 8(c) reveals distinct response patterns to class imbalance. ViT-based methods show advantages for rare classes (left side), benefiting from global temporal context capture. Conversely, CNNs outperform ViTs for dominant classes (right side), where local spatial features prove more discriminative. AgriFM maintains remarkably stable performance across all frequency categories, achieving high F1 improvement for rare classes versus suboptimal methods.

Spatial results in Fig. 9 exhibit three characteristic patterns: (1) CNN variants preserve field boundaries but suffer from misclassification; (2) ViT methods show superior class discrimination but blurred boundaries and small-field omissions; (3) AgriFM achieves both accurate identification and sharp boundary delineation. These findings collectively validate that hierarchical temporal modeling synergistically optimizes classification accuracy and spatial precision.

Three principal conclusions emerge from the above analysis: First, agricultural land use / land cover demands delicate balance between temporal and spatial feature extraction that conventional single-advantage architectures cannot provide. Second, multi-source temporal pretraining effectively mitigates class imbalance challenges. Third, AgriFM’s unified design delivers optimal performance across all scenarios, establishing a new paradigm for precision agriculture. These insights provide both theoretical and practical guidance for agricultural remote sensing model development.

We also employ our trained AgriFM to generate a map of agricultural land use / land cover in the ARA region of France for the year 2020, as depicted in Fig. 10. Our model leverages satellite data from the first half of the year, ensuring an accurate mapping of crop distribution in the first half of each year. The map produced by our method effectively reflects the actual crop planting scenario for that year. As can be observed from the figure, there is a high level of crop diversity within the same area, yet our method successfully differentiates between different land use / land covers.

## 5. Paddy rice mapping in monsoon Asia

This experiment evaluates AgriFM’s capacity to utilize temporal satellite data for paddy rice mapping in Asia. We utilize Harmonized Landsat-Sentinel (HLS30) imagery (30 m spatial resolution, 6 spectral bands, 5 temporal steps) across Monsoon Asia’s rice cultivation belt during 2019. A total of 3039 training samples, 1013 validation samples, and 1013 test samples are drawn from high-confidence rice parcels identified through consensus of existing products. Input sequences span the critical rice-growing period (January–June).

The experimental results in Table 6 demonstrate the comparative performance of different methods for paddy rice mapping across Monsoon Asia using HLS30 data. All models were tested under consistent conditions. Fig. 11 shows some representative rice mapping results.

Swin-based methods consistently outperform other architectures, with PIS achieving 86.49% F1 and GFM 86.31% F1. This advantage over CNN variants (best: CNN at 85.85% F1) and ViT models (best: Galileo at 84.79% F1) confirms the superiority of hierarchical feature extraction for rice mapping. Notably, the randomly initialized Swin-scratch shows competitive performance (85.25% F1), suggesting the inherent suitability of Swin’s architecture for agricultural patterns.

Further analysis reveals that AgriFM achieves the highest overall performance, with an F1 score of 86.97% for paddy rice mapping, outperforming all other methods including state-of-the-art Swin-based models like PIS and GFM. This improvement can be attributed to AgriFM’s ability to effectively leverage multi-source temporal data and its synchronized spatio-temporal downsampling strategy, which enhances feature representation for complex phenological patterns. Specifically, AgriFM excels in precision (84.03%) while maintaining high recall (90.12%), indicating a better balance in minimizing false positives and capturing true rice parcels. The superior performance across all average metrics (precision: 89.93%, recall: 91.54%, F1: 90.67%, OA: 92.14%) underscores its robustness and generalizability in diverse rice-growing regions. Compared to AgriFM-scratch, which relies solely on architectural advantages, the pre-trained AgriFM demonstrates the added value of land cover fraction supervision and pre-training, leading to more reliable mappings. These results highlight AgriFM’s potential as a versatile foundation model for precise agricultural monitoring in challenging, large-scale environments.

## 6. Winter wheat mapping in Asia

This experiment validates the AgriFM’s performance on Asia’s winter wheat mapping. We process MODIS monthly composites (250 m&500 m spatial resolution, 7 spectral bands) spanning 11 critical growth stages from pre-sowing (August 2020) to harvest (June 2021). The dataset comprises 2711 training, 636 validation, and 569 testing tiles (512×512 pixels), geographically stratified to represent diverse agroclimatic zones from the North China Plain to Central Asian steppes.

Table 7 presents a comprehensive evaluation of winter wheat mapping across Asia using low-resolution satellite data. Fig. 12 shows some representative visualizations for winter wheat mapping. AgriFM achieves state-of-the-art performance with 75.40% wheat F1-score and 97.11% overall accuracy (OA), outperforming Prithvi (66.61% F1, 95.96% OA) and SatMAE (67.17% F1, 96.23% OA) by significant margins.

Several key observations emerge from the comparative analysis. First, Swin-based methods consistently dominate the rankings, with PIS (74.47% F1), GFM (74.33% F1) and Swin-scratch (74.23% F1) already surpassing all CNN and ViT variants. This 4–8% F1 advantage over ViT models particularly highlights the importance of hierarchical feature extraction when working with low-resolution inputs. Notably, the standard CNN achieves better performance (70.17% F1) than more complex 3DCNN (67.69% F1) and CNN-LSTM (68.27% F1) architectures, suggesting that simple spatial feature extractors may be more effective than sophisticated spatiotemporal designs for this specific task.

The superior performance of AgriFM can be attributed to two synergistic factors. First, its MODIS-specific pretraining captures unique phenological patterns critical for winter wheat identification - an advantage missing in other models. Second, the architecture’s multi-source design enables exceptional feature extraction from low-resolution data, indicating superior detection of true wheat areas. This combination proves especially valuable for winter wheat mapping, where the crop’s distinct growth stages create temporally identifiable signatures in MODIS data.

In addition, while winter wheat’s strong phenological characteristics make it relatively distinguishable from other crops, the performance gaps between methods are larger than those observed in rice mapping (Table 6). This accentuates our model’s specialized capabilities - the 4.4% F1 improvement over ViT models and 5.68% over CNNs demonstrates AgriFM’s particular aptitude for leveraging subtle temporal cues in coarse-resolution data.

## 7. Discussions

### 7.1. Data-efficiency evaluation of foundation models with varying fine-tuning samples

To comprehensively evaluate the data efficiency of different foundation models, we conducted extensive experiments across five agricultural mapping tasks with progressively reduced training data ratios (from 100% to 5%). This analysis aims to assess the robustness and generalization capability of foundation models when facing limited annotated samples, which is a common challenge in real-world agricultural applications. The experimental setup follows the standard fine-tuning protocol where models pre-trained on large-scale datasets are adapted to downstream tasks with varying amounts of supervised data (Marsocci et al., 2025). Table 8 presents the detailed performance comparison across all training ratios and tasks, while Fig. 13 illustrates the performance trends through line charts, with the first five subplots corresponding to individual tasks and the final subplot showing the averaged performance across all tasks.

The experimental results demonstrate that our proposed AgriFM consistently achieve superior performance across nearly all tasks and training ratios, confirming its exceptional capability in handling data-scarce scenarios. For agricultural land mapping and field boundary delineation tasks, AgriFM maintains a substantial performance advantage throughout all data regimes, with improvements of 2–5% over the second-best methods. This consistent superiority suggests that the representations learned by AgriFM are particularly well-suited for these fundamental agricultural mapping tasks, even when fine-tuning samples are severely limited.

However, a distinct pattern emerges for the more complex agricultural land use/cover mapping task, where all models experience rapid performance degradation as training data decreases. While AgriFM still achieves the best performance in this challenging scenario, the dramatic performance drop across all models underscores that complex fine-grained classification tasks inherently require substantial annotated data to maintain satisfactory performance levels. This observation highlights an important limitation of current foundation models and suggests that for such detailed classification problems, having adequate training samples remains crucial.

For specific crop mapping tasks including paddy rice and winter wheat, AgriFM not only achieves the best performance under full data conditions but also demonstrates particularly significant advantages in low-data regimes. The performance gap between AgriFM and other foundation models widens notably when training data is reduced to 20% or lower, indicating that our model’s pre-training strategy effectively captures crop-specific phenological patterns that transfer well even with minimal fine-tuning samples. This characteristic is especially valuable for practical applications where collecting large annotated datasets for specific crops may be challenging or costly.

In summary, these comprehensive experiments validate AgriFM’s superior data efficiency and robustness across diverse agricultural mapping tasks. The consistent performance advantage, particularly in low-data scenarios, demonstrates that our method learns more transferable representations during pre-training which require less supervised data for effective adaptation to downstream tasks. These findings position AgriFM as a practical solution for agricultural monitoring applications where annotated data may be limited, while also highlighting the ongoing challenges in complex fine-grained classification scenarios.

### 7.2. Ablation study on key components of AgriFM

To systematically evaluate the contribution of each component in our proposed AgriFM framework, we conduct comprehensive ablation studies focusing on both pre-training strategies and architectural designs. The experiments are designed to isolate and quantify the impact of four key pre-training elements: (1) the mean-teacher framework for handling label noise in land cover products, (2) land cover fraction supervision during pre-training, (3) multi-source data integration across MODIS, Landsat, and Sentinel-2, and (4) multi-temporal sampling with variable sequence lengths (3–32 frames). Additionally, we analyze the effectiveness of our synchronized temporal downsampling strategy in balancing computational efficiency and performance. For the multi-source ablation, when disabled, we pre-train three separate models using individual data sources and fine-tune each downstream task with the model corresponding to its input data source. Similarly, for the multi-temporal ablation, the disabled setting employs the conventional fixed 16-frame input commonly used in video foundation models.

The results presented in Table 9 demonstrate the progressive improvement achieved by incorporating each component into our framework. Starting from a baseline without mean-teacher and land cover supervision (first row), we observe that adding land cover supervision provides mixed benefits, showing improvements in some tasks while slightly decreasing performance in others. This suggests that while land cover supervision provides valuable semantic guidance, its effectiveness can be limited by label noise in the absence of proper regularization. The incorporation of multi-source data consistently enhances performance across most tasks, particularly benefiting agricultural land mapping and boundary delineation. Notably, the mean-teacher framework emerges as a crucial component, substantially boosting performance across all tasks when combined with other elements. The complete AgriFM configuration with all components achieves the best overall performance, with particularly remarkable improvements in winter wheat mapping (76.65% F1) and boundary delineation (76.27% F1), demonstrating the synergistic effect of integrating these complementary design choices.

Table 10 presents a focused analysis of our synchronized temporal downsampling strategy, comparing both performance and computational requirements against a baseline without temporal downsampling. The metrics include: time (total training hours), Mem/b (memory consumption per batch in GB, with batch size indicated after the slash), and FLOPs (floating point operations in GigaFLOPs). While the non-downsampling variant achieves marginally higher performance in agricultural land mapping (83.53% vs 83.09%), it suffers significant performance degradation in agricultural land use / land cover mapping (57.58% vs 60.49%). More importantly, the computational advantages of our approach are substantial, reducing training time by approximately 40–45%, memory consumption by 15–33%, and FLOPs by 60–70% across different tasks. This efficiency gain is particularly valuable for large-scale agricultural monitoring applications where computational resources are often constrained.

These ablation studies collectively demonstrate that each component in AgriFM contributes meaningfully to its overall effectiveness, with the full configuration achieving an optimal balance between performance and efficiency. The synchronized temporal downsampling strategy emerges as particularly crucial, enabling efficient processing of long temporal sequences while maintaining competitive performance across diverse agricultural mapping tasks.

### 7.3. Cross-temporal and cross-source generalization analysis

To address the critical aspect of foundation model generalization capabilities, we conducted comprehensive experiments to validate AgriFM’s generalization capabilities across temporal dimensions and sources with different spatial resolutions. These experiments assess the model’s adaptability to varying input configurations, including different temporal sequence lengths and diverse satellite data sources with varying spatial resolutions. The cross-temporal analysis evaluates performance stability across different temporal contexts, while the cross-spatial analysis examines the model’s ability to leverage multi-resolution satellite data for enhanced agricultural mapping.

The temporal generalization analysis examines model performance with input sequence lengths ranging from 4 to 24 frames. As demonstrated in Table 11 and Fig. 14, AgriFM consistently outperforms all competing foundation models across all temporal configurations. Notably, while most models exhibit performance degradation with shorter sequences, AgriFM maintains robust performance even with 12-frame inputs (59.00% mF1), demonstrating only a marginal 1.49% decrease from the 24-frame configuration. This temporal robustness stems from our synchronized spatio-temporal downsampling strategy, which enables effective feature extraction regardless of input sequence length.

The cross-source generalization analysis, presented in Table 12, reveals insightful patterns about AgriFM’s ability to leverage diverse satellite data sources. Sentinel-2 data (10 m resolution) serves as our high-resolution baseline, providing the highest individual performance across most tasks due to its superior spatial and temporal resolution. However, its temporal coverage is limited to post-2017 data. Landsat 8/9 data (30 m resolution) with 12 monthly frames shows consistently lower performance than Sentinel-2, with particularly pronounced degradation in complex tasks like agricultural land use/cover mapping (33.59% vs 60.49% mF1).

The integration of MODIS data with its comprehensive 44-frame annual coverage demonstrates complementary benefits. For cropland mapping, the Landsat+MODIS combination (83.14% F1) surpasses Sentinel-2 alone (83.09% F1), with similar improvements observed across other tasks. This suggests that MODIS’s dense temporal sampling provides valuable phenological information that compensates for its coarser spatial resolution. Furthermore, the fusion of Sentinel-2 and Landsat data yields substantial improvements in agricultural land mapping (85.61% vs 83.09% F1) and field boundary delineation (78.39% vs 76.27% F1), indicating that the complementary characteristics of these sensors enhance spatial feature extraction.

However, for the more complex agricultural land use/cover mapping task, the benefits of data fusion are more nuanced. While Sentinel-2 alone achieves 60.49% mF1, the addition of Landsat data provides only marginal improvement (60.57% mF1), suggesting that Landsat’s limited additional information has minimal impact on fine-grained classification performance. This pattern highlights that while multi-source integration generally benefits agricultural mapping tasks, its effectiveness is task-dependent, with complex classification problems requiring the high-quality features provided by premium data sources like Sentinel-2.

These comprehensive experiments demonstrate that AgriFM possesses strong cross-temporal and cross-source generalization capabilities, effectively leveraging diverse temporal sequences and multi-resolution satellite data to enhance agricultural mapping performance across various tasks and configurations.

### 7.4. Limitations and future directions

While the proposed AgriFM demonstrates strong performance across multiple agricultural mapping tasks, we acknowledge several limitations that point to valuable future research directions. This part focuses on two primary aspects: the data alignment strategy employed during pre-training and the generalizability beyond the current application scope.

Data alignment strategy: Our method employs a non-paired multi-source learning strategy, which differs from conventional approaches that require spatial alignment across different satellite sensors. This design choice is supported by the use of land cover fraction supervision, which serves as a semantic bridge that enables feature-space alignment across varying spatial resolutions and sensor characteristics. The land cover fractions provide a consistent learning target that transcends the specific geometric properties of individual sensors, allowing the model to learn robust representations that are invariant to the particularities of each data source.

While our non-paired approach has demonstrated effectiveness in learning transferable representations, future work could explore the complementary benefits of paired multi-source data. A carefully constructed fully-aligned dataset with land cover supervision would enable more direct comparisons between alignment strategies and potentially reveal additional insights about cross-sensor relationships. Such investigations could further advance our understanding of optimal strategies for integrating heterogeneous remote sensing data in foundation model development.

Versatility of decoder: The current architecture of decoder, though unified across different mapping tasks, still requires task-specific fine-tuning and may not generalize effectively to fundamentally different problem paradigms beyond dense spatial prediction. Specifically, our decoder is not optimized for tasks such as site-based regression, point prediction, or other non-spatial learning objectives that diverge from the pixel-wise mapping framework. This limitation stems from our design focus on addressing the specific challenges of agricultural land monitoring, where the output consistently takes the form of spatial maps derived from satellite image sequences.

Looking forward, several promising directions emerge for enhancing decoder generalizability. Future work could explore the development of truly task-agnostic decoders through multi-task learning frameworks that simultaneously handle diverse agricultural monitoring objectives. Additionally, investigating dynamic decoder architectures that can adapt their structure based on task requirements presents an exciting research avenue. The integration of prompt-based mechanisms or task-conditioning approaches could further improve the decoder’s flexibility across different agricultural applications. Another valuable direction involves extending the decoder’s capabilities beyond traditional classification tasks to encompass regression-based agricultural monitoring, such as yield prediction or biophysical parameter estimation, while maintaining the architectural efficiency that characterizes our current design.

Spatial generalization of remote sensing foundation models: The geographical scope of our pre-training data remains limited compared to the global coverage of modern satellite systems. The fundamental question of how to optimize pre-training strategies for maximum geographical transferability needs deeper investigation. Unlike other domains where data can be considered independent samples, remote sensing observations are intrinsically spatial-dependent and constrained to Earth’s surface. This unique characteristic raises important questions about whether including specific geographical regions during pre-training systematically improves downstream performance in those same regions.

The development of truly global foundation models presents both unprecedented opportunities and substantial challenges. The construction of a comprehensive global temporal dataset would require huge storage and computing capabilities. However, such an investment could yield significant returns, potentially enabling robust zero-shot generalization through integration with multi-modal data sources like existing global products and language models. The parallel with scaling laws in language models suggests that increased data coverage and model capacity may systematically improve performance, though the unique spatial constraints of geographical data may introduce fundamentally different scaling behaviors that merit dedicated investigation.

## 8. Conclusion

This paper first addresses and validates the necessity of simultaneous hierarchical spatiotemporal feature extraction for crop mapping. It leads to the development of a modified Video Swin Transformer architecture where temporal down-sampling is synchronized with spatial down-sampling operations. Capitalizing on this finding, we introduce AgriFM, a multi-source temporal remote sensing foundation model with specialized spatiotemporal modeling for agricultural crop mapping. AgriFM integrates multi-source satellite data including MODIS, Landsat-8/9, and Sentinel-2, and employs geographical land cover products for supervised pre-training. It effectively addresses the limitations of existing RSFMs, ensuring the incorporation of multi-resolution data, providing comprehensive coverage of the crop growth cycle, optimizing the use of geographical information, and offering a unified framework for a wide array of crop mapping tasks. These tasks include, but are not limited to, agricultural land mapping, field boundary delineation, and specific tasks like winter wheat and rice mapping. The effectiveness and adaptability of AgriFM have been substantiated through superior performance across a variety of crop mapping tasks, demonstrating its potential as an immediately applicable solution for leveraging deep learning in more precise and efficient crop mapping.

The significance of this method lies not only in its immediate practical application but also in its potential for future advancements in this critical field. With the escalating global population growth and climate change, food security has become a pressing issue requiring efficient crop mapping, and satellite remote sensing plays a pivotal role in this regard. However, the challenges presented by current methods necessitate the development of more efficient and precise models such as AgriFM. By addressing the limitations of existing RSFMs and providing a comprehensive framework for diverse tasks, AgriFM paves the way for future advancements in crop mapping, contributing significantly to the efforts towards achieving global food security.

Despite the agricultural applications, the natural extension of this work lies in assessing the model’s generalizability to other Earth observation tasks. Many geo-spatial applications similarly require simultaneous processing of spatiotemporal data, suggesting our foundation model could serve as a versatile backbone. However, task-specific adaptations—particularly in decoder design—remain necessary. For vegetation parameter estimation (e.g., LAI and FVC), for instance, the decoder must generate time-specific outputs rather than integrated predictions. While Swin Transformer outperforms other architectures for crop mapping, performance variations across tasks are substantial. For certain image classification or regression tasks, ViT-based methods may still prevail due to their global representation capabilities.

Our results confirm that pretraining significantly boosts performance, especially for complex tasks. However, architectural suitability remains equally crucial. This study’s practical implication is clear: for agriculture mapping tasks, Video Swin Transformer should be the architecture of first consideration, with domain-specific pretraining then applied for additional gains. This two-stage approach—selecting the optimal architecture followed by targeted pretraining—proves more effective than relying solely on either component.

Regarding pretraining strategies, while masked image modeling and contrastive learning dominate current practice, our choice of land cover supervision offers distinct advantages. Existing studies have demonstrated the value of incorporating remote sensing-specific knowledge into pretraining. As a fundamental geographic prior, land cover information provides rich semantic guidance. This raises intriguing possibilities—many other Earth observation products (e.g., biomass, soil moisture) could theoretically serve as pretraining supervision, though their effectiveness requires systematic evaluation.

## CRediT authorship contribution statement

Wenyuan Li: Writing – review & editing, Writing – original draft, Visualization, Validation, Software, Resources, Methodology, Formal analysis, Data curation, Conceptualization. Shunlin Liang: Writing – review & editing, Supervision, Funding acquisition. Keyan Chen: Writing – review & editing, Validation, Methodology. Yongzhe Chen: Writing – review & editing, Validation. Han Ma: Writing – review & editing, Validation. Jianglei Xu: Writing – review & editing, Validation. Yichuan Ma: Writing – review & editing, Validation. Yuxiang Zhang: Validation, Writing – review & editing. Shikang Guan: Writing – review & editing, Validation. Husheng Fang: Validation, Methodology. Zhenwei Shi: Writing – review & editing, Validation.

## Declaration of AI and AI-assisted technologies in the writing process

During the preparation of this work the authors used ChatGPT and quillbot (https://quillbot.com/) in order to polish the language.

## Declaration of competing interest

The authors declare that they have no known competing financial interests or personal relationships that could have appeared to influence the work reported in this paper.

## Acknowledgment

The research work described in this paper was conducted in the JC STEM Lab of Quantitative Remote Sensing funded by The Hong Kong Jockey Club Charities Trust.

The computations were performed using research computing facilities offered by Information Technology Services, at the University of Hong Kong.

The authors would like to sincerely thank the three anonymous reviewers for their invaluable time, insightful comments, and constructive suggestions, which have greatly contributed to enhancing the quality and clarity of this paper.

## Data availability

Codes and models are available on the website of the Jockey Club STEM Lab of Quantitative Remote Sensing, HKU (https://glass.hku.hk) and https://github.com/flyakon/AgriFM.

## References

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
