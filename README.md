<div align="center">
👻 Pac-Ghost

A Pac-Man-inspired arcade game — except you play as the ghost.

Show Image
Show Image
Show Image

<img src="images/logo/logo1.png" alt="Pac-Ghost title screen" width="500"/>
</div>

Table of Contents


About
Features
Controls
Tech Stack
Getting Started
Project Structure
How It Works
Roadmap
Author



About

Pac-Ghost reimagines the classic Pac-Man maze-chase formula from the other side of the chase. It features a full tile-based maze, animated sprites, a countdown-start sequence, and an energy/lives system that tracks how the player is doing in real time.

This project was built to practice core game-development concepts: 2D collision detection, tile-based map rendering, sprite animation, and real-time game-state management.

Features


🎮 Custom tile-based maze rendered from a 2D board array, with curved corner walls instead of just straight lines
🧭 Smooth directional movement with corner-turn detection, so a turn can be queued up before reaching an intersection
🍬 Dot collection with collision detection that removes dots and increases energy on contact
🔋 Energy system that depletes over time and doubles as a lives counter
🔁 Screen wraparound — exit one side of the maze, re-enter the other
⏱️ Animated countdown-to-start sequence and animated title screen
🧩 Multiple board layouts defined in Boards.py, easy to extend


Controls

KeyAction↑ ↓ ← →Move up / down / left / rightSpaceStart the game from the title screen

Tech Stack


Python 3
Pygame — rendering, input handling, sprite/image management


Getting Started

Prerequisites


Python 3.9+
Pygame


bashpip install pygame

Run the game

Clone the repo and run the game from the project root (image paths are loaded relative to the root):

bashgit clone https://github.com/Danielley1000/PacGhost.git
cd PacGhost
python pac/Pac_Ghost.py

Project Structure

PacGhost/
├── pac/
│   ├── Pac_Ghost.py     # Main game loop: rendering, input, movement, collision
│   └── Boards.py        # Maze layouts (2D tile arrays)
├── images/
│   ├── logo/            # Animated title-screen frames
│   ├── playerImages/    # Player sprite frames (per direction/animation)
│   └── countDownNums/   # Countdown overlay graphics
└── PacmanOne/           # Early sprite assets from an earlier prototype

How It Works

The maze is stored as a 2D array of integers (Boards.py), where each number maps to a tile type — empty space, a dot, or a specific wall-segment shape (straight edge or one of four curved corners). Pac_Ghost.py reads that array every frame and draws the corresponding shape at each tile position, so the whole maze is procedurally rendered rather than using pre-made maze images.

Movement uses a "requested direction vs. current direction" pattern: the game checks which turns are legal at the player's current position (checkPos) before committing to a new direction, which is what lets Pac-Ghost round corners smoothly instead of getting stuck on the grid.

Roadmap


 Add enemies/chasers for the ghost to avoid or interact with
 Add sound effects and background music
 Add a score display and win condition (all dots collected)
 Support switching between the multiple board layouts in Boards.py
 Package a requirements.txt



<div align="center">
Author

Danielle Yosifovich

</div>
