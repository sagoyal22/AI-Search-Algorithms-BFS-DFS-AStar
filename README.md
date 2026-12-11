# AI Search Algorithms — A* Sliding Puzzle

A Python implementation of **A* graph search** for a 3 × 3 sliding puzzle with seven numbered tiles and two indistinguishable blanks. The project demonstrates heuristic search, priority queues, state-space modeling, duplicate-state handling, and optimal path reconstruction.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white) ![Algorithm](https://img.shields.io/badge/Algorithm-A%2A-087E8B) ![Dependencies](https://img.shields.io/badge/Dependencies-Standard%20library-56667A)

> Scope: despite the repository name, the checked-in solver implements A*, not standalone BFS or DFS. BFS and DFS are discussed below for comparison. The independent verification described here does not add either algorithm to the application.

## Puzzle and verified example

A state is a row-major list of nine integers, containing each tile 1–7 once and two zeros. A legal move swaps a numbered tile with an orthogonally adjacent blank; each move costs one.

The example in [game.py](game.py) starts at `[2,5,1,4,0,6,7,0,3]` and targets `[1,2,3,4,5,6,7,0,0]`.

![Reproduced optimal solution, showing all thirteen boards](docs/solution-path.svg)

| Metric | Independently reproduced result |
| --- | ---: |
| Initial Manhattan distance | 6 |
| Initial legal successors | 5 |
| Optimal solution length | 12 moves |
| Maximum priority queue length | 262 |
| Unique states settled, including goal | 141 |
| Heap entries pushed, including start | 442 |
| Heap entries popped, including duplicates | 181 |

These figures were obtained by independently reproducing the source algorithm, including its lexicographic heap tie-breaking, and checking the distance against an exhaustive BFS from the default goal. They are not runtime benchmarks or claims that the Python program itself was executed during documentation.

## Architecture

```mermaid
flowchart TD
    A["Initial state and goal"] --> B["Calculate Manhattan distance"]
    B --> C["Push initial entry into min-heap"]
    C --> D{"Frontier empty?"}
    D -->|Yes| X["Stop: no solution found"]
    D -->|No| E["Pop lowest f = g + h"]
    E --> F{"Already visited?"}
    F -->|Yes| D
    F -->|No| G["Settle state and record parent"]
    G --> H{"Goal reached?"}
    H -->|Yes| I["Follow parent indices"]
    I --> J["Print path and queue statistics"]
    H -->|No| K["Generate legal successors"]
    K --> L["Skip visited states"]
    L --> M["Compute g + 1 and Manhattan h"]
    M --> C
```

## Algorithms and implementation

### State expansion

`get_succ(state)` scans numbered tiles, calculates legal up/down/left/right neighbors with row and column boundary checks, and creates a copied state for each adjacent blank. Tuple conversion removes duplicates; the final list is sorted lexicographically.

For the included example:

| Successor (row-major) | Manhattan h | Priority f at depth 1 |
| --- | ---: | ---: |
| [2,0,1,4,5,6,7,0,3] | 5 | 6 |
| [2,5,1,0,4,6,7,0,3] | 7 | 8 |
| [2,5,1,4,0,6,0,7,3] | 7 | 8 |
| [2,5,1,4,0,6,7,3,0] | 7 | 8 |
| [2,5,1,4,6,0,7,0,3] | 7 | 8 |

```mermaid
flowchart TD
    S["Start: g=0, h=6, f=6"] --> A["Tile 5 down: f=6"]
    S --> B["Tile 4 right: f=8"]
    S --> C["Tile 7 right: f=8"]
    S --> D["Tile 3 left: f=8"]
    S --> E["Tile 6 left: f=8"]
    classDef chosen fill:#d1fae5,stroke:#087e65,color:#144c3c;
    class A chosen;
```

The first expanded successor is the state reached by sliding tile 5 into the central blank. All other legal initial moves have higher A* priority.

### Manhattan distance

`get_manhattan_distance()` locates each numbered tile in the current and goal boards and converts its linear index into grid coordinates with `divmod(index, 3)`.

```math
h(s)=\sum_{t=1}^{7}\left(|r_t-r_t^*|+|c_t-c_t^*|\right)
```

Blank cells are excluded. Each legal move changes the position of exactly one numbered tile by one grid edge, so the heuristic changes by at most one. It is therefore consistent and admissible for the stated unit-cost puzzle: it cannot overestimate the remaining shortest-path cost.

### Misplaced-position count

`get_count_heuristic()` counts every index at which the current state differs from the goal, **including zeros**. It is used by the diagnostic successor printer, not by the A* solver.

This particular implementation is not admissible. For example, the state `[1,2,3,4,5,6,0,7,0]` is one move from the default goal, but its count heuristic returns 2, because both tile 7 and a blank occupy different positions. Excluding blank cells would yield the conventional admissible misplaced-numbered-tile heuristic.

### A* priority queue and path reconstruction

`solve()` uses Python's `heapq` and prioritizes nodes by:

```math
f(n)=g(n)+h(n)
```

Here, g is the number of moves made and h is the Manhattan estimate. Each heap entry contains `(f, state, (g, h, parent_index))`. Equal priorities are ordered lexicographically by state, then by the remaining tuple fields.

The solver settles a state on its first pop, tracks visited states as tuples in a set, and skips duplicate heap entries. Because Manhattan distance is consistent, this closed-set approach finds a shortest path for valid solvable states. The frontier does not maintain a separate best-g dictionary, so multiple entries for an unsettled state may coexist.

Every settled state is appended to a closed list with its parent index. At the goal, the solver follows these indices backward, reverses the path and prints each board, heuristic and move count, followed by the peak queue length.

## Search strategy comparison

| Strategy | Frontier | Shortest path for unit costs? | Present in source? |
| --- | --- | --- | --- |
| BFS | FIFO queue | Yes | No |
| DFS | LIFO stack | Not guaranteed | No |
| A* | Min-heap ordered by g + h | Yes, with the implemented consistent heuristic | Yes |

BFS explores states in increasing path length. DFS follows a branch before backtracking. A* incorporates an estimate of remaining cost to prioritize promising states, while still accounting for the path already traveled.

## Complexity and search space

With seven distinct numbered tiles and two indistinguishable blanks, there are at most

```math
\frac{9!}{2!}=181{,}440
```

distinct arrangements. Independent exhaustive BFS from the default goal reached all 181,440 arrangements and found a maximum shortest-path distance of 24 moves. This is a verification result for this particular two-blank puzzle, not an assertion about the conventional one-blank 8-puzzle.

Each state has at most eight legal moves: each blank has at most four neighboring tiles. With a fixed nine-cell board, generating successors and calculating a heuristic take bounded work per state or edge. The actual initial state has five legal successors.

For a finite reachable graph with V states and E directed transitions, each state is settled at most once; each expanded outgoing edge can create at most one heap entry. With constant-size board operations, this gives an upper bound of O(V + E log E) time and O(V + E) storage for the implementation, including duplicate frontier entries. Since degree is bounded, E = O(V), yielding O(V log V) time and O(V) storage on this puzzle graph.

In the conventional search-tree perspective, the worst-case number of generated nodes can grow exponentially with solution depth, depending on the branching factor and heuristic quality. A* trades memory for informed exploration; a useful heuristic does not guarantee small searches.

## Implementation map

| Function | Responsibility |
| --- | --- |
| `get_manhattan_distance` | Sum numbered-tile distances to goal |
| `get_count_heuristic` | Count mismatched positions, including blanks |
| `get_succ` | Generate sorted, unique legal neighboring states |
| `print_succ` | Print successors with Manhattan scores |
| `print_count_succ` | Print successors with count scores |
| `solve` | Run A*, reconstruct and print the solution |

## Run locally

Python 3 is required; no third-party packages are needed.

```bash
git clone https://github.com/sagoyal22/AI-Search-Algorithms-BFS-DFS-AStar.git
cd AI-Search-Algorithms-BFS-DFS-AStar
python game.py
```

The built-in example prints both sets of successor heuristic values, the initial Manhattan distance and the A* solution.

To solve a different valid board:

```python
from game import solve

solve([1, 2, 3, 4, 5, 6, 0, 7, 0])
# Expected: one move to the default goal
```

`solve()` prints its result rather than returning a structured path. A custom goal can be supplied as a list with the same valid tile multiset.

## Repository structure

```text
AI-Search-Algorithms-BFS-DFS-AStar/
├── game.py                  Search, heuristic and successor functions
├── docs/
│   └── solution-path.svg    Data-derived board sequence
└── README.md
```

## Limitations and future work

- No separate BFS or DFS solver, automated tests or measured runtime benchmark is checked in.
- The misplaced-position count includes blanks and should not be substituted into A* without correcting it.
- The solver assumes valid input and goal lists; it does not explicitly validate the tile multiset or report an exhausted frontier.
- A best-g map could reduce unnecessary duplicate heap entries.
- Returning structured results would make testing and visualization easier.

## Skills demonstrated

Heuristic search · Graph algorithms · Priority queues · Admissibility and consistency · State-space modeling · Complexity analysis · Python

Developed by [Saniya Goyal](https://github.com/sagoyal22).
