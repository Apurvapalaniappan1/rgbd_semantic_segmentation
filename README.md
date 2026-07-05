# RGB-D Semantic Segmentation for Indoor Scene Understanding

## Overview

This repository contains an implementation of RGB-only, Depth-only, and dual-stream RGB-D semantic segmentation models using PyTorch.

The project explores semantic segmentation of indoor scenes by combining RGB and depth information, covering the complete workflow from data preprocessing and model training to evaluation and prediction visualization.

---

## Project Highlights

- Built a dual-stream semantic segmentation framework using pretrained ResNet50 backbones to fuse RGB and depth information.
- Developed the complete data preprocessing, training, and evaluation pipeline in PyTorch.
- Implemented RGB-only, Depth-only, and RGB-D semantic segmentation models for performance comparison.
- Visualized semantic segmentation predictions for qualitative evaluation.

---

## Example Dataset

The project uses paired RGB images, depth maps, and pixel-wise semantic labels for indoor scene understanding.

<p align="center">
    <img src="images/dataset_samples.png" width="850">
</p>

---

## Example Predictions

Example semantic segmentation predictions.

<p align="center">
    <img src="images/prediction_results.png" width="900">
</p>

---

## Model Comparison

Three semantic segmentation pipelines were implemented and evaluated.

| Model | Best Validation Accuracy (%) | Test Accuracy (%) |
|----------------|-------------------------:|-----------------:|
| Dual RGB-D | 87.06 | 87.61 |
| RGB Only | **87.26** | **87.82** |
| Depth Only | 83.57 | 84.11 |

The RGB-only and Depth-only implementations were used as baseline models for comparison with the dual-stream RGB-D approach.

---

## Repository Structure

```text
rgbd_semantic_segmentation/
│
├── images/
│   ├── dataset_samples.png
│   └── prediction_results.png
│
├── notebooks/
│   └── rgbd_semantic_segmentation.ipynb
│
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

---

## Technologies Used

- Python
- PyTorch
- Torchvision
- OpenCV
- NumPy
- Matplotlib
- Pillow
- Pandas
- ResNet50
- Jupyter Notebook

---

## Dataset

The dataset is **not included** in this repository.

The notebook expects the following dataset structure:

```text
Dataset/
├── train/
├── valid/
└── test/
```

Each split contains:

- RGB images
- Depth images
- Ground truth semantic labels
- Corresponding image lists

---

## Running the Project

1. Install the required dependencies.

```bash
pip install -r requirements.txt
```

2. Organize the dataset following the expected directory structure.

3. Open the notebook:

```text
notebooks/rgbd_semantic_segmentation.ipynb
```

4. Run the notebook sequentially to preprocess the data, train the models, evaluate performance, and visualize predictions.

---

## Skills Demonstrated

- Semantic Segmentation
- RGB-D Perception
- Deep Learning with PyTorch
- Transfer Learning
- Dataset Preprocessing
- Model Training and Evaluation
- Computer Vision
