# 🔭 Monocular Depth Estimation on NYU Depth V2

## 📌 Overview

Monocular depth estimation is the task of predicting a dense depth map from a single 2D RGB image — without any stereo or LiDAR input. This project builds and trains a deep learning model on the **NYU Depth V2** dataset, which contains paired RGB and depth images of indoor scenes.

> 💡 **Note:** In the depth maps, **brighter areas = farther from the camera** (more depth).

---

## 📁 Dataset

- **Name:** [NYU Depth V2](https://www.kaggle.com/datasets/soumikrakshit/nyu-depth-v2)
- **Source:** Kaggle
- **Content:** Paired RGB images and grayscale depth maps of indoor scenes
- **Split:**
  - ~90% Training
  - ~9% Validation
  - ~1% Test

---

## 🏗️ Model Architecture

| Component | Details |
|-----------|---------|
| Architecture | UNet++ |
| Encoder | ResNeXt50_32x4d (pretrained) |
| Input channels | 3 (RGB) |
| Output channels | 1 (depth map) |
| Library | `segmentation-models-pytorch` |

The encoder is **frozen for the first 2 epochs** (decoder-only training), then **unfrozen** for full fine-tuning — a common transfer learning strategy to stabilize early training.

---

## ⚙️ Training Details

| Parameter | Value |
|-----------|-------|
| Epochs | 5 |
| Freeze epochs | 2 |
| Batch size | 64 |
| Optimizer | AdamW |
| Learning rate | 1e-3 (with OneCycleLR) |
| Weight decay | 0.02 |
| Loss function | MSELoss |
| Mixed precision | ✅ (AMP / GradScaler) |
| Gradient clipping | max_norm = 2.0 |

---

## 📊 Metrics

| Metric | Description |
|--------|-------------|
| **SSIM** | Structural Similarity Index — measures perceptual similarity (higher = better) |
| **MSE** | Mean Squared Error — measures pixel-level error (lower = better) |

---

## 🔄 Data Augmentation

Training augmentations (via `albumentations`):
- Horizontal Flip
- Gaussian Noise
- Motion / Median / Standard Blur
- RGB Shift
- Random Brightness & Contrast
- Random Resized Crop (384×384)
- Color Jitter
- Shift, Scale & Rotate
- Hue Saturation Value

All images resized to **224×224** and normalized using ImageNet stats.

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/Lakshya759/monocular_Depth_Estimation.git
cd 
monocular_Depth_Estimation
```

### 2. Install dependencies
```bash
pip install segmentation-models-pytorch torchmetrics albumentations opencv-python
```

### 3. Download the dataset
Set up your Kaggle API key and run:
```bash
kaggle datasets download -d soumikrakshit/nyu-depth-v2
```

### 4. Run the notebook
Open `monocular_Depth_Estimation_NYUV2.ipynb` in Jupyter or Google Colab.

---

## 📦 Dependencies

```
torch
segmentation-models-pytorch
torchmetrics
albumentations
opencv-python
Pillow
scikit-learn
matplotlib
seaborn
pandas
numpy
tqdm
```

---

## 📈 Results

Training logs track loss, SSIM, and MSE across epochs for both train and validation sets. The best model (by validation SSIM) is saved as:

```
nyu-v2-depth-resnext50_32x4d-unetplusplus.pt
```

Sample prediction visualization shows: **Input RGB | Predicted Depth | Ground Truth Depth**

---

## 📂 Project Structure

```
├── monocular_Depth_Estimation_NYUV2.ipynb   # Main notebook
├── logs.csv                                  # Training logs
├── nyu-v2-depth-resnext50_32x4d-unetplusplus.pt  # Saved best model
└── README.md
```

---

## 🙏 Acknowledgements

- Dataset: [NYU Depth V2 on Kaggle](https://www.kaggle.com/datasets/soumikrakshit/nyu-depth-v2) by Soumik Rakshit
- Model library: [segmentation-models-pytorch](https://github.com/qubvel/segmentation_models.pytorch)
- Augmentations: [Albumentations](https://albumentations.ai/)
