# Graph Traversal — C++

A 3D pathfinding solver implemented in C++ for EECS 281 (Data Structures & Algorithms) at the University of Michigan.

## Overview

Given a multi-room castle represented as a 3D grid `(room, row, col)`, the solver searches from the start tile (`S`) to the Countess (`C`) using either depth-first search or breadth-first search. Traversal avoids walls (`#`) and hazards (`!`), and supports warp tiles (`0`–`9`) that teleport to the corresponding room at the same `(row, col)` coordinates. 

## Modes

One of `--stack` or `--queue` is required (specifying both or neither exits with an error).

| Flag | Short | Description |
| --- | --- | --- |
| `--stack` | `-s` | DFS traversal using a stack |
| `--queue` | `-q` | BFS traversal using a queue |
| `--output M\|L` | `-o` | Output format: `M` (default) for map overlay, `L` for coordinate list |
| `--help` | `-h` | Prints usage information and exits |

Path reconstruction records moves on the preceding tile using `n`, `s`, `e`, `w` for cardinal direction steps and `p` for a used warp tile.

## Build & Usage

Build with the `Makefile` (C++17), then pipe an input file into `stdin`:

```bash
make
./superMarco --queue --output M < example-M.txt
./superMarco -s -o L < example-L.txt
```

## Files

| File | Description |
| --- | --- |
| `main.cpp` | `getopt_long` flag parsing, validation, and `Runner` invocation |
| `Runner.h` / `Runner.cpp` | Input parsing (`M`/`L`), orchestration, and map/list output formatting |
| `Router.h` / `Router.cpp` | BFS/DFS search with per-search discovery IDs, warp handling, and path reconstruction |
| `Castle.h` / `Castle.cpp` | 3D `Tile` grid, bounds/validity checks, warp detection, and start/goal coordinates |
| `Tile.h` / `Tile.cpp` | Tile type, discovery ID, predecessor coordinates, and move character |
| `example-M.txt` / `example-L.txt` | Sample map and coordinate-list inputs |
| `example-qm-out.txt` / `example-sm-out.txt` | Sample BFS and DFS map outputs |
| `example-ql-out.txt` / `example-sl-out.txt` | Sample BFS and DFS list outputs |

## Examples

| Input | Type | Queue Output | Stack Output |
| --- | --- | --- | --- |
| [`example-M.txt`](example-M.txt) | Grid-based input | [`example-qm-out.txt`](example-qm-out.txt) | [`example-sm-out.txt`](example-sm-out.txt) |
| [`example-L.txt`](example-L.txt) | Coordinate-list input | [`example-ql-out.txt`](example-ql-out.txt) | [`example-sl-out.txt`](example-sl-out.txt) |
