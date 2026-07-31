# ADW-Net: An Adaptive Dual-Branch Wavelet Net for Robust Fracture Detection in Radiographs

>[ADW-Net: An Adaptive Dual-Branch Wavelet Net for Robust Fracture Detection in Radiographs](https://github.com/ShanglinLi418/ADW-Net.git)

## Architecture
<p align="center">
  <img src="img/ADW-Net.png" width="1024" title="details">
</p>

## Performance Comparison

All evaluation metrics are reported in percentage (%). The best result for each metric is highlighted in **bold**.

### Results on Chest-FracX

| Model          | Year | Precision |    Recall |      AP50 |        F1 |
| :------------- | :--: | --------: | --------: | --------: | --------: |
| Baseline       | 2024 |     56.73% |     39.96% |     41.83% |     46.89% |
| YOLOv7-ATT     | 2024 |     63.18% |     36.66% |     39.95% |     46.40% |
| CSFF-YOLOv5    | 2024 |     57.19% |     41.56% |     41.41% |     48.14% |
| WCAY           | 2024 |     63.01% |     40.59% |     44.55% |     49.37% |
| M3YOLOv5       | 2024 |     55.54% |     40.87% |     42.47% |     47.09% |
| Mandible-YOLO  | 2025 |     55.92% |     41.08% |     42.38% |     47.36% |
| YOLOv11-LA     | 2026 |     57.22% |     41.52% |     43.27% |     48.12% |
| PSCA-YOLO      | 2026 |     63.31% |     23.38% |     30.15% |     34.15% |
| FracDet-v11    | 2026 |     31.42% |     26.23% |     19.23% |     28.59% |
| **Ours**       |   —  | **63.43%** | **45.86%** | **48.63%** | **53.23%** |

### Results on FracAtlas

| Model          | Year | Precision |    Recall |      AP50 |        F1 |
| :------------- | :--: | --------: | --------: | --------: | --------: |
| Baseline       | 2024 |     53.23% |     44.81% |     44.63% |     48.66% |
| YOLOv7-ATT     | 2024 |     51.21% |     44.26% |     41.89% |     47.48% |
| CSFF-YOLOv5    | 2024 |     56.23% |     42.08% |     45.93% |     48.14% |
| WCAY           | 2024 |     63.99% |     42.08% |     47.49% |     50.77% |
| M3YOLOv5       | 2024 |     58.49% |     43.12% |     46.35% |     49.64% |
| Mandible-YOLO  | 2025 |     58.66% |     40.44% |     46.75% |     47.88% |
| YOLOv11-LA     | 2026 |     65.18% |     48.08% |     49.28% |     55.34% |
| PSCA-YOLO      | 2026 |     54.17% |     33.59% |     35.61% |     41.47% |
| FracDet-v11    | 2026 |     59.66% |     46.99% |     46.69% |     52.57% |
| **Ours**       |   —  | **66.38%** | **52.46%** | **54.85%** | **58.60%** |

### Results on GRAZPEDWRI-DX

| Model          | Year | Precision |    Recall |      AP50 |        F1 |
| :------------- | :--: | --------: | --------: | --------: | --------: |
| Baseline       | 2024 |     92.38% |     90.50% |     95.63% |     91.43% |
| YOLOv7-ATT     | 2024 |     93.31% |     89.15% |     94.74% |     91.18% |
| CSFF-YOLOv5    | 2024 |     92.98% |     90.48% |     95.81% |     91.71% |
| WCAY           | 2024 |     92.89% |     89.62% |     95.57% |     91.23% |
| M3YOLOv5       | 2024 |     93.07% |     89.90% |     95.38% |     91.46% |
| Mandible-YOLO  | 2025 | **93.65%** |     89.81% |     95.55% |     91.69% |
| YOLOv11-LA     | 2026 |     92.42% | **90.72%** |     95.50% |     91.56% |
| PSCA-YOLO      | 2026 |     92.94% |     85.22% |     93.49% |     88.91% |
| FracDet-v11    | 2026 |     93.57% |     89.51% |     95.30% |     91.49% |
| **Ours**       |   —  |     93.51% |     90.09% | **95.87%** | **91.77%** |
 

## Environment
```
  pip install -r requirements.txt
```
  
## Methodology

ADW-Net introduces wavelet-based frequency decomposition into the YOLOv11 backbone to jointly capture low-frequency anatomical structures and high-frequency fracture details.

<p align="center">
  <img src="img/WLDM.png" width="1024">
</p>
<p align="center">
  <b>Figure 1.</b> Architecture of the proposed <b>WLDM</b>, which performs wavelet-based downsampling and channel refinement to preserve informative fracture features.
</p>

<p align="center">
  <img src="img/LWFEM.png" width="1024">
</p>
<p align="center">
  <b>Figure 2.</b> Architecture of the proposed <b>LWFEM</b>, which decomposes features into multiple frequency subbands and enhances them using multi-scale directional convolutions.
</p>




## Ablation Study

To verify the effectiveness of each proposed component, we conduct ablation studies on **Chest-FracX** and **FracAtlas**. The evaluated modules include **WLDM**, **LWFEM**, and **GDWFB**.

### Ablation Study on Chest-FracX

| WLDM | LWFEM | GDWFB | Precision | Recall | AP50 | F1 |
|:----:|:-----:|:-----:|----------:|-------:|-----:|---:|
|  |  |  | 56.73% | 39.96% | 41.83% | 46.89% |
| ✓ |  |  | 62.11% | 43.28% | 46.76% | 51.01% |
|  | ✓ |  | 61.53% | 44.59% | 46.68% | 51.71% |
| ✓ | ✓ |  | 61.92% | 45.01% | 47.23% | 52.13% |
| ✓ | ✓ | ✓ | **63.43%** | **45.86%** | **48.63%** | **53.23%** |

### Ablation Study on FracAtlas

| WLDM | LWFEM | GDWFB | Precision | Recall | AP50 | F1 |
|:----:|:-----:|:-----:|----------:|-------:|-----:|---:|
|  |  |  | 53.23% | 44.81% | 44.63% | 48.66% |
| ✓ |  |  | 57.77% | 49.33% | 49.95% | 53.22% |
|  | ✓ |  | 58.66% | 48.85% | 49.84% | 53.31% |
| ✓ | ✓ |  | 56.65% | 52.14% | 52.98% | 54.30% |
| ✓ | ✓ | ✓ | **66.38%** | **52.46%** | **54.85%** | **58.60%** |

## Qualitative comparison Result
<p align="center">
  <img src="img/result.png" width="1024" title="details">
</p>

## Feature visualization
<p align="center">
  <img src="img/Feature visualization.png" width="1024" title="details">
</p>

## Train & Validate

Training parameters can be configured in `./ultralytics/cfg/default.yaml` or specified through command-line arguments.

Before training, replace `<path/to/data.yaml>` with the path to your own dataset configuration file.

* Example Train & Val Steps (ADW-Net):
```
  python start_train.py --model ./ultralytics/cfg/models/11/ADW-Net.yaml --data_dir <path/to/data.yaml>
```

## Acknowledgements

<details><summary><b>Expand</b></summary>

This implementation was developed with reference to the following open-source repositories:

* [HWD](https://github.com/apple1986/HWD)
* [MCA](https://github.com/CSDLLab/MCA)
* [MLWNet](https://github.com/thqiu0419/MLWNet)

</details>
