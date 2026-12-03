Face Detection Using OpenCV

Project Description

This is a simple Python project that detects faces in real time using a webcam.

The project uses OpenCV to capture video from the camera and detect faces using a Haar Cascade classifier. When a face is detected, a green rectangle appears around it, and the number of detected faces is displayed on the screen.

Features

* Real-time face detection using a webcam.
* Detects multiple faces.
* Draws a green rectangle around each detected face.
* Displays the number of detected faces.
* Press q to close the camera window.

Requirements

* Python 3
* OpenCV

Installation

First, install OpenCV:

pip install opencv-python

How to Run

1. Download or clone the repository.
2. Open the project folder.
3. Run the Python file:

python face_detection.py

4. Allow access to your webcam.
5. The camera will start detecting faces automatically.

How It Works

The program captures video from the webcam, converts each frame to grayscale, and uses the Haar Cascade classifier to detect faces.

After detecting faces, it draws rectangles around them and displays the total number of detected faces.

Note

Make sure your webcam is connected and working before running the project.
