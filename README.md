# Lane Detection

This project implements a **Lane Detection System** using **Python** and **OpenCV**. It detects lane lines from road images or videos, visualizes them clearly, and can be adapted for autonomous driving or advanced driver-assistance systems (ADAS).

---

## 🚀 Features
- Detects lanes in both **images** and **video streams**
- Uses **Canny Edge Detection**, **Region of Interest (ROI)** masking, and **Hough Line Transform**
- Smooths output using **averaging of slopes and intercepts**
- Real-time visualization with **OpenCV**
- Video output generation using **MoviePy**

---

## 🧠 Tech Stack
- **Python 3.x**
- **OpenCV**
- **NumPy**
- **Matplotlib**
- **MoviePy**

---

## 📦 Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/your-username/lane-detection.git
cd lane-detection
pip install -r requirements.txt
```

---

## ▶️ Usage

To run the notebook:

```bash
jupyter notebook main.ipynb
```

Or, if converted to a Python script:

```bash
python main.py
```


---

## 📊 Working Principle
1. **Grayscale Conversion** – Simplifies image processing.  
2. **Gaussian Blur** – Reduces noise.  
3. **Canny Edge Detection** – Highlights edges.  
4. **Region of Interest (ROI)** – Focuses on the road area.  
5. **Hough Line Transform** – Detects line segments.  
6. **Line Averaging & Extrapolation** – Stabilizes lane visualization.

---

## 📈 Results
- Accurate detection of lane lines under normal daylight conditions.
- Smooth line tracking across video frames.


---

## 🔮 Future Improvements
- Handle curved or faded lanes.
- Improve performance in rain, fog, or low light.
- Add lane departure warning or steering angle estimation.

---
