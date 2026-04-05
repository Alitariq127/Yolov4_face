# Yolov4_face
face object detection yolov4.
# 🎯 YOLOv4 Real-Time Object Detection on Webcam (Google Colab)

Real-time object detection using **Scaled-YOLOv4 (yolov4-csp)** running directly on your webcam feed inside **Google Colab**. Detects 80 object classes from the COCO dataset with state-of-the-art speed and accuracy.

---

## 📌 Overview

This project demonstrates how to run **YOLOv4 object detection** on:
- 📸 **Static webcam images** — capture a photo and detect objects instantly
- 🎥 **Live webcam video** — stream real-time detections overlaid on your feed

It uses [AlexeyAB's Darknet](https://github.com/AlexeyAB/darknet) as the backend and JavaScript to access your browser's webcam from within Colab.

---

## 🧠 Model

| Property | Value |
|----------|-------|
| Architecture | Scaled-YOLOv4 (yolov4-csp) |
| Dataset | COCO (80 classes) |
| Backend | AlexeyAB Darknet |
| Hardware | GPU (CUDA + cuDNN) |

---

## 🚀 Getting Started

### Prerequisites

- Google Colab with **GPU runtime** enabled
  - `Runtime` → `Change runtime type` → `GPU`
- A webcam connected to your device
- Browser with webcam permissions granted

### Steps

1. **Clone this repository** or open the notebook in Google Colab.

2. **Run all cells** in order. The notebook will:
   - Clone AlexeyAB's Darknet repository
   - Build Darknet with GPU + OpenCV + cuDNN support
   - Download pre-trained `yolov4-csp.weights`
   - Load the YOLO network
   - Run detection on a test image
   - Launch webcam capture (image or video)

---

## 📦 Dependencies

All dependencies are handled within the notebook:

```bash
# Darknet (auto-cloned and built)
git clone https://github.com/AlexeyAB/darknet

# Python packages (available in Colab by default)
opencv-python
numpy
Pillow
matplotlib
IPython
```

---

## 🗂️ Project Structure

```
yolov4_webcam.py
│
├── Darknet Setup
│   ├── Clone AlexeyAB/darknet
│   ├── Enable GPU, OpenCV, cuDNN, LIBSO in Makefile
│   └── Build Darknet
│
├── Model Loading
│   ├── Download yolov4-csp.weights
│   └── Load network + class names + colors
│
├── Helper Functions
│   ├── darknet_helper()     — Run YOLO on a frame
│   ├── js_to_image()        — Convert JS webcam data to OpenCV image
│   └── bbox_to_bytes()      — Convert bounding box overlay to base64 PNG
│
├── Image Detection
│   └── take_photo()         — Capture webcam photo → detect → display
│
└── Video Detection
    ├── video_stream()        — Initialize JS video stream
    └── video_frame()         — Capture frame + update overlay in real time
```

---

## 🔍 How It Works

### Image Mode
1. A JavaScript snippet activates your webcam and lets you click **Capture**.
2. The captured image is converted from base64 → NumPy array → OpenCV BGR.
3. YOLOv4 runs inference and draws bounding boxes with labels and confidence scores.
4. The annotated image is saved and displayed.

### Video Mode
1. JavaScript creates a live video stream from your webcam.
2. Each frame is captured, passed through YOLOv4, and bounding boxes are rendered on a transparent overlay.
3. The overlay is converted to base64 PNG and injected back over the video feed in real time.
4. Click the video to stop the stream.

---

## 📊 Example Output

Each detected object is labeled with:
- **Class name** (e.g., `person`, `car`, `dog`)
- **Confidence score** (e.g., `[0.87]`)
- **Bounding box** drawn in a unique color per class

---

## ⚠️ Notes

- This notebook is designed to run in **Google Colab** only — webcam access relies on browser JavaScript APIs.
- Inference speed depends on your assigned GPU. Scaled-YOLOv4 is optimized for speed without sacrificing accuracy.
- Clicking on the video stream or the overlay image will **stop** the live detection loop.

---

## 📚 References

- [AlexeyAB Darknet](https://github.com/AlexeyAB/darknet)
- [Scaled-YOLOv4 Paper](https://arxiv.org/abs/2011.08036)
- [COCO Dataset](https://cocodataset.org/)
- Original tutorial: [The AI Guy YouTube Channel](https://www.youtube.com/channel/UCrydcKaojc44XnuXrfhlV8Q)

---

## 👤 Author

**Syed Ali Tariq**
- 🔗 [LinkedIn](https://www.linkedin.com/in/syed-ali-tariq-20b97b382/)
- 💻 [GitHub](https://github.com/Alitariq127)

---

## 📄 License

This project is for educational purposes. Model weights and Darknet are subject to their respective licenses.
