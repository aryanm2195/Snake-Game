# Snake-Game
An AI-powered Snake game controlled by real-time hand gestures using Python, OpenCV, and MediaPipe. Features a custom dark-mode UI with a picture-in-picture camera feed, efficient landmark detection for directional input, and a hybrid control system allowing seamless switching between gestures and keyboard inputs.

🐍 Gesture-Controlled Snake Game
A modern, AI-powered twist on the classic arcade Snake game. This project uses Computer Vision (OpenCV & MediaPipe) to track hand gestures in real-time, allowing players to control the snake simply by pointing their finger.

(Note: Replace this text with a screenshot of your game running!)

🌟 Features
Hand Gesture Control: Navigate the snake by pointing your index finger Up, Down, Left, or Right.

Real-time Tracking: Uses MediaPipe to detect hand landmarks and calculate direction relative to the wrist.

Dual Input System: Seamlessly switch between Hand Gestures and Keyboard (Arrow Keys) for accessibility.

Advanced Gameplay:

Wall Wrapping: The snake passes through walls and emerges on the other side.

Bonus System: Random timed "Gold Food" appears for extra points.

Modern UI/UX:

Soothing "Midnight Blue" dark mode aesthetic.

Dedicated sidebar with live "Picture-in-Picture" camera feed.

Clean, centered score display and game-over screens.

🛠️ Tech Stack
Language: Python 3.11

Game Engine: Pygame

Computer Vision: OpenCV (cv2), MediaPipe

Math: NumPy

🎮 How to Play
The game compares the position of your Index Finger Tip relative to your Wrist.

UP: Point your finger straight up.

DOWN: Point your finger down (or tilt hand down).

LEFT/RIGHT: Move your hand to the left or right side of the frame.

Note: The camera feed is mirrored, so moving your hand right moves the snake right.
