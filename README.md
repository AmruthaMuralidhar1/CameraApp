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
   ```
3. Place your reference photo at best_photos/1.png.

## Usage
Run the script from your terminal:
```Bash
python main.py
```
Follow the interactive terminal prompts to enable or disable features, and use the following keyboard controls while the camera feed is open:

0-4: Switch color filters (Normal, Grayscale, Sepia, Warm, Cool)
a: Toggle sunglasses accessory
b: Cycle background modes
s: Take a snapshot and save to the output directory
q: Quit the application

License
All Rights Reserved © Amrutha Muralidhar
