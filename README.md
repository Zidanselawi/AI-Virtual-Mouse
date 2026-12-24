# AI Virtual Mouse — Hand Gesture-Based Computer Interaction

A real-time computer vision application that enables touch-free mouse control using hand gestures captured through a webcam. The system combines **MediaPipe hand tracking**, **OpenCV**, and **AutoPy** to translate finger movements into mouse pointer movement and click actions.

## Features

- Real-time hand landmark detection and tracking.
- Index-finger movement for mouse pointer control.
- Index and middle finger gestures for click interaction.
- Distance-based click detection using fingertip positions.
- Camera-to-screen coordinate mapping.
- Pointer smoothing for more stable movement.
- Hand landmark and interaction-area visualization.
- Real-time FPS display.

## Technology Stack

- Python
- OpenCV
- MediaPipe
- NumPy
- AutoPy

## Project Structure

```text
AI-Virtual-Mouse/
├── AiVirtualMouseProject.py
├── HandTrackingModule.py
├── requirements.txt
└── .gitignore
```

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Zidanselawi/AI-Virtual-Mouse.git
   cd AI-Virtual-Mouse
   ```

2. Create and activate a virtual environment:

   **Windows (PowerShell):**

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

   **macOS / Linux:**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

4. Make sure your webcam is connected and allow the application to access it. The application also requires permission to control the system mouse.

## Usage

Start the virtual mouse application:

```bash
python AiVirtualMouseProject.py
```

Keep your hand visible within the webcam frame and use the gestures below to interact with the pointer.

## Gesture Controls

| Hand Gesture | Action |
|---|---|
| Index finger raised while middle finger is down | Move the mouse pointer |
| Index and middle fingers raised | Enter clicking mode |
| Bring the index and middle fingertips close together | Perform a mouse click |

## Project Components

### AiVirtualMouseProject.py

Main application responsible for:

- Capturing webcam frames.
- Reading hand landmarks and finger states.
- Mapping index-finger coordinates to screen coordinates.
- Applying pointer smoothing.
- Detecting click gestures and sending mouse actions through AutoPy.
- Displaying the camera feed and FPS.

### HandTrackingModule.py

Reusable hand-tracking module built with MediaPipe and OpenCV. The `handDetector` class provides methods for:

- Detecting and drawing hand landmarks with `findHands()`.
- Extracting landmark positions and hand bounding boxes with `findPosition()`.
- Identifying raised fingers with `fingersUp()`.
- Measuring the distance between landmarks with `findDistance()`.

The module also includes a webcam-based hand-tracking demonstration.

## How It Works

1. OpenCV captures frames from the webcam.
2. MediaPipe processes each frame and detects hand landmarks.
3. Finger positions are analyzed to determine the active gesture.
4. The index fingertip position is mapped from the camera interaction area to screen coordinates.
5. Smoothing is applied to pointer movement.
6. AutoPy sends the corresponding mouse movement or click action to the operating system.

## Author

**Zidan Selawi**

GitHub: [@Zidanselawi](https://github.com/Zidanselawi)
