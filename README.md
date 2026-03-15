# Face Detection System

A **real-time face detection system** using **Python** and **OpenCV**. This project detects faces from a webcam feed, displays a rectangle around each detected face, shows the name above the face, counts the number of faces, and automatically saves detected faces into a dataset folder. It can be easily extended for **Face Recognition** or **Face Mask Detection** applications.

---

## Features

- **Real-Time Face Detection** – Detects faces from a live webcam feed using Haar Cascade classifier.
- **Display Name** – Shows a predefined name (e.g., "Kripesh") above each detected face.
- **Face Count** – Displays the total number of faces detected in real time.
- **Save Detected Faces** – Automatically saves cropped face images into a `dataset` folder.
- **Extendable for Face Recognition** – Saved face images can be used to train a recognition system using LBPH (Local Binary Patterns Histograms).
- **Extendable for Mask Detection** – Can be upgraded to detect masks using a CNN-based classifier.

---
---

## Model Used

- **Face Detection Model:** Haar Cascade Classifier (pre-trained by OpenCV)  
- **Face Recognition (optional upgrade):** Local Binary Patterns Histograms (LBPH)  
- **Face Mask Detection (optional upgrade):** Convolutional Neural Networks (CNN) like MobileNetV2

---

## Tech Stack

- **Programming Language:** Python 3.10+  
- **Computer Vision Library:** OpenCV (`opencv-python`)  
- **Data Handling:** NumPy  
- **Optional Deep Learning:** TensorFlow / Keras for mask detection or advanced recognition  
- **Version Control:** Git & GitHub

---

## How It Works

1. **Start Webcam:** Captures real-time frames from your camera.  
2. **Convert to Grayscale:** Haar Cascade works faster on grayscale images.  
3. **Detect Faces:** Using Haar Cascade pre-trained model to locate faces in each frame.  
4. **Draw Rectangle:** Highlights each detected face with a colored rectangle.  
5. **Display Name:** Shows predefined name above each rectangle.  
6. **Face Count:** Shows total number of faces detected on the top-left of the screen.  
7. **Save Faces:** Cropped face images are automatically saved into the `dataset` folder.  
8. **Optional Upgrades:** Use LBPH or CNN models for recognition or mask detection.

---

## Requirements

- Python 3.10+  
- OpenCV: `pip install opencv-python`  
- NumPy: `pip install numpy`

---


## Demo

**Face Detection with Name & Count**
