<div align="center">
  <h1>Gesture Volume Control</h1>
  
  <video src="images/output.mp4" width="80%" controls autoplay loop muted></video>

  <p>
    A hands-free way to control your system volume using just your thumb and index finger! 
    Built with Python, OpenCV, and MediaPipe.
  </p>
</div>

## 🚀 About The Project

I've always been fascinated by computer vision and how it can bridge the gap between humans and machines. This project is a fun exploration into that world. It uses your webcam to detect your hand gestures in real-time. By simply measuring the distance between your thumb and index finger, it adjusts your computer's volume—pinch to lower it, spread to raise it.

It's a simple yet effective demonstration of how powerful libraries like MediaPipe can be for creating intuitive interfaces.

## 🛠️ How It Works

The magic happens in a few steps:
1.  **Hand Detection**: Using MediaPipe's robust hand tracking model, the application identifies key landmarks on your hand.
2.  **Distance Calculation**: It specifically tracks the tips of your thumb and index finger.
3.  **Volume Mapping**: The distance between these two points is calculated and mapped to your system's volume range.
4.  **Visual Feedback**: A volume bar and percentage are drawn on the screen so you can see exactly what's happening.

## 🖥️ Tech Stack

*   [OpenCV](https://opencv.org/) - For image processing and webcam access.
*   [MediaPipe](https://google.github.io/mediapipe/) - For recognizing hand landmarks.
*   [Pycaw](https://github.com/AndreMiras/pycaw) - For controlling the Windows audio endpoint.
*   [NumPy](https://numpy.org/) - For numerical operations.

## 📦 Getting Started

Want to try this out yourself? Here's how to get it running on your machine.

### Prerequisites

You'll need Python installed. Then, grab the dependencies:

```bash
pip install -r requirements.txt
```

### Running the App

Simply run the main script:

```bash
python main.py
```

A window will pop up showing your webcam feed. Just show your hand, and you're ready to control the volume! Press 'q' to exit.

## 👤 Admin & Developer

**Hari-1718**
*   GitHub: [@Hari-1718](https://github.com/Hari-1718)

---
<div align="center">
  <i>Built with ❤️ by Hari</i>
</div>