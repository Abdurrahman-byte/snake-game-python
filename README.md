Snake Game (Tkinter)

A classic Snake Game built with Python and Tkinter. Control the snake, collect food, grow longer, and try to achieve the highest score without colliding with the walls or yourself.



📌 Overview

This project is a fully playable desktop implementation of the classic Snake Game.

The game uses Python's Tkinter library for graphics and user interaction while implementing object-oriented programming principles to manage the snake and food entities.

Players control the snake using the arrow keys, collect food to increase their score, and avoid collisions that end the game.



Features

* 🐍 Playable Snake Game
* 🍎 Random food spawning
* 📈 Real-time score tracking
* 🎮 Keyboard controls
* 🔄 Continuous game loop
* 🚧 Wall collision detection
* 💥 Self-collision detection
* 📺 Game Over screen
* 🧱 Object-Oriented Design (OOP)
* 🖼️ Graphical interface using Tkinter



Technologies Used

* Python 3
* Tkinter
* Object-Oriented Programming (OOP)
* Random Module



How to Run

1. Clone the repository

```bash id="snake1"
git clone https://github.com/Abdurrahman-byte/snake-game-python.git
```

2. Navigate into the project folder

```bash id="snake2"
cd snake-game-python
```

3. Run the game

```bash id="snake3"
python main.py
```

---

Controls

| Key            | Action     |
| -------------- | ---------- |
| ⬅️ Left Arrow  | Move Left  |
| ➡️ Right Arrow | Move Right |
| ⬆️ Up Arrow    | Move Up    |
| ⬇️ Down Arrow  | Move Down  |



Gameplay

1. Start the game.
2. Control the snake using the arrow keys.
3. Eat food to grow longer.
4. Each food collected increases your score.
5. Avoid:

   * Running into walls
   * Running into your own body
6. Survive as long as possible and achieve the highest score.



Project Structure

```text id="snake4"
snake-game-python/
│
├── main.py
└── README.md
```



Concepts Practiced

This project helped reinforce:

* Object-Oriented Programming
* Classes and Objects
* GUI development with Tkinter
* Canvas drawing
* Event-driven programming
* Keyboard event handling
* Collision detection
* Animation loops
* Coordinate systems
* Game state management



Project Architecture

Snake Class

Responsible for:

* Creating the snake
* Tracking body segments
* Managing movement
* Growing when food is collected

Food Class

Responsible for:

* Random food placement
* Generating food locations
* Rendering food on the canvas

Game Functions

* Movement handling
* Direction changes
* Collision detection
* Score tracking
* Game over logic



Game Configuration

```python id="snake5"
GAME_WIDTH = 700
GAME_HEIGHT = 700
SPEED = 300
SPACE_SIZE = 50
BODY_PARTS = 3
```

These settings control:

* Window size
* Game speed
* Snake size
* Grid spacing



Scoring System

* 🍎 Each food item collected increases the score by **1**
* 📈 Score is displayed in real time
* 🎯 Goal: achieve the highest score possible



Game Over Conditions

The game ends when:

Wall Collision

The snake touches any boundary of the game window.

Self Collision

The snake's head collides with its own body.

When the game ends, a **GAME OVER** message is displayed.



Future Improvements

* 🏅 High score tracking with JSON
* 💾 Save and load game statistics
* ⏸️ Pause and Resume functionality
* 🎵 Sound effects
* 🎨 Multiple themes
* ⚡ Difficulty levels
* 🏆 Leaderboard system
* 🍏 Different food types
* 🎮 Main menu screen
* 🔄 Restart button
* 🤖 AI-controlled snake



Known Limitations

* No high score persistence
* No pause feature
* Single difficulty level
* No sound effects
* No restart button after game over



Author

Abdurrahman

Python Developer | Aspiring AI/ML Engineer



Project Goal

This project was built to practice game development concepts in Python, including object-oriented programming, animation loops, collision detection, event handling, and graphical user interface development using Tkinter.

It represents one of my most advanced Python projects and demonstrates the ability to combine multiple programming concepts into a complete interactive application.
