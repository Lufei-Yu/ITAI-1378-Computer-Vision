## Results

The SmartShelf Vision project was tested using three sample shelf images with a YOLOv8s object detection model.

### 1. Sample Prediction Results

| Test Image | Reference Count* | Detected Objects | System Status |
|---|---:|---:|---|
| test_normal_shelf.jpg | 24 | 0 | LOW STOCK ALERT |
| test_low_stock.jpg | 6 | 3 | LOW STOCK ALERT |
| test_failure_glare.jpg | 18 | 2 | LOW STOCK ALERT |

*Reference counts are unverified demo values, not confirmed ground truth.*

### 2. Detection Examples

The model produced the following sample predictions:

| Image | Detected Class | Confidence |
|---|---|---:|
| test_low_stock.jpg | Banana | 91.67% |
| test_low_stock.jpg | Apple | 81.56% |
| test_low_stock.jpg | Apple | 42.63% |
| test_failure_glare.jpg | Person | 62.46% |
| test_failure_glare.jpg | Book | 38.19% |

The normal shelf image produced no detections.

### 3. Performance Summary

| Evaluation Metric | Actual Result |
|---|---:|
| Images Processed | 3 |
| Total Detections | 5 |
| Average Inference Time | 1,107.34 ms |
| Confidence Threshold | 0.35 |
| Low-Stock Threshold | 10 objects |
| Images Triggering Low-Stock Alerts | 3 |


### 4. Generated Output Files

The notebook generates the following files in the `results/` directory:

- `enhanced_test_normal_shelf.jpg` – Annotated normal shelf image.
- `enhanced_test_low_stock.jpg` – Annotated low-stock image.
- `enhanced_test_failure_glare.jpg` – Annotated failure-case image.
- `enhanced_metrics_summary.csv` – Detection summary and inference time for each image.
- `enhanced_detection_details.csv` – Individual detection classes, confidence scores, and bounding-box coordinates.

### 5. Key Findings

- The system successfully processed all three sample images.
- The low-stock detection workflow generated alerts for all three images.
- The model detected bananas and apples in the low-stock sample.
- The failure-case image produced unrelated detections, including a person and a book.
- The normal shelf image produced zero detections, demonstrating limitations in recognizing retail shelf products.

### 6. Conclusion

The project demonstrates an AI-powered shelf-monitoring prototype using YOLOv8s, OpenCV, and Python. It combines object detection, visible-object counting, low-stock alert generation, and CSV-based result reporting.

The results also show that a general-purpose YOLO model has limitations in retail product recognition. Future improvements should include training on retail-specific datasets, improving detection accuracy, and validating inventory counts against manually labeled images.
