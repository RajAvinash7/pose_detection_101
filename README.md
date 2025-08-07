# 🤖 Real-Time Pose Detection Visualizer 🎯  
*Human motion meets real-time machine learning in the browser.*


## 📌 Overview

This project uses the power of **ml5.js** and **Google’s MoveNet** model to create a real-time **human pose detector** — right inside your browser.

It captures live webcam video, processes body keypoints (like **nose**, **ears**, **shoulders**) in milliseconds, and overlays visual markers directly onto the video feed — giving you a smooth, interactive, and fun pose-tracking experience. No server, no backend — just AI running locally, blazing fast!

---

## 🚀 Features

- 🎥 Real-time webcam feed with pose tracking  
- 🧠 Powered by **MoveNet** – Google’s lightning-fast pose estimation model  
- 🛠️ Built using **ml5.js**, **p5.js**, and pure frontend magic  
- ✨ Tracks and highlights keypoints: nose, ears, and shoulders  
- 🔍 Logs pose data to console for easy experimentation and expansion  
- 🌐 Entirely browser-based – no installations or heavy dependencies

---

## 🧠 Tech Stack

| Tool/Library    | Purpose                           |
|----------------|------------------------------------|
| `ml5.js`        | ML in the browser, made easy       |
| `MoveNet`       | Real-time human pose estimation    |
| `p5.js`         | Creative drawing + canvas handling |
| `HTML5/CSS/JS`  | Core frontend development          |

---

## 🎯 How It Works

1. **Video Input:** Accesses webcam using `createCapture(VIDEO)` with flipped mode  
2. **Model Loading:** Initializes MoveNet model with `ml5.bodyPose()`  
3. **Pose Detection:** Detects 17 keypoints and filters the first detected pose  
4. **Visualization:** Highlights **nose**, **ears**, and **shoulders** using colored circles  
5. **Interactivity:** Click to log full pose data to the console for debugging or extension  

---

## 🔧 Setup Instructions

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/your-repo-name.git

2.Open index.html in your favorite browser (must support webcam access)

⚠️ This app requires camera permissions to function properly.

📹 Demo
👇 Check out the live demo in action!(in the file)




🧑‍💻 Developed By
Avinash Raj

“Code is poetry. ML is magic. And browsers are our canvas.” ✨
