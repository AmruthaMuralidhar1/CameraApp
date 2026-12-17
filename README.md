# Clicksy

Clicksy is a smart photography assistant built with Python, OpenCV, and MediaPipe that helps users recreate the framing, pose, lighting, and style of a reference photograph in real time.

## Features

- **Ghost Overlay:** Blend a reference image over the live camera feed for precise alignment.
- **Pose and Gaze Guidance:** Real-time directional prompts for head position and eye direction based on the reference photo.
- **Lighting Analysis:** Automated comparison of ambient brightness against the reference image.
- **Virtual Backgrounds:** MediaPipe-powered background replacement modes.
- **Live Filters and Accessories:** Instant color grading and toggleable facial accessories.
- **Smart Snapshots:** Save captured frames with optional AI lighting enhancement.

## Requirements

- Python 3.8+
- OpenCV (`opencv-python`)
- MediaPipe (`mediapipe`)
- NumPy (`numpy`)

## Installation

1. Clone the repository and navigate to the project directory.
2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
