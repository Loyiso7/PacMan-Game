# Pac-Man Game 🎮

A classic **Pac-Man** clone built with **Java Swing**. Navigate the maze, collect pellets, avoid ghosts, and try to get the highest score!

![Java](https://img.shields.io/badge/Java-17+-orange?logo=openjdk)
![Maven](https://img.shields.io/badge/Maven-Project-blue?logo=apachemaven)
![License](https://img.shields.io/badge/License-MIT-green)

---

## Features

- Classic Pac-Man gameplay
- Maze with walls and collectible pellets
- Four coloured ghosts (Red, Blue, Pink, Orange)
- Score tracking and lives system
- Game Over and restart functionality
- Smooth movement with arrow keys
- Custom sprite images for Pac-Man and ghosts

---

## Controls

| Key        | Action              |
|------------|---------------------|
| ↑ Arrow    | Move Up             |
| ↓ Arrow    | Move Down           |
| ← Arrow    | Move Left           |
| → Arrow    | Move Right          |
| Any Key    | Restart after Game Over |

---

## Tech Stack

- **Language:** Java
- **GUI:** Java Swing (`JFrame`, `JPanel`, `Timer`, `KeyListener`)
- **Build Tool:** Maven
- **Graphics:** Custom PNG sprites

---

## Project Structure

```
PacMan/
├── pom.xml
├── README.md
├── .gitignore
└── src/
    └── main/
        ├── java/com/mycompany/pacman/
        │   ├── PacMan.java      # Main entry point
        │   └── app.java         # Game logic, rendering & controls
        └── resources/
            ├── wall.png
            ├── pacmanUp.png
            ├── pacmanDown.png
            ├── pacmanLeft.png
            ├── pacmanRight.png
            ├── redGhost.png
            ├── blueGhost.png
            ├── pinkGhost.png
            ├── orangeGhost.png
            └── ...
```

---

## How to Run

### Prerequisites
- Java 17 or higher
- Maven (optional but recommended)

### Option 1: Using Maven
```bash
# Compile and run
mvn clean compile exec:java
```

### Option 2: Without Maven
```bash
# Compile
javac -d out src/main/java/com/mycompany/pacman/*.java

# Copy resources
cp -r src/main/resources/* out/

# Run
java -cp out com.mycompany.pacman.PacMan
```

---

## How to Play

1. Use the **arrow keys** to move Pac-Man around the maze.
2. Collect all the small white pellets to increase your score.
3. Avoid the ghosts! Touching a ghost costs you one life.
4. You start with **3 lives**.
5. When all pellets are collected, the level resets.
6. After Game Over, press **any key** to restart.

---

## Future Improvements

- Power pellets that make ghosts vulnerable
- Sound effects and background music
- Higher difficulty / faster ghosts
- Multiple levels
- High score saving

---

## Author

**Loyis**  
Created as a personal project to practice Java Swing, game loops, collision detection, and object-oriented design.

---

## License

This project is open source and available under the [MIT License](LICENSE).
