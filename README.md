# Autonomous Perception & Object Detection System

This repository contains a comprehensive implementation of Object Detection using the **YOLOv8 (You Only Look Once)** architecture. The project demonstrates high-performance perception across two distinct domains: **Autonomous Driving Environments** and **Food/Agricultural Analysis**.

## 📌 Project Overview

This notebook serves as a pipeline for processing visual data to identify and localize objects in real-time. By leveraging the `ultralytics` framework, the system is capable of detecting multiple classes—ranging from vehicles and traffic signals on a road to various types of fruits in a still-life setting—with high confidence and precision.

## 🛠️ Tech Stack & Dependencies

The system is built using modern computer vision libraries:

* **Ultralytics YOLOv8**: The core engine for real-time object detection.
* **OpenCV (cv2)**: Used for sophisticated image manipulation and color space conversions.
* **Matplotlib & Seaborn**: For high-quality data visualization and result plotting.
* **NumPy**: Handling the numerical arrays and coordinate transformations.
* **PIL (Pillow)**: Image processing and handling.

## 🚗 Module 1: Self-Driving Car Perception

In this module, the model is tasked with identifying critical entities for autonomous navigation.

### Key Capabilities:

* **Vehicle Detection**: Localization of cars and trucks with bounding box coordinates.
* **Infrastructure Recognition**: Identifying traffic lights and their status to inform driving logic.
* **Inference Metrics**: Detailed logging of preprocessing, inference, and postprocessing speeds (averaging ~150-300ms per frame).

## 🍎 Module 2: Fruit Classification & Localization

This module demonstrates the model's versatility by applying the same detection logic to a "Fruits" dataset.

### Key Capabilities:

* **Multi-Class Detection**: Simultaneously identifies apples, bananas, and oranges.
* **Coordinate Extraction**: Provides exact `[x1, y1, x2, y2]` coordinates for every detected fruit.
* **Confidence Scoring**: Outputs a statistical probability for every detection (e.g., Apple: 0.91 confidence).

## 🚀 How It Works

1. **Environment Setup**: Installs the `ultralytics` package and imports necessary scientific computing libraries.
2. **Model Loading**: Initializes the `yolov8n.pt` (Nano) model, optimized for speed and efficiency.
3. **Data Acquisition**: Uses `glob` and `random` to sample images from Google Drive storage.
4. **Inference Pipeline**:
* The image is passed through the YOLO model.
* Bounding boxes (`xyxy`), class labels, and confidence scores are extracted.
* Results are plotted using `output.plot()` which renders the detections back onto the image.


5. **Visualization**: A side-by-side comparison function `ODImage()` is provided to view the "Before" (Original) and "After" (Detection) states.

## 📊 Sample Output

```text
Object 1 is: car
Coordinates are: [371.38, 131.61, 479.89, 219.70]
Confidence is: 0.94
-------
Object 2 is: traffic light
Confidence is: 0.66

```

## 📝 Usage

To test a specific image from your dataset, use the built-in function:

```python
ODImage('/path/to/your/image.jpg')

```

---

