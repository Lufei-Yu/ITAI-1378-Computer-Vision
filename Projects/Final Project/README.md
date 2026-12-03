# SmartShelf – AI-Powered Retail Shelf Monitoring System

**Course:** ITAI-1378 – Computer Vision   
**Team Members:** Lufei Yu and Yilin Leng

---

## 1. Project Overview

SmartShelf is an AI-powered retail shelf monitoring prototype that uses computer vision to detect and count products on store shelves. The system analyzes shelf images, estimates inventory levels, and identifies shelves that may need restocking.

The project builds on the SmartShelf midterm prototype by organizing the image-processing and object-detection workflow into a more structured system with inventory analysis, visual alerts, and evaluation reports.

## 2. Problem Statement

Retail employees often need to manually inspect shelves to identify missing or low-stock products. Manual inspection can be time-consuming and may lead to delayed restocking or inaccurate inventory checks.

SmartShelf explores how computer vision can help automate shelf monitoring, identify low-stock conditions, and provide visual information that supports inventory management.

## 3. Proposed Solution

Our solution uses a YOLOv8 object-detection model to analyze retail shelf images.

The system:

- Accepts retail shelf images as input.
- Validates and processes images using OpenCV.
- Detects visible objects using YOLOv8.
- Counts detected objects.
- Compares the detected count with a configurable low-stock threshold.
- Displays a normal-stock or low-stock status.
- Saves annotated images and CSV evaluation results.

## 4. System Architecture

The SmartShelf workflow follows these stages:

1. **Shelf Image Input:** Provides normal, low-stock, and glare/failure test images.
2. **Image Preprocessing:** Loads and validates images using OpenCV.
3. **YOLOv8 Object Detection:** Detects objects and generates bounding boxes with confidence scores.
4. **Shelf Inventory Analysis:** Counts detected objects and checks the low-stock threshold.
5. **Alert and Visualization:** Displays inventory status and annotated images.
6. **Evaluation and Outputs:** Exports detection results and count-comparison metrics.

### Architecture Diagram

![SmartShelf System Architecture](./SmartShelf_Architecture.png)

## 5. Technical Approach

| Component | Technology |
|---|---|
| Programming Language | Python |
| Object Detection | YOLOv8 |
| Deep Learning Framework | Ultralytics |
| Image Processing | OpenCV |
| Data Analysis | Pandas |
| Visualization | Matplotlib |
| Development Environment | Jupyter Notebook / Google Colab |

### Model Configuration

- **Model:** YOLOv8
- **Default weights:** `yolov8s.pt`
- **Confidence threshold:** 0.35
- **Low-stock threshold:** 10 detected objects

**Important model note:** The default `yolov8s.pt` weights are general-purpose pretrained weights. They are not specifically trained to recognize every retail product. Fine-tuning on a retail shelf dataset, such as SKU-110K, or using another suitable retail-trained model is recommended for improved product detection.

## 6. Test Scenarios

The prototype evaluates three shelf-image scenarios:

| Test Scenario | Ground Truth Count | Purpose |
|---|---:|---|
| Normal Shelf | 24 | Test normal inventory conditions |
| Low-Stock Shelf | 6 | Test low-stock detection |
| Glare / Failure Case | 18 | Examine performance under challenging image conditions |

The low-stock threshold is configurable, allowing the system to identify when the detected item count falls below the selected value.

## 7. Key Features

- **Object Detection:** Uses YOLOv8 to locate visible objects in shelf images.
- **Inventory Counting:** Counts detected objects.
- **Low-Stock Detection:** Flags inventory counts below the configured threshold.
- **Visual Results:** Displays bounding boxes and inventory status.
- **Image Annotation:** Saves processed images for review.
- **CSV Reporting:** Exports detection and evaluation information.
- **Performance Evaluation:** Supports comparison between predicted counts and supplied ground-truth counts.

## 8. Project Outputs

The notebook generates a `results/` folder containing outputs such as:

- Annotated shelf images with bounding boxes.
- Normal-stock and low-stock status visualizations.
- Detection information in CSV format.
- Count-comparison and evaluation metrics.

The evaluation uses supplied ground-truth counts to calculate count errors. These results should be interpreted as prototype evaluation rather than a complete measure of retail product-recognition accuracy.

## 9. How to Run

### Option 1: Google Colab

1. Open Google Colab.
2. Upload `SmartShelf_agent.ipynb`.
3. Select a suitable runtime.
4. Run the notebook cells in order.
5. Allow the notebook to install the required packages.
6. Review the annotated images and CSV files generated in `results/`.

### Option 2: Local Jupyter Notebook

Install the required libraries:

```bash
pip install ultralytics opencv-python pandas matplotlib pillow
```

Then launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the SmartShelf notebook and execute the cells in sequence.

## 10. Challenges and Limitations

- General-purpose pretrained models may not reliably recognize all retail products.
- Overlapping products can make object counting difficult.
- Glare, poor lighting, and image quality can affect detection results.
- A reliable retail inventory system requires a suitable labeled dataset and model evaluation.
- The current prototype analyzes static images rather than continuously monitoring live cameras.

## 11. Future Improvements

- Fine-tune YOLOv8 using a retail shelf dataset.
- Improve product-specific detection and counting.
- Add real-time camera monitoring.
- Develop a dashboard for inventory visualization.
- Add product-category recognition.
- Store inventory history in a database.
- Generate automatic restocking notifications.
- Evaluate the model using precision, recall, and mAP.


## 12. Learning Outcomes

Through this project, we explored how computer vision can be applied to a practical retail inventory problem. We gained experience with YOLOv8 object detection, image preprocessing, inventory counting, threshold-based alerts, and evaluation using ground-truth data.

The project also helped us understand the importance of training data quality, model selection, and testing under different image conditions.




