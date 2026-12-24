# Graph Traversal — C++

A 3D pathfinding solver implemented in C++ for EECS 281 (Data Structures & Algorithms) at the University of Michigan.

## Overview

Given a multi-room castle represented as a 3D grid `(room, row, col)`, the solver searches from the start tile (`S`) to the Countess (`C`) using either depth-first search (stack) or breadth-first search (queue). Traversal avoids walls (`#`) and hazards (`!`), and supports warp tiles (`0`–`9`) that port to the corresponding room at the same `(row, col)` coordinates when that destination is valid. 

## CLI Options & Modes

One of `--stack` or `--queue` is required (specifying both or neither exits with an error).

| Flag | Short | Description |
| --- | --- | --- |
| `--stack` | `-s` | DFS traversal using a stack |
| `--queue` | `-q` | BFS traversal using a queue |
| `--output M\|L` | `-o` | Output format: `M` (default) for map overlay, `L` for coordinate list |
| `--help` | `-h` | Prints usage information and exits |

Path reconstruction records moves on the preceding tile using `n`, `s`, `e`, `w` for cardinal steps and `p` for warp ports.

## Build & Usage

Build with your `Makefile` (C++17), then pipe an input file into `stdin`:

./superMarco --queue --output M < example-M.txt
./superMarco -s -o L < example-L.txt

## Examples

| Input | Queue (`-q`) Output | Stack (`-s`) Output | Notes |
| --- | --- | --- | --- |
| `example-M.txt` | `example-qm-out.txt` | `example-sm-out.txt` | Grid-based input; also shows a warp (`p`) in BFS output |
| `example-L.txt` | `example-ql-out.txt` | `example-sl-out.txt` | Coordinate-list input |

<details>
<summary>Map mode input (<code>example-M.txt</code>) &amp; BFS map output (<code>example-qm-out.txt</code>)</summary>

```text
M
2
4
//sample M mode input file with two 4x4 rooms
//castle room 0
.C..
....
...S
#.1#
//castle room 1
....
#...
.!..
#...
