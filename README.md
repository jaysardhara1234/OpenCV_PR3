# 🖼️ Image Processing & Object Detection using OpenCV and YOLO

## 📌 Project Overview

This project explores classical image processing techniques and deep-learning-based detection using **OpenCV, YuNet, and YOLOv8**.

It covers image preprocessing, morphological operations, bitwise operations, histogram analysis, face detection, object detection, and a comparison of detection techniques.

## 🎯 Objectives

- Understand basic image processing using OpenCV.
- Apply morphological operations to remove noise and modify image structures.
- Perform image masking using bitwise operations.
- Analyse grayscale and colour histograms.
- Detect faces using the YuNet model.
- Detect objects using the pretrained YOLOv8 model.
- Experiment with confidence and IoU thresholds.
- Compare detection results before and after morphological preprocessing.

## 🛠️ Technologies Used

- **Python** – Programming language
- **OpenCV** – Image processing and face detection
- **NumPy** – Numerical operations and array manipulation
- **Matplotlib** – Image and graph visualization
- **Ultralytics YOLOv8** – Object detection
- **YuNet** – Lightweight face detection model

## 📂 Project Tasks

### 1️⃣ Environment Setup & Morphological Operations
- Environment setup and image loading
- Image binarization
- Erosion, dilation, opening, and closing
- Comparison of different kernel shapes and sizes

### 2️⃣ Bitwise Operations & Image Histograms
- Bitwise AND, OR, XOR, and NOT
- Region of Interest (ROI) extraction
- Masked image overlay
- Grayscale and colour histogram analysis
- Brightness and contrast adjustment

### 3️⃣ Face Detection with YuNet
- Load the pretrained YuNet face detector
- Detect faces in static images
- Real-time face detection using a webcam
- Experiment with different confidence thresholds
- Apply Gaussian blur to detected face regions for privacy

### 4️⃣ Object Detection with YOLOv8
- Load pretrained YOLOv8n
- Detect objects in static images
- Real-time object detection using a webcam
- Experiment with confidence and IoU thresholds
- Generate a per-class detection summary

### 5️⃣ Integrated Pipeline & Final Comparison
- Add salt-and-pepper noise to an image
- Apply morphological opening and closing
- Compare YOLO detections before and after preprocessing
- Prepare a final comparison of classical and deep-learning techniques
- Summarize findings and deployment considerations

## 📁 Project Files

Keep the notebook, images, and YuNet model file in the project folder.

Important files include:

- `Image_Classification.ipynb` – Main Jupyter Notebook
- `face_detection_yunet_2023mar.onnx` – YuNet face detection model
- `lena.jpg`
- `baboon.jpg`
- `coin.jpg`
- `Front.jpg`
- `Side-profile.jpg`
- `Sunglasses.jpg`
- `Multiple Faces.jpg`
- `Person.jpg`
- `Car.jpg`
- `Chair.jpg`

**Note:** Use filenames with the same capitalization as in the notebook.

## 📷 Webcam Note

The real-time YuNet and YOLO webcam implementations are included in the notebook.

A connected webcam is required to execute these tasks. Webcam testing could not be performed on the development PC because a camera was unavailable.

## 📊 Expected Outcomes

- Understand fundamental image processing operations.
- Visualize the effects of morphological transformations.
- Analyse image intensity and colour distributions.
- Detect faces and facial landmarks using YuNet.
- Detect multiple object categories using YOLOv8n.
- Understand how confidence and IoU thresholds affect detections.
- Observe how morphological preprocessing can influence object detection.

## 👨‍💻 Conclusion

This project demonstrates the practical use of classical image processing and deep-learning-based detection techniques.

OpenCV provides useful preprocessing and image manipulation tools, YuNet enables lightweight face detection, and YOLOv8n supports general object detection.

The experiments help understand their applications, capabilities, and limitations in computer vision.
