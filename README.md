# 🧙‍♂️ Harry Potter’s Invisibility Cloak (Python + OpenCV)

A fun and educational **computer vision project** inspired by *Harry Potter’s Invisibility Cloak*.  
This project creates the illusion of invisibility by detecting a specific color (red) in a live video feed and replacing it with the captured background in real time.

When tutorials get boring, building something fun makes learning exciting — this project is a result of that mindset 🪄

---

## 📌 Project Overview

The **Invisibility Cloak** works by:
- Detecting a colored object (red cloak)
- Masking that color from the video stream
- Replacing it with the background image

This simple idea helped me understand **core image processing and computer vision concepts** in a practical way.

---

## 🎯 Features

- Real-time video processing
- Color detection using HSV color space
- Background replacement technique
- Smooth invisibility effect
- Beginner-friendly and easy to understand

---

## 🛠️ Tech Stack

- **Python** – Core programming language  
- **OpenCV** – Computer vision and image processing  
- **NumPy** – Matrix and array operations  

---

## ⚙️ How It Works

1. **Background Capture**  
   The webcam captures multiple frames at the start to store a clean background image.

2. **Live Video Feed**  
   Frames are continuously captured from the webcam.

3. **Color Detection**  
   - Each frame is converted from **BGR to HSV color space**.
   - HSV makes it easier to detect colors accurately.

4. **Mask Creation**  
   - A binary mask is created to detect the red color range.
   - Noise is reduced using morphological operations.

5. **Background Replacement**  
   - The detected red region is replaced with the stored background.
   - The remaining part of the frame remains unchanged.

6. **Final Output**  
   Both regions are combined to produce the invisibility effect in real time.

---

## ▶️ How to Run the Project

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/invisibility-cloak.git
