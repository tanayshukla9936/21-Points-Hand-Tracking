
# ✋ 21 Points Hand Tracking Using Python

## 📌 Project Overview
This project uses Computer Vision to detect and track human hands in real-time using a webcam.

It uses Python, OpenCV, and MediaPipe to detect 21 landmarks on each hand and display the hand skeleton on the screen.

## 🚀 Features
- Real-time hand detection
- Tracking up to 2 hands
- Detection of 21 hand landmarks
- Hand skeleton visualization
- Live webcam feed

## 🛠️ Technologies Used
- Python
- OpenCV
- MediaPipe

## 📦 Installation

1. Clone this repository:

   git clone YOUR_REPOSITORY_URL

2. Open the project folder:

   cd 21-Points-Hand-Tracking

3. Install the required libraries:

   pip install opencv-python mediapipe


## ▶️ How to Run

Run the following command:

python project2.py

Your webcam will open and start detecting hand landmarks.

Press Q to exit the application.

## 📷 How It Works

1. Captures live video using OpenCV.
2. Converts the video from BGR to RGB.
3. Processes the image using MediaPipe Hands.
4. Detects 21 landmarks on each hand.
5. Draws connections between landmarks.
6. Displays the real-time output.

## 🎯 Future Improvements
- Finger counting
- Hand gesture recognition
- Virtual mouse control
- Gesture-based computer interaction

## 👨‍💻 Author

**Tanay Shukla**

## ⭐ Acknowledgements
- OpenCV
- MediaPipe
- Google MediaPipe Team
