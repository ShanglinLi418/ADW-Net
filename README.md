# ADW-Net: An Adaptive Dual-Branch Wavelet Network for Cross-Anatomical Fracture Inspection in Radiographs

Sin-Ye Jhong, Shang-Lin Li, Yi-Hung Liu, Hsin-Chun Lin, Yih-Wen Tarng, Kai-Lung Hua, and Yung-Yao Chen

> **ADW-Net has been accepted for publication in IEEE Transactions on Instrumentation and Measurement (TIM).**
>
> **DOI** [10.1109/TIM.2026.3767325](https://doi.org/10.1109/TIM.2026.3767325)
>
> **Dataset release** — The Chest-FracX dataset will be released at a later date.

[Architecture](#architecture) · [Training](#training) · [Results](#results) · [Ablations](#ablations) · [Visual analysis](#visual-analysis)

ADW-Net localizes fractures in X-rays. A spatial branch captures anatomical context while a parallel wavelet branch preserves fine, directional details that can be lost during downsampling. The two branches combine features at three scales before detection.

## Architecture

![The spatial and wavelet branches merge at P3, P4 and P5 in the YOLOv11s detector.](img/paper/fig1.webp)

**Figure 1.** The spatial and wavelet branches merge at P3, P4 and P5 in the YOLOv11s detector.

| Component | Role |
|---|---|
| **WLDM** · Wavelet Lossless Downsampling Module | Decomposes features with fixed Haar filters, retains all four subbands and uses channel means and standard deviations to refine the output. |
| **LWFEM** · Learnable Wavelet Feature Enhancement Module | Learns filters initialized from Haar wavelets, weights the four subbands and applies directional convolutions at multiple scales before reconstruction. |
| **GDWFB** · Gated Dynamic Weighted Fusion Block | Learns a separate pair of spatial and wavelet weights at each fusion scale. |

<details>
<summary>Figures 2–4 · Inside the wavelet branch</summary>

![WLDM combines wavelet downsampling with moment-guided channel refinement.](img/paper/fig2.webp)

**Figure 2.** WLDM combines wavelet downsampling with moment-guided channel refinement.

![Learnable low-pass and high-pass filters form four 2D kernels.](img/paper/fig3.webp)

**Figure 3.** Learnable low-pass and high-pass filters form four 2D kernels.

![LWFEM enhances the LL, LH, HL and HH subbands before inverse wavelet convolution.](img/paper/fig4.webp)

**Figure 4.** LWFEM enhances the LL, LH, HL and HH subbands before inverse wavelet convolution.

</details>

## Training

Run from the repository root so Python imports the local Ultralytics implementation. Replace `path/to/data.yaml` with your YOLO dataset configuration.

```bash
git clone https://github.com/ShanglinLi418/ADW-Net.git
cd ADW-Net
python -m pip install -r requirements.txt
python start_train.py --model ./ultralytics/cfg/models/11/ADW-Net.yaml --data_dir path/to/data.yaml
```

[The training script](start_train.py) accepts `--model` and `--data_dir`. Validation during training is enabled in [default.yaml](ultralytics/cfg/default.yaml). See [ADW-Net.yaml](ultralytics/cfg/models/11/ADW-Net.yaml) for the model definition.

The per-dataset experiments used 1024 × 1024 inputs, 200 epochs, a batch size of 4 and SGD with an initial learning rate of 0.01, momentum of 0.937 and weight decay of 0.0005 on one NVIDIA RTX 3090.

## Results

The authors trained a separate model from scratch on each dataset using the same architecture and a 60/20/20 train/validation/test split. Chest-FracX uses an image-level split and is currently private pending release. FracAtlas and GRAZPEDWRI-DX are public.

| Dataset | YOLOv11 AP50 | ADW-Net AP50 | Gain (percentage points) | ADW-Net F1 |
|---|---:|---:|---:|---:|
| Chest-FracX | 41.83% | **48.63%** | +6.80 | 53.23% |
| FracAtlas | 44.63% | **54.85%** | +10.22 | 58.60% |
| GRAZPEDWRI-DX | 95.63% | **95.87%** | +0.24 | 91.77% |

AP50 measures average precision at an IoU threshold of 0.50. The tables below reproduce the manuscript’s Table I. Detection metrics are percentages, with the best values in **bold**.

<details>
<summary>Chest-FracX · All 14 models</summary>

| Model | Params (M) | GFLOPs | Precision | Recall | AP50 | F1 |
|---|---:|---:|---:|---:|---:|---:|
| WCAY | 14.46 | 31.1 | 63.01 | 40.59 | 44.55 | 49.37 |
| CSFF-YOLOv5 | 8.85 | 17.7 | 57.19 | 41.56 | 41.41 | 48.14 |
| M3YOLOv5 | 24.34 | 277.8 | 55.54 | 40.87 | 42.47 | 47.09 |
| RT-DETR-R18 | 20.08 | 152.0 | 51.95 | 42.90 | 41.82 | 47.00 |
| YOLOv7-ATT | 36.53 | 103.2 | 63.18 | 36.66 | 39.95 | 46.40 |
| Mandible-YOLO | 8.14 | 68.8 | 55.92 | 41.08 | 42.38 | 47.36 |
| YOLOv12 | 9.07 | 19.3 | 52.20 | 31.88 | 33.32 | 39.59 |
| RF-DETR | 32.97 | 194.5 | 52.75 | 45.15 | 44.16 | 48.66 |
| YOLOv11-LA | 9.41 | 20.0 | 57.22 | 41.52 | 43.27 | 48.12 |
| YOLO-Master | 29.10 | 34.2 | 53.15 | 33.99 | 35.48 | 41.46 |
| PSCA-YOLO | 23.06 | 58.0 | 63.31 | 23.38 | 30.15 | 34.15 |
| FracDet-v11 | 10.23 | 22.1 | 31.42 | 26.23 | 19.23 | 28.59 |
| YOLOv11 (baseline) | 10.71 | 26.4 | 56.73 | 39.96 | 41.83 | 46.89 |
| ADW-Net | 12.03 | 31.2 | **63.43** | **45.86** | **48.63** | **53.23** |

</details>

<details>
<summary>FracAtlas · All 14 models</summary>

| Model | Params (M) | GFLOPs | Precision | Recall | AP50 | F1 |
|---|---:|---:|---:|---:|---:|---:|
| WCAY | 14.46 | 31.1 | 63.99 | 42.08 | 47.49 | 50.77 |
| CSFF-YOLOv5 | 8.85 | 17.7 | 56.23 | 42.08 | 45.93 | 48.14 |
| M3YOLOv5 | 24.34 | 277.8 | 58.49 | 43.12 | 46.35 | 49.64 |
| RT-DETR-R18 | 20.08 | 152.0 | 60.00 | 50.81 | 48.96 | 55.02 |
| YOLOv7-ATT | 36.53 | 103.2 | 51.21 | 44.26 | 41.89 | 47.48 |
| Mandible-YOLO | 8.14 | 68.8 | 58.66 | 40.44 | 46.75 | 47.88 |
| YOLOv12 | 9.07 | 19.3 | 57.46 | 39.12 | 43.23 | 46.55 |
| RF-DETR | 32.97 | 194.5 | **70.54** | 49.73 | 53.64 | 58.33 |
| YOLOv11-LA | 9.41 | 20.0 | 65.18 | 48.08 | 49.28 | 55.34 |
| YOLO-Master | 29.10 | 34.2 | 62.37 | 41.53 | 44.25 | 49.86 |
| PSCA-YOLO | 23.06 | 58.0 | 54.17 | 33.59 | 35.61 | 41.47 |
| FracDet-v11 | 10.23 | 22.1 | 59.66 | 46.99 | 46.69 | 52.57 |
| YOLOv11 (baseline) | 10.71 | 26.4 | 53.23 | 44.81 | 44.63 | 48.66 |
| ADW-Net | 12.03 | 31.2 | 66.38 | **52.46** | **54.85** | **58.60** |

</details>

<details>
<summary>GRAZPEDWRI-DX · All 14 models</summary>

| Model | Params (M) | GFLOPs | Precision | Recall | AP50 | F1 |
|---|---:|---:|---:|---:|---:|---:|
| WCAY | 14.46 | 31.1 | 92.89 | 89.62 | 95.57 | 91.23 |
| CSFF-YOLOv5 | 8.85 | 17.7 | 92.98 | 90.48 | 95.81 | 91.71 |
| M3YOLOv5 | 24.34 | 277.8 | 93.07 | 89.90 | 95.38 | 91.46 |
| RT-DETR-R18 | 20.08 | 152.0 | 93.10 | 87.36 | 91.52 | 90.14 |
| YOLOv7-ATT | 36.53 | 103.2 | 93.31 | 89.15 | 94.74 | 91.18 |
| Mandible-YOLO | 8.14 | 68.8 | 93.65 | 89.81 | 95.55 | 91.69 |
| YOLOv12 | 9.07 | 19.3 | 92.33 | 90.14 | 95.59 | 91.22 |
| RF-DETR | 32.97 | 194.5 | **93.93** | 89.54 | 94.34 | 91.68 |
| YOLOv11-LA | 9.41 | 20.0 | 92.42 | **90.72** | 95.50 | 91.56 |
| YOLO-Master | 29.10 | 34.2 | 91.94 | **90.72** | 94.46 | 91.33 |
| PSCA-YOLO | 23.06 | 58.0 | 92.94 | 85.22 | 93.49 | 88.91 |
| FracDet-v11 | 10.23 | 22.1 | 93.57 | 89.51 | 95.30 | 91.49 |
| YOLOv11 (baseline) | 10.71 | 26.4 | 92.38 | 90.50 | 95.63 | 91.43 |
| ADW-Net | 12.03 | 31.2 | 93.51 | 90.09 | **95.87** | **91.77** |

</details>

## Ablations

<details>
<summary>Table II · Contributions of WLDM, LWFEM and GDWFB</summary>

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

</details>

<details>
<summary>Table III · Wavelet filters and reconstruction loss</summary>

| WLDM | LWFEM | Chest-FracX AP50 | FracAtlas AP50 |
|---|---|---:|---:|
| Learnable | Learnable with reconstruction loss | 44.15% | 50.17% |
| Fixed Haar | Learnable without reconstruction loss | 44.51% | 52.59% |
| Fixed Haar | Fixed Haar | 44.71% | 53.52% |
| Fixed Haar | Learnable with reconstruction loss | **48.63%** | **54.85%** |

</details>

<details>
<summary>Table IV · Transfer from GRAZPEDWRI-DX to FracAtlas</summary>

After pretraining on GRAZPEDWRI-DX, both detectors were fine-tuned on subsets of the FracAtlas training set and evaluated on the same FracAtlas test split.

| Initialization | FracAtlas training data | YOLOv11 AP50 | ADW-Net AP50 |
|---|---:|---:|---:|
| From scratch | 100% | 44.63% | 54.85% |
| Pretrained | 15% | 34.29% | 41.07% |
| Pretrained | 30% | 41.58% | 44.90% |
| Pretrained | 50% | 44.87% | 48.71% |
| Pretrained | 100% | 57.63% | **61.66%** |

</details>

## Visual analysis

![Detection examples on Chest-FracX, FracAtlas and GRAZPEDWRI-DX. Green boxes mark ground truth and red boxes mark predictions. ADW-Net appears in the rightmost column.](img/paper/fig5.webp)

**Figure 5.** Detection examples on Chest-FracX, FracAtlas and GRAZPEDWRI-DX. Green boxes mark ground truth and red boxes mark predictions. ADW-Net appears in the rightmost column.

<details>
<summary>Figure 6 · Feature maps</summary>

![Comparison of downsampling, enhancement and fusion features. Red boxes mark ground truth throughout this figure.](img/paper/fig6.webp)

**Figure 6.** Comparison of downsampling, enhancement and fusion features. Red boxes mark ground truth throughout this figure.

</details>

<details>
<summary>Figure 7 · Learned weights</summary>

![Subband weights across four LWFEM stages and spatial versus wavelet coefficients at P3–P5.](img/paper/fig7.webp)

**Figure 7.** Subband weights across four LWFEM stages and spatial versus wavelet coefficients at P3–P5.

</details>

<details>
<summary>Figure 8 · Failure cases</summary>

![Missed fractures (left) and false positives (right) across all three datasets. Green boxes mark annotations and red boxes mark predictions.](img/paper/fig8.webp)

**Figure 8.** Missed fractures (left) and false positives (right) across all three datasets. Green boxes mark annotations and red boxes mark predictions.

</details>

<details>
<summary>Figure 9 · Robustness tests</summary>

![AP50 on Chest-FracX and FracAtlas as noise, gamma, contrast and input size vary.](img/paper/fig9.webp)

**Figure 9.** AP50 on Chest-FracX and FracAtlas as noise, gamma, contrast and input size vary.

</details>

## Acknowledgements

This implementation builds on [Ultralytics](https://github.com/ultralytics/ultralytics) and draws on [HWD](https://github.com/apple1986/HWD), [MCA](https://github.com/CSDLLab/MCA) and [MLWNet](https://github.com/thqiu0419/MLWNet).
