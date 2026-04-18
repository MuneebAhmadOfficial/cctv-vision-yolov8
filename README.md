# 🛡️ CCTV Vision: YOLOv8 Object Detection

A streamlined computer vision project designed to automate object detection in surveillance environments. This repository leverages the **YOLOv8** (You Only Look Once) architecture to identify urban objects like people and vehicles with high speed and precision.

---

## ✨ Key Features

*   **Nano-Inference Engine**: Uses the `yolov8n` model for sub-300ms inference times, making it ideal for real-time edge computing.
*   **Automated Annotation**: Integrated visualization logic that draws bounding boxes and confidence scores automatically.
*   **Performance Analytics**: Detailed logs for pre-processing, neural network inference, and post-processing speeds.
*   **High Precision**: Pre-trained on the COCO dataset, optimized for detecting pedestrians, cars, and traffic infrastructure.

---

## 🗺️ Navigation Flow

The project is structured to guide you from raw data to visual results:

1.  **Environment Setup**: 
    *   `requirements.txt`: Start here to install dependencies (`ultralytics`, `opencv`, `matplotlib`).
2.  **Input Layer**:
    *   `/data`: Place your raw CCTV images or video frames in this folder.
3.  **Processing Hub**:
    *   `main.ipynb`: The primary execution script. This notebook loads the model, runs the inference, and handles the logic.
4.  **Weights Storage**:
    *   `yolov8n.pt`: The model weights (automatically downloaded on the first run).
5.  **Results Output**:
    *   `/runs/detect/`: The final destination where annotated images with detection boxes are saved.

---

## 🚀 Quick Start

### 1. Installation
```bash
git clone [https://github.com/your-username/cctv-vision-yolov8.git](https://github.com/your-username/cctv-vision-yolov8.git)
pip install -r requirements.txt
