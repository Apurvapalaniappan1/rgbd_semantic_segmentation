# Deep Learning for Visual Perception

Two individual deep-learning studies covering object detection and multimodal semantic segmentation. The projects were developed using PyTorch as part of master's-level coursework in computer vision and sensor fusion.

## Project Overview

| Study | Task | Models | Main Result |
|---|---|---|---|
| Custom Car Object Detection | Bounding-box detection | Faster R-CNN, RetinaNet | RetinaNet achieved 0.895 mAP with 123.85 ms/image inference |
| RGB-D Forest Semantic Segmentation | Pixel-wise segmentation | Dual-stream ResNet50, RGB-only and depth-only baselines | RGB-D model achieved 87.61% test pixel accuracy |

## 1. Custom Car Object Detection

A transfer-learning pipeline for detecting cars using a self-curated and manually annotated dataset.

### Dataset and Preprocessing

- Collected 210 car images from Openverse and Wikimedia Commons
- Included both single-car and multi-car scenes
- Annotated the images using makesense.ai
- Exported bounding boxes in Pascal VOC XML format
- Split the dataset into 160 training and 50 test images
- Implemented XML parsing, image resizing, bounding-box scaling and custom PyTorch dataloaders

The dataset is not included because individual image-source and redistribution records are unavailable.

### Models

Two pretrained ResNet50-FPN object detectors were fine-tuned and compared:

- Faster R-CNN: two-stage detector using region proposals
- RetinaNet: one-stage detector using focal loss

Both backbones were frozen, and their task-specific prediction heads were adapted for car detection.

### Results

| Model | Detector Type | mAP | mAP50 | Mean Inference Time |
|---|---|---:|---:|---:|
| Faster R-CNN | Two-stage | 0.877 | 1.000 | 230.88 ms/image |
| RetinaNet | One-stage | **0.895** | **1.000** | **123.85 ms/image** |

The reported mAP is COCO-style mean Average Precision across IoU thresholds from 0.50 to 0.95. Inference times were measured on an NVIDIA GeForce GTX 1650 GPU and are hardware-dependent.

RetinaNet achieved slightly higher mAP and was approximately 1.9 times faster than Faster R-CNN on the test system.

### Example Predictions

| Faster R-CNN | RetinaNet |
|---|---|
| ![Faster R-CNN prediction](images/object_detection/faster_rcnn_prediction_1.png) | ![RetinaNet prediction](images/object_detection/retinanet_prediction_1.png) |

Additional qualitative comparisons are available in [`images/object_detection`](images/object_detection).

## 2. RGB-D Forest Semantic Segmentation

A multimodal semantic-segmentation pipeline for outdoor forest scenes using paired RGB and colourised-depth images.

### Dataset

The study uses a 366-image subset of the [Freiburg Forest Dataset](https://deepscene.cs.uni-freiburg.de/):

- 200 training images
- 66 validation images
- 100 test images
- Six classes: void, vegetation, grass, obstacle, trail and sky
- RGB images, colourised depth maps and pixel-wise ground-truth masks

The dataset is not redistributed in this repository. It is available from its official source under its own licence conditions.

![RGB-D dataset samples](images/rgbd_segmentation/dataset_samples.png)

### Models

Three segmentation pipelines were implemented:

- Dual-stream RGB-D model with separate pretrained ResNet50 encoders
- RGB-only baseline
- Depth-only baseline

For the dual-stream model, RGB and depth features are extracted independently and concatenated before passing through a convolutional segmentation head. The resulting class logits are bilinearly upsampled to the original input resolution.

### Training and Evaluation

The pipeline includes:

- RGB, depth and mask loading and resizing
- Colour-mask conversion into class IDs
- Custom PyTorch datasets and dataloaders
- Multiclass Dice loss with ignored-pixel handling
- AdamW optimization and gradient clipping
- Pixel-accuracy evaluation
- Prediction-mask reconstruction and visualisation

### Results

| Model | Best Validation Pixel Accuracy | Test Pixel Accuracy |
|---|---:|---:|
| Dual RGB-D | 87.06% | 87.61% |
| RGB Only | **87.26%** | **87.82%** |
| Depth Only | 83.57% | 84.11% |

RGB-only achieved the highest pixel accuracy, while the dual-stream model performed comparably and substantially outperformed the depth-only baseline. The experiment demonstrates that additional modalities do not automatically improve performance and that fusion design and dataset characteristics influence the result.

![RGB-D segmentation predictions](images/rgbd_segmentation/prediction_results.png)

## Repository Structure

```text
deep-learning-visual-perception/
├── object_detection/
│   └── notebooks/
│       └── car_detection.ipynb
├── rgbd_segmentation/
│   └── notebooks/
│       └── rgbd_semantic_segmentation.ipynb
├── images/
│   ├── object_detection/
│   └── rgbd_segmentation/
├── requirements.txt
├── LICENSE
└── README.md
```

## Installation

```bash
git clone git@github.com:Apurvapalaniappan1/deep-learning-visual-perception.git
cd deep-learning-visual-perception

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Dataset Configuration

The datasets are intentionally excluded from version control.

### Car Detection

By default, the object-detection notebook expects:

```text
object_detection/dataset/
├── images/
│   ├── train/
│   └── test/
└── annotations/
    ├── train/
    └── test/
```

Annotations must use Pascal VOC XML format. A different location can be supplied through:

```bash
export CAR_DATASET_ROOT=/absolute/path/to/car/dataset
```

### Freiburg Forest RGB-D Segmentation

By default, the segmentation notebook expects:

```text
rgbd_segmentation/Dataset/
├── train/
│   ├── rgb/
│   ├── depth_color/
│   └── GT_color/
├── valid/
│   ├── rgb/
│   ├── depth_color/
│   └── GT_color/
└── test/
    ├── rgb/
    ├── depth_color/
    └── GT_color/
```

A different location can be supplied through:

```bash
export FREIBURG_FOREST_ROOT=/absolute/path/to/Freiburg/Forest/Dataset
```

Open the relevant notebook after installing the dependencies and configuring its dataset location.

## Technologies

Python, PyTorch, Torchvision, OpenCV, NumPy, Pandas, Matplotlib, Pillow, Jupyter, transfer learning, object detection, semantic segmentation and multimodal feature fusion.

## Dataset Citation

The RGB-D segmentation study uses the Freiburg Forest Dataset:

> Abhinav Valada, Gabriel Oliveira, Thomas Brox, and Wolfram Burgard. “Deep Multispectral Semantic Scene Understanding of Forested Environments using Multimodal Fusion.” International Symposium on Experimental Robotics, 2016.

## Licence

The project code is available under the MIT Licence. The datasets are not included and remain subject to their respective source and licence conditions.