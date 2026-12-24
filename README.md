# AI Virtual Mouse

A real-time computer vision project that enables touch-free mouse control through hand gestures captured by a webcam.

The system uses MediaPipe hand tracking to detect hand landmarks and interpret finger gestures, while OpenCV processes and displays the camera feed.

## Features

- Real-time hand landmark detection and tracking.
- Index-finger movement to control the mouse pointer.
- Index and middle finger gesture to activate clicking.
- Coordinate mapping between the camera frame and screen dimensions.
- Pointer smoothing for more controlled movement.
- On-screen hand annotations and FPS display.

## Technologies

- Python
- OpenCV
- MediaPipe
- NumPy
- AutoPy

## Project Structure

```text
AI-Virtual-Mouse/
├── AiVirtualMouseProject.py
└── HandTrackingModule.py
```

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Zidanselawi/AI-Virtual-Mouse.git
   cd AI-Virtual-Mouse
   ```

2. (Optional) Create and activate a virtual environment.

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Usage

Run the virtual mouse application:

```bash
python AiVirtualMouseProject.py
```

Allow webcam access when prompted. Keep your hand visible in the camera frame.

### Gesture Controls

| Gesture | Action |
|---|---|
| Index finger raised | Move the mouse pointer |
| Index and middle fingers raised | Enter clicking mode |
| Bring index and middle fingertips close together | Perform a mouse click |

## How It Works

1. OpenCV captures frames from the webcam.
2. MediaPipe detects the hand and extracts its landmarks.
3. Finger positions are interpreted to identify gestures.
4. The index fingertip coordinates are mapped to screen coordinates.
5. Pointer smoothing helps create more stable movement.
6. AutoPy sends mouse movement and click actions to the operating system.

## Author

**Zidan Selawi**

GitHub: [@Zidanselawi](https://github.com/Zidanselawi)
