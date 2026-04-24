# FaceFollower: Head-Controlled Car Game

FaceFollower is a fullscreen arcade driving game built with Python, Pygame, OpenCV, and MediaPipe FaceMesh.  
Instead of using a keyboard or mouse to steer, the player controls the car with head and face movement in front of a webcam.

The game starts with a simple menu where the player enters a name, then launches into a road-driving challenge where the goal is to avoid obstacles and zombies, survive as long as possible, and earn the highest score.

A small heads-up: this is not your usual racing game. It looks simple at first, but once the road speeds up, the zombies appear, and the health drops, it gets intense quickly.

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

