# Graph Traversal — C++

A 3D pathfinding solver implemented in C++ for EECS 281 (Data Structures & Algorithms) at the University of Michigan[cite: 3, 4, 6].

## Overview

Given a multi-room castle represented as a 3D grid `(room, row, col)`, the solver searches from the start tile (`S`) to the Countess (`C`) using either depth-first search (stack) or breadth-first search (queue)[cite: 1, 4, 6]. Traversal avoids walls (`#`) and hazards (`!`), and supports warp tiles (`0`–`9`) that port to the matching room index at the same `(row, col)` coordinates when that destination is valid and unvisited[cite: 1, 4, 6].

## CLI Options & Modes

One of `--stack` or `--queue` is required (specifying both or neither exits with an error).

| Flag | Short | Description |
| --- | --- | --- |
| `--stack` | `-s` | DFS traversal using a stack (back of a `std::deque`)[cite: 3, 4] |
| `--queue` | `-q` | BFS traversal using a queue (front of a `std::deque`)[cite: 3, 4] |
| `--output M\|L` | `-o` | Output format: `M` (default) for map overlay, `L` for coordinate list[cite: 3, 6] |
| `--help` | `-h` | Prints usage information and exits[cite: 3] |

Path reconstruction records moves on the preceding tile using `n`, `s`, `e`, `w` for cardinal steps and `p` for warp ports.

## Build & Usage

Build with your `Makefile` (C++17), then pipe an input file into `stdin`[cite: 3, 6]:

```bash
./superMarco --queue --output M < example-M.txt
./superMarco -s -o L < example-L.txt
