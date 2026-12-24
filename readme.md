# Graph Traversal — C++

A graph pathfinding solver implemented in C++, made in EECS 281 (Data Structures & Algorithms) at the University of Michigan. 

## Overview

Given a multi-room castle map, finds a valid path from the start (S) to the Countess (C) while navigating walls, hazards, and warp tiles between rooms.

The castle is represented as a 3D grid (room, row, column) and supports both depth-first and breadth-first search depending on the selected mode.

Warp tiles (0–9) allow transitions between rooms whilst preserving room-relative position.

## Modes

| Flag             | Mode        | Description                           |
| ---------------- | ----------- | ------------------------------------- |
| `--stack` / `-s` | DFS         | Depth-first traversal using a stack   |
| `--queue` / `-q` | BFS         | Breadth-first traversal using a queue |
| `--output M`     | Map Output  | Prints castle with path overlay with letters representing cardinal directions      |
| `--output L`     | List Output | Prints path as coordinate list of coordinates in format (room, row, col, direction)        |

## Usage

```
./superMarco [--stack|--queue] [--output M|L] [input_file.txt]
```

Input is read from `stdin` in one of two modes:

- **Map mode (M):** grid-based room layouts  
- **List mode (L):** coordinate-based tile definitions

See `example-L.txt` or `example-M.txt` for input file formatting. 

## Files

| File         | Description                               |
| ------------ | ----------------------------------------- |
| `main.cpp`   | Argument parsing and program entry        |
| `Runner.cpp` | Input handling and output formatting      |
| `Router.cpp` | BFS/DFS traversal and path reconstruction |
| `Castle.cpp` | Castle grid representation                |
| `Tile.cpp`   | Tile metadata and path tracking           |
| `example-L.txt`   | Coordinate list example input file    |
| `example-M.txt`   | Map example input file          |


## Tools

- **Language:** C++17
- **Build:** Makefile
- **IDE:** VS Code
