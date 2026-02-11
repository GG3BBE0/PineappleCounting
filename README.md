# Pineapple Detection & Counting System

A YOLOv8-based object detection and counting system designed for agricultural applications, specifically for detecting and counting pineapples in images.

## Overview

This project implements an end-to-end machine learning pipeline using YOLOv8 for pineapple detection and counting. The system can accurately identify and count pineapples in images, making it useful for agricultural inventory management and crop monitoring.

**Key Features:**
- Automated dataset preparation with train/test split
- YOLOv8 Nano model training for efficient inference
- Comprehensive evaluation with multiple metrics (MAE, RMSE, MAPE)
- Generation of visual outputs with annotated detection results
- Performance analysis across different pineapple densities

## Visual Results


![pic1](infer_vis/0008_pred131_gt132.jpg)
![pic2](infer_vis/label_1098_pred56_gt59.jpg)

## Project Structure

```
pineappleCount/
├── pineapple.ipynb         # Main Jupyter notebook with complete ML pipeline
├── pred_vs_gt.csv          # Prediction vs ground truth comparison
├── infer_vis/              # Visualization outputs
│   └── {image}_pred{count}_gt{count}.jpg
└── README.md               # This file
```

## Usage

### Running the Notebook

1. Open `pineapple.ipynb` in Jupyter Notebook or Google Colab
2. Update `DATA_ROOT` to point to your dataset location
3. Ensure your dataset follows YOLO format:
   - Image files in one directory
   - Corresponding `.txt` label files with the same names
4. Run all cells sequentially

### Expected Inputs

- **Dataset Structure:**
```
ABCCC/
├── image1.jpg
├── image1.txt
├── image2.jpg
├── image2.txt
└── ...
```

- **Label Format:** YOLO format (class x_center y_center width height, normalized)


## Workflow

### 1. Data Preparation
- List all images and verify corresponding label files exist
- Split data into 80% training / 20% testing sets
- Organize into YOLO directory structure

### 2. Model Training
- Train YOLOv8 Nano on pineapple dataset
- Single class: "pineapple"
- Save best model checkpoint

### 3. Inference & Evaluation
- Run detection on test images
- Count detected pineapples per image
- Compare predictions with ground truth labels
- Generate annotated visualizations

### 4. Performance Metrics
- **MAE** (Mean Absolute Error)
- **RMSE** (Root Mean Square Error)
- **MAPE** (Mean Absolute Percentage Error)

## Results

The system was evaluated on **59 test images** divided into two categories:

### Performance by Category

**Category 1 (label_1) - 44 images:**
- Pineapple count range: 50-60 per image
- Performance: Excellent accuracy (0-3 pineapple error margin)
- Many perfect predictions (0 error)

**Category 3 (label_3) - 15 images:**
- Pineapple count range: 160-222 per image
- Performance: Moderate accuracy (40-99 pineapple error margin)
- More challenging due to higher density/complexity

### Output Files

- **pred_vs_gt.csv**: Complete comparison table with columns:
  - `image`: Image filename
  - `pred_count`: Number of detected pineapples
  - `gt_count`: Ground truth count from labels
  - `abs_error`: Absolute difference
  - `sq_error`: Squared error

- **infer_vis/**: Annotated images showing:
  - Bounding boxes around detected pineapples
  - Filename format: `{original_name}_pred{predicted}_gt{ground_truth}.jpg`
  - Example: `label_1_46_pred52_gt52.jpg` (perfect prediction)

## Performance Observations

The YOLOv8 Nano model demonstrates:
- High accuracy on moderate-density pineapple images
- Fast inference suitable for real-time applications
- Reduced accuracy on very high-density scenarios
- Potential for improvement with larger model variants (YOLOv8s/m/l)

---