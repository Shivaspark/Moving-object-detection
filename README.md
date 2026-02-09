# Moving Object Detection (Project #01)

The first project in my **AI/ML Learning Path**. This implementation focuses on the fundamentals of Computer Vision using Python and OpenCV.

## 📌 Overview
This project detects real-time motion in a video stream by identifying pixel-wise differences between frames. It serves as a foundation for understanding how machines "see" and interpret movement.

## 🛠️ Tech Stack
* **Language:** Python
* **Library:** OpenCV
* **Concepts:** Frame Differencing, Gaussian Blurring, Thresholding, Contour Detection.

## ⚙️ How It Works
1. **Preprocessing:** Converts frames to grayscale and applies Gaussian Blur to reduce noise.
2. **Background Modeling:** Captures an initial static frame as a reference.
3. **Difference Calculation:** Computes the absolute difference between the reference and the current frame.
4. **Motion Tracking:** Applies thresholding and finds contours to draw bounding boxes around moving objects.

## 🚀 Quick Start
1. Install OpenCV: `pip install opencv-python`
2. Run the script: `python moving object detection.py`
3. Press **'q'** to exit the stream.

---
*Follow my journey as I progress from basic CV to advanced Deep Learning!*
