# FaceFollower: Head-Controlled Car Game

FaceFollower is a fullscreen arcade driving game built with Python, Pygame, OpenCV, and MediaPipe FaceMesh.  
Instead of using a keyboard or mouse to steer, the player controls the car with head and face movement in front of a webcam.

The game starts with a simple menu where the player enters a name, then launches into a road‑driving challenge where the goal is to avoid obstacles and zombies, survive as long as possible, and earn the highest score.

A small heads‑up: this is not your usual racing game. It looks simple at first, but once the road speeds up, the zombies appear, and the health drops, it gets intense quickly.

---

## Features

- **Head/face-controlled gameplay** using webcam input  
- **Fullscreen game window** with smooth scaling from a virtual game surface  
- **Name entry menu** before starting the game  
- **Clickable leaderboard entries** to autofill player names  
- **Scrolling road background** for an arcade-style driving experience  
- **Dynamic difficulty progression** as the score increases  
- **Obstacle avoidance** with rocks and moving hazards  
- **Zombie enemies** that appear later in the game  
- **Health system** with heart indicators  
- **Temporary invincibility** after taking damage  
- **Pause and replay support**  
- **Game over screen**  
- **Persistent leaderboard** saved to `leaderboard.txt`  
- **Day, dusk, and night road transitions** based on score  

---

## Tech Stack

- **Python**  
- **Pygame**  
- **OpenCV**  
- **MediaPipe FaceMesh**  
- **Webcam-based computer vision**

---

## Requirements

Make sure you have the following installed:

- Python 3.x  
- `pygame`  
- `opencv-python`  
- `mediapipe`  

Install dependencies:

```bash
pip install pygame opencv-python mediapipe
```

---

## Project Structure

The game expects several image assets to be available in the same directory as the script.

### Main Script
- `FaceFollower.py`

### Required Assets
- `Road_pixel2.png`  
- `Road_pixel3.png`  
- `Road_pixel4.png`  
- `Car_pixel3.png`  
- `Rock2.png`  
- `BrownRock.png`  
- `heart.png`  
- `ZombieFrame1.png`  
- `ZombieFrame2.png`  
- `ZombieFrame3.png`  
- `ZombieFrame4.png`  
- `DamagedCar.png`  
- `GameOver.png`  
- `Background.png`  
- `Auriga.png`  
- `Beheshti.png`

### Data File
- `leaderboard.txt`

---

## How to Run

1. Clone the repository or download the project files.  
2. Place all required assets in the same folder as `FaceFollower.py`.  
3. Install the dependencies.  
4. Run the game:

```bash
python FaceFollower.py
```

5. Allow webcam access when prompted.

---

## Controls

### Menu
- Type your name using the keyboard  
- **Backspace** removes the last character  
- **Enter** starts the game  
- **Mouse click** on leaderboard names fills the name field  
- **Esc** exits the menu  

### In‑Game
- Move your head in front of the webcam to steer the car  
- **Esc** pauses or exits depending on the current state  
- **R** to replay after game over  

---

## Gameplay

In FaceFollower, the player drives a car along a scrolling road while avoiding obstacles and zombies.

### Core Mechanics
- Head‑tracking steering  
- Continuously scrolling road  
- Obstacles and zombies appear as the game progresses  
- Score increases the longer you survive  
- Game difficulty rises over time  
- Day → dusk → night transitions  
- Heart‑based health system  

---

## Leaderboard

The game saves the best score for each player name in `leaderboard.txt`.

### Behavior
- Only the highest score per player is stored  
- Leaderboard entries are sorted by score  
- Top entries appear in the menu  
- Clicking an entry autofills the name field  

---

## How It Works

The game uses a logical virtual screen and scales it to fullscreen while preserving aspect ratio.

### Main Flow
1. Show menu  
2. Player enters name  
3. Start gameplay  
4. Track head movement  
5. Handle obstacles, score, collisions, and health  
6. Save score on game over  
7. Return to menu or replay  

---

## Notes

- A working webcam is required  
- Designed for fullscreen mode  
- All image assets must be in the project directory  
- Good lighting improves face tracking stability  

---

## Troubleshooting

### Webcam Not Detected
- Ensure your webcam is connected  
- Close other applications using the camera  
- Grant camera permissions  

### Missing Assets
- Check that all image files are in the same directory as the script  

### Unstable Face Tracking
Try:
- Better lighting  
- Sitting directly in front of the camera  
- Keeping your face centered  

---

## Future Improvements

- Add sound effects and background music  
- Better collision feedback and visual effects  
- Difficulty modes  
- Enhanced leaderboard UI  
- Camera calibration options  
- Additional car skins or themes  

---
