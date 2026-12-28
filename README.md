# InsulatorInspect

**Drone-Based Defective Insulator Detection Using YOLOv8**

## Project ID
EN-11

## Overview
InsulatorInspect is a deep-learning project designed to identify normal and defective electrical insulators from inspection images using the YOLOv8 object-detection model.

## Dataset
- Dataset: Chinese Power Line Insulator Dataset (CPLID)
- Total images: 848
- Normal images: 600
- Defective images: 248
- Training: 593 images
- Validation: 127 images
- Testing: 128 images

Dataset source: https://zenodo.org/records/3656611

## Technologies
- Python
- YOLOv8n
- PyTorch
- Ultralytics
- OpenCV
- Google Colab

## Methodology
1. Dataset collection
2. Image preprocessing
3. XML annotation conversion to YOLO format
4. Dataset splitting
5. YOLOv8n model training
6. Model evaluation
7. Defect detection

## Limitations
The defective images in CPLID are synthetically generated. Further evaluation with real-world drone images is required.

## Future Scope
Integration with drone-based inspection systems and testing under different environmental conditions.

## Author
Subashini Govindaraj  
Artificial Intelligence and Data Science  
Arunai Engineering College
