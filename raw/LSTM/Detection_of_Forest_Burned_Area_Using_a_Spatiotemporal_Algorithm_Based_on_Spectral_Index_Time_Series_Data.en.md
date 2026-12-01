# Detection of Forest Burned Area Using a Spatiotemporal Algorithm Based on Spectral Index Time Series Data

Yunhao Li, Jinxiu Liu, Eduardo Eiji Maeda, Xuecao Li, Petri Pellikka, and Janne Heiskanen

*IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing*, 18 (2025), 28971–28985. DOI <https://doi.org/10.1109/JSTARS.2025.3629696>.

Received 12 May 2025; revised 19 September 2025 and 20 October 2025; accepted 1 November 2025. Date of publication 5 November 2025; date of current version 24 November 2025. This work was supported in part by the National Natural Science Foundation of China under Grant 42401439 and in part by the National Key Research and Development Program of China under Grant 2023YFD1501300. (Corresponding author: Jinxiu Liu.)

Yunhao Li is with the School of Artificial Intelligence, China University of Geosciences, Beijing 100083, China (e-mail: yunhaoli@email.cugb.edu.cn).

Jinxiu Liu is with the School of Artificial Intelligence, China University of Geosciences, Beijing 100083, China, and also with the Hebei Key Laboratory of Geospatial Digital Twin and Collaborative Optimization, China University of Geosciences Beijing, Beijing 100083, China (e-mail: jinxiuliu@cugb.edu.cn).

Eduardo Eiji Maeda and Janne Heiskanen are with the Department of Geosciences and Geography, University of Helsinki, 00014 Helsinki, Finland, and also with the Finnish Meteorological Institute, 00101 Helsinki, Finland (e-mail: eduardo.maeda@helsinki.fi; janne.heiskanen@helsinki.fi).

Petri Pellikka is with the University of Helsinki, Department of Geosciences and Geography, University of Helsinki, FI-00014 Helsinki, Finland, and also with the Wuhan University, State Key Laboratory of Information Engineering in Surveying, Mapping and Remote Sensing, Wuhan 430072, China (e-mail: petri.pellikka@helsinki.fi).

Xuecao Li is with the College of Land Science and Technology, China Agricultural University, Beijing 100083, China (e-mail: xuecaoli@cau.edu.cn).

© 2025 The Authors. This work is licensed under a [Creative Commons Attribution 4.0 License](https://creativecommons.org/licenses/by/4.0/).

## Abstract

Timely and accurate wildfire detection is critical for ecological monitoring and disaster response. Using a model to handle both long-term time series and multiscale spatial features is challenging. In this study, we propose a novel burned area detection algorithm based on the CL-UNet (ConvLSTM-U-Net) model. CL-UNet integrates convolutional long short-term memory (ConvLSTM) units with a multiscale encoder–decoder architecture to capture both spatial and temporal dependencies inherent in satellite image time series. The model is trained to forecast spectral index values for the target year, and discrepancies between the predicted and observed values are used to identify anomalous changes. Burned areas are detected using a root mean square error (RMSE)-based thresholding method, which provides a robust mathematical foundation for selecting the optimal threshold. Using MODIS products with a temporal coverage spanning up to 9 years, we constructed spectral index time series based on multiple spectral indices. Experimental results from two large-scale forest fires demonstrate that Burn Area Index (BAI) exhibits the most qualified and stable performance. Under various conditions, the Recall, Precision, and F1 score of the model using the BAI time series as input data all exceed 80%. The results further indicate that CL-UNet achieves outstanding performance in both study areas. When utilizing the BAI time series as input, the Recall, Precision, and F1 score of CL-UNet are 1% to 10% higher than those of other models. The proposed algorithm shows strong potential for general spatiotemporal disturbance detection tasks in remote sensing applications beyond wildfire monitoring.

**Index Terms:** Burned area, convolutional long short-term memory (ConvLSTM), near real-time disturbance detection, satellite image time series.

## I. INTRODUCTION

Wildfires release airborne pollutants [1], reduce biodiversity [2], and emit greenhouse gases that contribute to climate change [3]. In the context of global climate change, the increasing frequency and intensity of droughts have heightened the likelihood of wildfires [4], [5], [6]. As a major component of wildfires, forest fires pose a growing global threat [7], [8]. Traditional forest fire monitoring methods, such as watchtowers and conventional sensors, have proven to be inefficient [9]. Therefore, timely monitoring of forest fire occurrences and mapping of burned areas are essential [10].

Remote sensing offers an unparalleled capability to address the above requirements [11], [12], [13]. The application of satellite imagery for burned area mapping has a long history and remains an active area of research, increasingly supported by advanced analytical techniques, especially machine learning and deep learning techniques [14]. For example, Belenguer-Plomer et al. [15] used the CNN model to map the burned area based on the radar and optical data of the Sentinel-1 and Sentinel-2. Seydi et al. [16] designed a QMDNN-Net model, which has a higher accuracy and robustness compared to other deep learning models using Sentinel-1 and Sentinel-2 fused data. Cho et al. [17] used PlanetScope imagery with a U-Net approach for burned area mapping. Seydi et al. [18] attempted to use Sentinel-2 multispectral images and PRISMA hyperspectral images as data sources before and after the fire, respectively, and proposed a model named DSMNN-Net for burned area mapping. Cui et al. [19] proposed the SSU-Net model for burned area mapping. Compared with the U-Net model, SSU-Net achieved better results on Landsat and Sentinel data. Sui et al. [20] added an attention mechanism on the basis of U-Net for burned area mapping using Sentinel-2 imagery.

Most studies on burned area mapping use a single image or two images that are before and after the forest fire, making it difficult to rule out the interference of factors such as seasonal changes and deforestation. Recently, the field of remote sensing has shifted from the detection of changes at two time points to a paradigm of continuous tracking [21]. Owing to the high temporal resolution of earth observation data, time series analysis has become a key approach in remote sensing [22], particularly for near real-time disturbance detection tasks such as burned area monitoring [23].

A variety of time series analysis algorithms using remote sensing imagery have been successfully developed for change detection [24]. Such algorithms include Landsat-based detection of Trends in Disturbance and Recovery (LandTrendr) [25], Vegetation Change Tracker (VCT) [26], Breaks for Additive Season and Trend (BFast) [23], Continuous Change Detection and Classification (CCDC) [27], all of which are widely used in the field of change detection [28]. In recent years, enhanced models such as COntinuous monitoring of Land Disturbance (COLD) [29] and breakpoints-Detection algoRithm using MultivAriate Time series (DRMAT) [30] have achieved better performance.

With the increasing availability of remote sensing imagery and the advancement of artificial intelligence techniques, the use of these techniques for remote sensing time series change detection has gained significant attention from researchers [31]. In the direction of burned area mapping, Roy et al. [32] employed a random forest model in conjunction with Landsat-8 and Sentinel-2 data to perform multitemporal burned area mapping. Gholamrezaie et al. [33] utilized the time series of Landsat-8, applying genetic algorithms and neural networks to select the optimal spectral bands and spectral indices for burned area mapping. Pinto et al. [34] developed the BA-Net model using VIIRS imagery and achieved competitive results in mapping and dating of burned areas. Shirvani et al. [35] performed small-scale fire mapping by inputting Sentinel-2 time series images into a residual U-Net model, which enabled the model to adapt to seasonal variations. Although the limitation of a single-phase input hindered the model’s ability to capture temporal contextual relationships. Kong et al. [24] used the LSTM model to achieve near real-time monitoring of forest disturbance. Yuan et al. [36] achieved better results by using LSTM with self-attention. Zhang et al. [37] trained a convolutional neural network (CNN) model using eight years of geospatial and remote sensing data from Yunnan, China, to predict future forest fire occurrences in the region.

RNN and similar time series models are primarily designed for one-dimensional data, which limits their ability to account for spatial information between pixels. In contrast, convolutional models such as CNN excel at extracting spatial features but fall short in considering the temporal context of changes occurring at the same pixel. At present, most of the research on burned area detection based on satellite image time series data uses traditional methods or deep learning methods such as RNN and CNN [38], which cannot take into account the spatiotemporal information of it, resulting in some commission and omission errors.

Recent research has focused on combining the strengths of both RNN and CNN to enable models to learn from spatiotemporal data. Shi et al. [39] proposed the ConvLSTM model for precipitation nowcasting. By replacing the fully connected operations in standard LSTM with convolutional operations, ConvLSTM enables more effective learning of spatiotemporal features in time series data. A substantial body of research has since adopted ConvLSTM and its variants for meteorological forecasting tasks, including precipitation nowcasting [39], [40], [41], [42], temperature forecasting [43], [44], air pollution estimation [45], and vegetation index prediction [46]. These studies demonstrate the effectiveness of the ConvLSTM model in capturing spatiotemporal dynamics.

However, the majority of ConvLSTM applications have focused on meteorological analysis. The spatial resolution of the meteorological datasets employed in these studies often exceeds 1 km, and the image sizes are typically smaller than 128 × 128 pixels. Such data poses significant challenges for application in land change monitoring, which involves higher resolution imagery and larger spatial extents. The main challenges stem from the high computational cost and memory requirements of convolution operations in ConvLSTM. Additionally, since ConvLSTM employs a single fixed-scale convolution, it is restricted to learning local spatial features and struggles to model global spatial dependencies. This limits its ability to capture comprehensive spatial patterns effectively [47]. In the study of NDVI prediction using MODIS imagery, ConvLSTM did not demonstrate advantages over RNNs [48]. Consequently, there remains a lack of effective spatiotemporal analysis methods for burned area detection.

To expand the applicability of ConvLSTM for higher spatial resolution and larger-scale imagery, this study integrates the ConvLSTM with the UNet architecture [49]. This architecture is widely utilized in fields such as change detection [50], [51]. By utilizing upsampling, downsampling, and skip connections, UNet effectively captures features at different spatial scales while reducing the computational load of convolutions. Previous studies have explored the incorporation of ConvLSTM modules within the UNet architecture for spatiotemporal prediction. For instance, Adewoyin et al. [52] proposed TRU-NET for rainfall forecasting in the U.K. Zhang et al. [53] applied a modified UNet model for sea surface salinity prediction. Ren et al. [54] developed the ST-UNET model to predict sea surface temperatures. Although these approaches have shown promising results, they have been primarily applied to coarse meteorological data, which limits the demonstration of the full potential of the UNet architecture. To date, no studies have applied similar methodologies to near real-time disturbance detection, such as forest fire detection using a long-term series of terrestrial satellite images.

In this study, we applied such a model to the field of near real-time disturbance detection for the first time. We developed a CL-UNet model for near real-time detection of forest burned area. Due to the use of the ConvLSTM model and the U-Net architecture, the model is capable of learning long-term sequence features and multiscale spatial features. Using Spectral Index Time Series (SITS) data, the model was trained on historical time series and then used to generate predicted images by inputting sequences from the previous year. Specifically, candidate abnormal regions were identified using a threshold based on the RMSE between predicted images and observed images. A filtering mask was then applied to eliminate false positives and determine the final burned area. The proposed algorithm was tested in two large-scale forest fires in northeast China and southeast South Korea.

## II. STUDY AREA AND DATASETS

### A. Study Area

Our first study area (see Fig. 1) is located in Yinanhe Forest Farm in Heilongjiang Province, China. The region experiences a continental monsoon climate, with an average annual precipitation of 607.5 mm and a mean annual temperature of −0.5 °C. The average spring high temperature in this region is around 10 °C, and the average relative humidity is at the low value of the whole year. As a result, the region is typically snow-covered from November to March. Influenced by the monsoon, the region remains relatively dry during the winter and spring months. Additionally, due to the frequent occurrence of events that can trigger forest fires in spring, such as lightning strikes, this region is particularly susceptible to forest fires during the spring.

On April 27th, 2009, a forest fire broke out near 48°38′N latitude and 128°33′E longitude. The fire lasted for approximately five days and affected around 90 000 hectares of forested land.

The second study area (see Fig. 2) is located in Gyeongsang-bukdo at the southeastern tip of the Korean Peninsula. Due to its location in the basin formed by the Baekbaek Mountains and the Taebaek Mountains and their branches, the Gyeongbuk region has a greater temperature difference and less precipitation than other places at the same latitude. The average temperature in spring in Gyeongsang-bukdo is approximately 7 °C, and it is also the region with the lowest precipitation in South Korea.

In March 2025, a series of severe forest fires occurred in Gyeongsang-bukdo, causing a large number of casualties. It was the most serious forest fire in the history of South Korea.

In this study, the region of interest is defined as a 512 × 512 pixel area, which encompasses the entire burned area along with the surrounding vegetation, water, and man-made structures.

### B. Datasets

In this study, we used a series of moderate-resolution imaging spectroradiometer (MODIS) composite images as the experimental dataset. We selected data from the MOD13Q1 product, which provides 16-day composite images based on the maximum vegetation index, with a spatial resolution of 250 m. The MOD13Q1 data were obtained from the Google Earth Engine platform. We selected four bands for further analysis, and the bands details are shown in Table I. The MOD13Q1 dataset provides 23 composite images per year, spanning from January to December. However, due to the influence of snow cover, the image quality is poor from November to March each year in the study area [36]. To ensure data quality, we selected 14 images per year, covering the period from 1st March to 1st November, to construct the time series used in this study.

A total of 9 years of time series data were introduced into the study. The first study area was from 2001 to 2009, and the second was from 2017 to 2025. Series data from the first 8 years were used for model training and validation, whereas the last sequence was reserved exclusively for testing and was not involved in the training process.

Furthermore, the global burned area products, including MCD64A1 and FireCCI51, were used as a comparison with the experimental results; both of them are obtained using MODIS data [55], [56]. As both products are available at monthly intervals, we selected images from May 1, 2009, in the first study area and those from March 1, 2025, in the second study area for comparison. Neither product includes a dedicated band corresponding to the burned area. Therefore, we used the BurnDate band of MCD64A1, considering pixels with values greater than the date of the fire occurrence as burned areas. For FireCCI51, we identified pixels with a digital number value of 100 in the ConfidenceLevel band as burned areas, as this value indicates a high confidence detection of fire. Since the FireCCI51 data is only updated to 2020, this article only applies it to the first study area. All selected images were reprojected to the WGS84 coordinate system (EPSG:4326).

## III. METHODOLOGY

An overview of the burned area detection algorithm is presented in Fig. 3. The process consists of four main steps, namely Data Collection and Preprocessing, Model Building and Testing, Burned Area Detection, and Accuracy Assessment. In the first step, spectral indices such as the Burn Area Index (BAI) were calculated from the input data to construct corresponding time series images. Then, the time series images were divided into two parts, namely the Training and Validation Set and Testing Set. In the second step, a CL-UNet model was developed and trained using these time series images in Training and Validation Set. Subsequently, the trained model was applied to generate predicted time series images for the target year, which were then compared with observed images to identify differences. In the third step, a threshold based on the RMSE between predicted and observed values was applied for burned area extraction. In the last step, the results obtained in the previous step are filtered first to eliminate the isolated pixels that are obviously not burned areas, to reduce the commission errors caused by the quality of remote sensing images. After that, an accuracy assessment was performed using reference data derived from observed image interpretation, and the performance of different models and spectral indices was compared.

### A. SITS Creation

A variety of spectral indices associated with vegetation and fire have been developed. Vegetation indices, such as the Normalized Difference Vegetation Index (NDVI), Enhanced Vegetation Index (EVI), and Global Environmental Monitoring Index (GEMI), and burn indices, including the Normalized Burn Ratio (NBR) and BAI, have proven effective for burned area detection [57], [58], [59], [60]. Vegetation indices are indirectly responsive to forest fires by detecting rapid reductions in surface vegetation, as they respond to changes in vegetation condition [61]. In contrast, burn indices are more sensitive to postfire characteristics, such as charcoal and ash deposition [58], thereby enhancing the spectral signal of burned areas.

In this study, EVI, NBR, and BAI were selected to construct the time series. These indices were derived from the previously selected reflectance bands, and their formulations are as follows:

$$
\mathrm{EVI}=2.5\frac{\mathrm{NIR}-R}{\mathrm{NIR}+6R-7.5B+1}\tag{1}
$$

$$
\mathrm{NBR}=\frac{\mathrm{NIR}-\mathrm{SWIR}}{\mathrm{NIR}+\mathrm{SWIR}}\tag{2}
$$

$$
\mathrm{BAI}=\frac{1}{(0.1-R)^2+(0.06-\mathrm{NIR})^2}\tag{3}
$$

where B, R, NIR, and SWIR represent the reflectance values in the Blue, Red, NIR, and MIR bands of MOD13Q1, respectively.

The three spectral indices described above were independently used to construct time series, resulting in three separate SITS. Since EVI and NBR range from [−1, 1], and BAI spans from [0,+∞), normalization was required to ensure consistency. In this study, Min-Max normalization was applied to rescale all index values to the [0,1] range. To avoid inconsistencies caused by varying extrema across individual images, the global maximum and minimum pixel values from the entire time series of each index were used for normalization. This approach ensures consistency and comparability across time steps.

In this study, a sliding window approach was employed to input the SITS data into the model for both training and testing. Specifically, a window size of 14 with a step length of 14 was utilized, corresponding to one year of observations. Data from the preceding year served as input, whereas observations from the subsequent year acted as the target output for validation. Take the first study area as an example, the 2001 observations were used to predict 2002, the 2002 observations to predict 2003, and so on. This iterative process continued until 2008, which was used as the final input to the trained model to generate predictions for 2009. The predicted results for 2009 were then compared with the actual observations for evaluation.

### B. CL-UNet Model

To address the challenges of burned area detection in multitemporal remote sensing imagery, a CL-UNet model was proposed in this study. The architecture integrates temporal dependency learning with multiscale spatial feature extraction, making it particularly well-suited for pixel-level regression tasks in remote sensing applications. It enables near real-time forest fire detection and accurate delineation of burned areas. As shown in Fig. 4, the network consists of four hierarchical components:

1. a time-aware encoder for spatiotemporal pattern extraction;
2. a context aggregation bottleneck;
3. a spatial detail recovery decoder with cross-scale feature fusion;
4. a temporal consistency output module.

The model takes sequential image patches $X\in\mathbb{R}^{T\times H\times W\times C}$ as input, where T represents the temporal dimension, H × W denotes the spatial dimensions, and C indicates the number of spectral channels. Following an encoder–decoder architecture, the model hierarchically extracts and fuses spatiotemporal features. The input sequence is first processed through two cascaded ConvLSTM encoding blocks. In the first stage, a ConvLSTM2D layer with 32 filters and a 3 × 3 kernel captures short-term spatiotemporal dependencies, followed by batch normalization to mitigate radiometric variations commonly present in remote sensing data. A time-distributed Conv2D layer (32 filters, ReLU activation) is applied to further enhance local spectral-spatial feature representations. A 2 × 2 max-pooling operation reduces the spatial resolution to one-quarter of its original size. The second stage incorporates a ConvLSTM2D layer with 64 filters to model medium-to-long-term temporal dependencies, making it particularly effective for capturing seasonal dynamics and land cover variations.

Specifically, details of the ConvLSTM2D layer are also shown in Fig. 4, which depicts a typical ConvLSTM structure. Unlike the standard LSTM model, ConvLSTM replaces the fully connected operations between the input layer and hidden states, as well as between hidden states, with convolutional operations. The equations governing the ConvLSTM are given as follows:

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

where “∗” represents the Hadamard product, “·” denotes the convolution operation, and the remaining parameters are defined as in Fig. 4. This modification enables ConvLSTM to leverage spatial information that conventional LSTM cannot capture, whereas simultaneously modeling temporal dynamics in the data.

The bottleneck layer incorporates a ConvLSTM2D layer with 128 filters to capture global spatiotemporal correlations across the irregular acquisition intervals of satellite imagery. This is followed by a time-distributed Conv2D layer with 128 filters, which produces compact latent feature representations.

The decoding pathway restores spatial details through a symmetric structure in which 2 × 2 upsampling operations progressively recover spatial resolution, whereas skip connections concatenate multiscale features from the encoder with corresponding decoder outputs. This mechanism leverages high-frequency information preserved in earlier layers (e.g., road edges, agricultural parcel boundaries) to enhance reconstruction accuracy. Time-distributed Conv2D layers with 64 and 32 filters iteratively fuse cross-scale features, and a final 1 × 1 convolutional layer with sigmoid activation normalizes the output to the [0,1] range, ensuring consistent pixel-level predictions.

The CL-UNet model was trained using the RMSprop optimization algorithm (learning rate = 0.001, momentum coefficient ρ = 0.9) [62]. The training objective was to minimize the mean squared error (MSE) between the observed and predicted series, whereas the mean absolute error (MAE) was introduced to evaluate temporal consistency. The formulations of MSE and MAE are expressed as follows:

$$
\mathrm{MSE}=\frac{1}{T\cdot H\cdot W}\sum_{t=1}^{T}\sum_{h=1}^{H}\sum_{w=1}^{W}(X_{thw}-\hat{X}_{thw})^2\tag{9}
$$

$$
\mathrm{MAE}=\frac{1}{T\cdot H\cdot W}\sum_{t=1}^{T}\sum_{h=1}^{H}\sum_{w=1}^{W}|X_{thw}-\hat{X}_{thw}|\tag{10}
$$

where T denotes the time step of the sequence, H and W represent height and width of the image, and $X_{thw}$ and $\hat{X}_{thw}$ correspond to the observed and predicted pixel value at a given time step and spatial position, respectively.

### C. Threshold for Burned Area Detection

If a forest fire occurs, the observed image will deviate markedly from the predicted image at the corresponding time step. In this study, the RMSE was used to quantify the difference between observed image and predicted image and a threshold defined as a constant multiple of the RMSE was applied to identify burned pixels. For spectral indices such as EVI and NBR, which typically decrease after a forest fire, a pixel was considered potentially burned if its predicted value was lower than the observed value minus the threshold; otherwise, it was regarded as an unburned pixel. For spectral indices such as BAI, which increase following a forest fire, the potential burned pixel refers to pixels where the observed value exceeded the predicted value plus the threshold. Based on these criteria, a binary burned area map was generated.

In previous studies, thresholds were typically determined as optimal constants through extensive experimentation [24]. However, such methods lack a universal theoretical basis, especially when applied across different algorithms and spectral indices. In contrast, determining the threshold based on RMSE provides a more principled and theoretically foundation. This is because the threshold is directly linked to the model’s fitting accuracy on the input SITS, thereby enabling adaptability to variations in model performance and data characteristics.

### D. Accuracy Assessment Method

Visual interpretation is a common approach for deriving reference images to extract burned areas. However, interpretations of the same image may vary among individuals, introducing inconsistencies that affect accuracy. Therefore, random sampling method was employed in this study to mitigate this source of error.

In this study, a total of 700 validation sample points were generated on the reference image. Each corresponding pixel was visually interpreted and labeled as burned or unburned. These labeled sample points were then overlaid on the binary burned area map produced by the proposed method, and the classifications were compared with the reference labels to assess detection accuracy.

The Recall and Precision of burned areas were calculated separately, from which the omission and commission errors can be derived. While overall accuracy (OA) was used to measure overall classification performance. To balance omission and commission errors, the F1 score was adopted as an accuracy metric in this study [29], [63]. The performance metrics are defined as follows:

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

where TP denotes true positives, representing pixels correctly classified as burned, FP denotes false positives, representing unburned pixels incorrectly classified as burned, and FN denotes false negatives, representing burned pixels incorrectly classified as unburned.

In addition, the burned area map produced by the proposed method was compared with the FireCCI51 and MCD64A1 products to further evaluate its performance.

## IV. RESULTS

The proposed algorithm was implemented in Python 3.8 using TensorFlow 2.9.0 and CUDA 11.2 environment on an NVIDIA GeForce RTX3090 GPU device.

### A. Detection of Burned Area Using Spectral Time Series

Burned areas exhibit different spectral characteristics under different spectral indices. Specifically, burned areas tend to have lower EVI and NBR values, but higher BAI values compared to unburned areas. When a forest fire occurs, these spectral indices typically display abnormal fluctuations relative to the same period in previous years. There are 14 time steps between two adjacent years based on the length of the input time series. Take the first study area as example, since 2001 is the first year of input and there are no predicted values, first value in Figs. 5 and 6 belongs to the first image of 2002 for the convenience of comparison. Therefore, we can presume that the observed value may be affected by the forest fire from the second step in 2009 as the forest fire occurred on 27th April, 2009. As shown in Fig. 5, using BAI as an example, there is a significant increase in BAI values compared to the corresponding periods in earlier years.

Based on the aforementioned characteristics, the CL-UNet model was used to fit time series data from years without forest fires and to generate predictions for the subsequent year. When a forest fire occurs, a significant discrepancy emerges between the observed and predicted values. This discrepancy can be effectively utilized to detect the occurrence of forest fires.

In this study, the CL-UNet model was employed to fit the time series of EVI, NBR, and BAI indices. The hyperparameters of the model were kept consistent with batch-size = 16 and epochs = 100, which was a suitable set of parameters. To evaluate the fitting accuracy, two commonly used metrics, RMSE and MAE, were adopted. The evaluation results, summarized in Table II, represent the average of these metrics in the first area from 2002 to 2008 and in the second area from 2018 to 2024.

The results presented in Table II indicate that the model performs well in fitting the time series of all three spectral indices, with both MAE and RMSE values approaching 0. Furthermore, the model demonstrates stable fitting accuracy across different spectral indices, with MAE consistently around 0.05 and RMSE approximately 0.1.

The model fitting results for the three SITS are shown in Fig. 6. According to the date when the forest fire occurred in the first study area, the 99th time step, which corresponds to the second image in 2009, is identified as the first observation following the fire outbreak. From this point, a noticeable divergence between the observed and predicted values is evident, indicating the detection of a significant disturbance. Approximately three time steps later, the discrepancy begins to decrease, suggesting that the influence of the disturbance had started to subside.

### B. Optimal Threshold Determination

Since MOD13Q1 composites pixel values based on the maximum reflectance within a 16-day period, the first image following the fire event may be influenced by pixel values from the nonfire period. To more accurately assess the impact of the fire and compare the results, we selected the image of the second time step after the fire for evaluation, allowing for a clearer distinction between the prefire and postfire conditions.

In this study, we evaluated the performance of various spectral indices for burned area detection across a range of threshold values to identify the optimal threshold. The errors for each spectral index at different thresholds in the first study area are shown in Fig. 7. As the RMSE multiplier increases, the threshold becomes increasingly stringent, leading to a reduction in the number of outliers exceeding the threshold. Consequently, Recall gradually decreases, whereas Precision increases. The F1 score initially rises and then declines, reaching its maximum near the intersection point of Recall and Precision, where both omission and commission errors are relatively low.

The optimal threshold should balance both omission and commission errors while maximizing the F1 score. Therefore, the threshold near the intersection of Recall and Precision is considered optimal. Based on this criterion, 1.2 × RMSE was identified as the optimal threshold for EVI, where both Recall, Precision and F1 score were approximately 70%, which represented that omission and commission errors were around 30%. For NBR, 1.5 × RMSE emerged as the optimal threshold, with both Recall, Precision and F1 score exceeding 80%, suggesting that omission and commission errors were within 20%. For BAI, 1.4 × RMSE was selected as the optimal threshold, with both OA, Recall, Precision and F1 score all surpassing 90%, indicating that both omission and commission errors were lower than 10%.

In the second study area, the optimal thresholds for EVI, NBR, and BAI were 2.1 × RMSE, 2.4 × RMSE and 2.5 × RMSE, respectively. At the corresponding thresholds, the OA, Recall, Precision and F1 score of the three indices are all surpassing 90%, as shown in Table III.

### C. Accuracy Assessment

According to Table III, BAI reaches the highest OA, Recall, Precision, and F1 score, whereas EVI yields the lowest in study area I. Specifically, Recall, Precision, and F1 score of BAI exceed 90%, whereas those for EVI are around 70%. The Recall, Precision and F1 score of NBR are approximately 85%, which is about 5% lower than BAI but about 15% higher than EVI. This means that EVI has approximately 30% of omission and commission errors, whereas NBR and BAI have only 15% and less than 10% respectively. In study area II, both Recall, Precision and F1 score of the three spectral indices are around 92%, indicates that the omission and commission errors of all spectral indices are within 10%.

Burned area images (see Fig. 8) were also generated using the corresponding optimal thresholds determined in Section III-C and were used for qualitative assessment. The differences in performance metrics for the various SITS can be intuitively understood by examining the morphological characteristics of the detected burned areas.

Compared to the observed image, the burned area image derived from BAI in the experiment exhibits only a few misclassified regions at the edge and within the image. The burned area image generated from NBR shows minor misclassification in the lower right part of the image, as well as some misclassified areas along the water’s edge on the right side of the central burned area. Additionally, several areas within the central burned area were omitted. EVI-generated burned area image reveals a substantial misclassified region on the right side of the image. Notably, almost all of the water adjacent to the right side of the central burned area has been incorrectly classified as burned. Furthermore, compared to the NBR-derived image, the EVI image has a larger number of omitted areas within the central burned area.

### D. Comparison With Other Relative Models

In this experiment, ConvLSTM, LSTM, and random forest models were introduced to obtain the burned area image. The ConvLSTM model consists of three ConvLSTM2D layers followed by a Conv3D layer, and the LSTM model uses the seq2seq architecture. Both ConvLSTM and LSTM models use the same data, methods, and hyperparameters as in the previous experiments. We evaluated the fitting accuracy, generated the final burned area image, and assessed the performance metrics.

The same optimal threshold determination and accuracy evaluation methods were applied to the predicted results obtained from these relative models. The corresponding performance metrics are shown in Tables IV and V. It is easy to find that the proposed model demonstrates superior performance compared to other deep learning and machine learning models. In the first study area, the OA, Recall, Precision, and F1 score of the CL-UNet model using BAI time series were all above 90%, followed by ConvLSTM, reaching 90%, 87%, and 88%, respectively. In contrast, the random forest model performs poorly, especially for EVI time series. In the second study area, the OA, Recall, Precision, and F1 score of all models were close to or higher than 80%. The performance differences among the models are smaller compared to the first study area. The random forest model achieves better performance than deep learning models such as LSTM in EVI time series and is comparable to the proposed model, although overall, the proposed model has better and stable results.

Global burned area products, including FireCCI51 and MCD64A1, were also introduced in this study. The quantitative evaluation (see Fig. 9) in the first study area illustrates that FireCCI51 demonstrates a commendable Recall (84%) but a low Precision (38%), whereas MCD64A1 exhibits a notably low Recall (25%) but a commendable Precision (76%). This indicates that FireCCI51 has 64% commission errors, whereas MCD64A1 has 75% omission errors. However, both FireCCI51 and MCD64A1 have a poor F1 score, and all their performance metrics are significantly lower compared to those of the deep learning and machine learning models using the BAI time series. In the second study area, the performance metrics of MCD64A1 are lower than those corresponding to the introduced model, as shown in Fig. 9.

Burned area images obtained using CL-UNet + BAI time series and other deep learning and machine learning model + BAI time series were qualitatively assessed alongside FireCCI51 and MCD64A1. Figs. 10 and 11 compare the burned area images of the two study areas obtained by these approaches. Compared to the results from the deep learning model, both FireCCI51 and MCD64A1 exhibit more misclassified and omitted areas. MCD64A1 shows relatively coarse spatial details, detecting only a small portion of the burned area in the two study areas, whereas FireCCI51 identified a larger portion of the burned area in the first area. However, FireCCI51 also classifies water and many barren lands as burned areas. In contrast, the deep learning and machine learning models are more effective at detecting burned areas, with most burned and unburned areas correctly classified. When comparing the burned area obtained by CL-UNet with that from other models, we find that in the results of other models, some water bodies are misclassified as burned areas, and some of the certain detailed areas within the burned area are omitted in the first study area. This phenomenon is particularly prominent in the results of the LSTM model.

## V. DISCUSSION

Monitoring forest fires over time using remote sensing data presents challenges, particularly in effectively capturing the spatial characteristics of images [64]. In this study, we developed an algorithm incorporating the CL-UNet deep learning model to monitor forest fires at high temporal frequencies. This approach also effectively leverages the rich spatial information in remote sensing images, such as spatial structure and distribution.

We compared the performance of the CL-UNet deep learning model, the ConvLSTM deep learning model, the LSTM deep learning model, the random forest machine learning model, and the global burned area products FireCCI51 and MCD64A1, and observed that the deep learning models achieved lower omission and commission errors in detecting burned areas. The lower accuracy of MCD64A1 can be attributed to its spatial resolution of 500 m [55], which results in more mixed pixels containing both burned and unburned areas. This lower resolution makes it difficult for MCD64A1 to capture detailed burned areas, leading to the poorest performance. For FireCCI51, we believe that the reason for its low accuracy is likely due to the reliance on only the near infrared band and a simple seed growth algorithm for burned area detection [56]. In contrast, the proposed algorithm uses the ConvLSTM module, which takes into account seasonality, trend effects, and possible spatial changes, such as the expansion of nearby towns. This helps reduce commission and omission errors when forest fires occur. When comparing CL-UNet with other deep learning and machine learning models, the CL-UNet model generally outperforms other models in most evaluation metrics. We attribute this to the encoder–decoder structure of UNet, which enables the model to have stronger spatial multiscale feature extraction capability through up-sampling, downsampling, and skip connections. This structure is particularly effective at capturing image details, especially at region boundaries. For example, when utilizing the BAI index, the CL-UNet model demonstrated superior performance in accurately identifying water bodies in the first study area. In contrast, the ConvLSTM model struggled with accurately delineating water boundaries, leading to incorrect classifications where portions of the water body were mistakenly identified as burned areas. This phenomenon is more pronounced in the LSTM model, which is unable to capture the spatial relationships between pixels. Additionally, the multihierarchical architecture of UNet allows for better capturing of long-term dependencies in time series data, which may explain its ability to handle deep networks more effectively than ConvLSTM, which can also learn spatial features. Unlike the gating mechanism in LSTM, this architecture mitigates issues like gradient vanishing or explosion, making it more suitable for handling complex, long-duration temporal dependencies. Across two study areas and three spectral indices, CL-UNet maintained strong performance, demonstrating the robustness of the model.

Based on the performance of the algorithm using different SITS as input data, we found that compared with vegetation indices such as EVI, the time series constructed with fire indices such as BAI and NBR have more stable and qualified performance in the face of different scenarios and different models. This aligns with previous findings [65], [66]. In the results of Section IV-C, we observed that, unlike the fire indices, EVI struggled to distinguish cloud shadows and reservoir from the burned area in the first study area.

The performance of EVI varies greatly in different situations, which is mainly caused by the characteristics of the vegetation index. Vegetation indices, such as EVI, often confuse burned areas with darker surfaces such as shadows and water bodies [58]. Although the fire index performance is more qualified and stable, a clear distinction is observed between fire indices. BAI outperformed NBR, as it emphasizes the burned area by enhancing the charcoal signal in the postfire image [58]. This enhancement allows BAI to effectively identify high-carbon residuals after a fire, making it especially effective for detecting large-scale forest fires [67], [68].

The optimal threshold is influenced by both the model and SITS; the phenomenon is also observed in [69]. Therefore, when changing the input data or model, it is necessary to re-establish the optimal threshold using the method outlined in Section III-C. Compared to arbitrarily defining thresholds or using complex probabilistic models, this approach represents a scientifically sound and straightforward method for threshold determination.

The UNet structure is widely recognized for its effectiveness in handling high spatial resolution images [70], and as such, the proposed algorithm may have better performance than similar algorithms on images with higher spatial resolutions, such as those from Landsat and Sentinel-2. While Landsat, Sentinel, and PlanetScope data are widely used for burned area mapping, most applications based on machine learning and deep learning rely on single- or dual-date imagery [15], [17], [19], [20], [32], [71], [72], [73]. MODIS, however, remains indispensable for time series change detection due to its high spectral and temporal resolution, standardized products, and over two decades of continuous observations [74]. Additionally, the 16-day temporal resolution of MOD13Q1 data introduces a delay in responding to the fire [24]. For example, the algorithm first detected the forest fire on May 7, 2009, in the first study area, which was 10 days later than the actual fire occurrence on April 27, 2009. With ongoing advances in the spatial and temporal resolution of remote sensing data, such as Sentinel, and the continuous refinement of associated products, this algorithm is expected to achieve faster response times and more accurate spatial delineation in the future.

## VI. CONCLUSION

This study presents a deep learning-based algorithm that integrates the CL-UNet model for the near real-time detection of forest burned areas using MODIS time series data. The CL-UNet model integrates the UNet architecture’s mechanisms of upsampling, downsampling, and skip connections for multiscale feature extraction. This enhancement enables the ConvLSTM model to better capture both spatial detail and global spatial features. Under the identical condition, the CL-Unet demonstrates higher predictive accuracy compared to other deep learning and machine learning models, such as ConvLSTM and random forest. Meanwhile, the algorithm introduces a threshold determination method based on RMSE, providing a mathematical basis for threshold selection. The accuracy evaluation method using randomly sampled validation points helps mitigate systematic errors from visual interpretation. Three spectral indices, including EVI, NBR, and BAI, were employed to construct the SITS. The results indicate that, whereas all indices are effective, BAI maintains a more stable and qualified performance, making it particularly suitable for large-scale forest fire detection. When using different SITS for burned area detection, the CL-UNet model outperforms other deep learning and machine learning models, FireCCI51 and MCD64A1 products in the experimental region in most cases. We envision that this algorithm shows promise not only for burned area detection but also for identifying other types of near real-time disturbances. Future work may focus on incorporating higher spatial resolution data—such as Landsat or Sentinel imagery—to further enhance spatial detail and accuracy.

## ACKNOWLEDGMENT

The authors would like to thank the valuable comments by anonymous reviewers on all versions of the manuscript.

## References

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

## Author Biographies

Yunhao Li is currently working toward the B.S. degree in geographic information science at the School of Artificial Intelligence, China University of Geosciences, Beijing, China. His research interests include remote sensing of vegetation, RS big data, and artificial intelligence.

Jinxiu Liu received the M.Sc. degree in GIS from Beijing Normal University, Beijing, China, in 2013, and the Ph.D. degree in geography from the University of Helsinki, Helsinki, Finland, in 2017. She is currently an Associate Professor with the School of Artificial Intelligence, China University of Geosciences, Beijing, China. Her research interests include time series analysis with dense satellite data and vegetation remote sensing.

Eduardo Eiji Maeda received the M.Sc. degree in remote sensing from the National Institute for Space Research (INPE), São José dos Campos, Brazil, in 2008, and the Ph.D. degree in geography from the University of Helsinki, Helsinki, Finland, in 2011.

Xuecao Li received the B.Sc. degree in geographic information science from Sun Yat-sen University, Guangzhou, China, in 2012, and the Ph.D. degree in ecology from Tsinghua University, Beijing, China, in 2016. He is currently a Professor with the College of Science and Technology, Beijing, China. He has authored more than 120 articles in international journals. His research interests include land use/cover change and modeling, global environmental change, and sustainable development.

Petri Pellikka received the Ph.D. degree in geographical remote sensing from the University of Munich, Munich, Germany, and the Ph.D. degree from the University of Oulu, Oulu, Finland, in 1998. Since 2002, he has been a Professor of Geoinformatics with the Department of Geosciences and Geography, University of Helsinki, Helsinki, Finland. Since 2010, he has been a member of the Finnish Academy of Science and Letters. He leads the Earth Change Observation Laboratory. He is interested in the causes and consequences of land change on climate, water resources, biodiversity, and livelihoods. His research interests include the application of remote sensing data and other geospatial data for land cover change detection with a focus on Africa.

Janne Heiskanen received the M.Sc. degree in geography from the University of Turku, Turku, Finland, in 2003, and the Ph.D. degree in geography from the University of Helsinki, Helsinki, Finland, in 2008. He is currently a University Researcher with the Department of Geosciences and Geography, University of Helsinki, and with the Finnish Meteorological Institute. His research interests include remote sensing of vegetation parameters, land cover change, and water and carbon cycles.
