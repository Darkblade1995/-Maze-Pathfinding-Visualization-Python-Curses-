# 🧩 Maze Pathfinding Visualization (Python + Curses)

**Author:** Luis Fernando Agamez Atehortua  
**Role:** Software Engineer  

---

## 🧠 Description

This project is a **terminal-based maze solver** written in Python that visually demonstrates **Breadth-First Search (BFS)** pathfinding in real time using the `curses` library.

The program finds the shortest path from a **start point (`O`)** to a **goal (`X`)** inside a maze, animating each exploration step directly in the terminal.

It is designed as an **educational and visual tool** to understand how pathfinding algorithms work internally.

---

## 🎯 Features

- Real-time maze rendering in the terminal
- Breadth-First Search (BFS) algorithm
- Step-by-step path exploration animation
- Color-coded visualization:
  - Blue → Maze structure
  - Red → Current explored path
- Automatic detection of start and end points

---

## 🗺 Maze Legend

| Symbol | Meaning |
|------|--------|
| `#` | Wall (not walkable) |
| ` ` | Free space |
| `O` | Start position |
| `X` | Goal / Exit |

---

## ⚙️ How It Works

1. The maze is represented as a 2D list.
2. The algorithm:
   - Locates the start position (`O`)
   - Explores neighboring cells using BFS
   - Avoids walls and already visited cells
3. Each step is rendered in the terminal with a small delay to visualize the process.
4. Once `X` is reached, the final path is displayed.

---

## 🧩 Algorithm Used

- **Breadth-First Search (BFS)**
- Guarantees the **shortest path** in an unweighted grid
- Uses:
  - `queue.Queue` for traversal
  - `set` for visited nodes

---

## ▶️ How to Run

### Requirements
- Python 3.8+
- Works best on **Linux / macOS terminals**
- On Windows, use:
  - Windows Terminal
  - WSL (recommended)

### Run
```bash
python maze_solver.py
Use Ctrl + C to exit if needed.

⚠️ Notes
The curses library may not work properly in some IDE consoles.

For Windows users, WSL provides the best experience.

Terminal window size should be large enough to render the maze.

🚀 Possible Improvements
Diagonal movement

Different maze sizes

DFS / A* comparison

User-controlled maze input

Speed control for animation

📜 License
Free to use, modify, and distribute for educational purposes.

A clean and visual way to understand pathfinding algorithms from the inside out.