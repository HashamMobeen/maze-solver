# Maze Solver

A Python desktop app that finds a path through a maze using **BFS, DFS and A*** and compares how they perform. Built for a Data Structures and Algorithms course.

## Features

- Solve mazes with BFS, DFS or A*
- Compare explored nodes and runtime, with a graph
- Generate random mazes or use recursive backtracking
- Edit walls, start and goal with the mouse
- Load and save mazes
- Light and dark mode

## Quick start

```bash
git clone https://github.com/HashamMobeen/maze-solver.git
cd maze-solver
pip install matplotlib
python gui_main.py
```

## Project structure

| File | Purpose |
|---|---|
| `gui_main.py` | Desktop interface (Tkinter) |
| `maze.py` | Maze loading, validation and neighbours |
| `algorithms.py` | BFS, DFS and A* |
| `analysis.py` | Benchmarking and comparison |
| `maze_generator.py` | Maze generation |
| `test_*.txt` | Small, medium and large test mazes |

Movement is limited to four directions: up, down, left and right.
