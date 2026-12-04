# Four-Sided Domino Puzzle: DFS vs. A* Search

## Project Overview

This project investigates the effectiveness of uninformed and informed search algorithms in solving four-sided domino puzzles. The objective is to arrange tiles within an N × N grid so that all adjacent tile edges have matching numerical values without rotating the tiles.

The project compares Depth-First Search (DFS) and A* Search across multiple puzzle sizes to evaluate search efficiency, scalability, and success rates.

## Technologies Used

- Python
- Jupyter Notebook
- Object-Oriented Programming
- Heap-Based Priority Queues
- Heuristic Search
- Python Standard Library

## Key Features

- Random generation of solvable domino puzzles
- Support for 2 × 2, 3 × 3, and 4 × 4 grids
- Implementation of Depth-First Search with cycle detection
- Implementation of A* Search with heuristic-based prioritization
- Edge-mismatch heuristic for guiding informed search
- Reproducible experiments using fixed random seeds
- Comparative algorithm performance analysis

## Methodology

Two search algorithms were evaluated:

**Depth-First Search (DFS):** An uninformed search algorithm that explores branches of the search space before backtracking.

**A* Search:** An informed search algorithm that prioritizes states using the number of swaps performed and the number of mismatched adjacent tile edges.

Each algorithm was tested on 10 identical initial puzzle configurations per grid size, resulting in 60 total algorithm trials.

## Experimental Results

| Grid Size | DFS Success Rate | A* Success Rate | DFS Avg. States | A* Avg. States |
|---|---:|---:|---:|---:|
| 2 × 2 | 100% | 100% | 13.2 | 4.2 |
| 3 × 3 | 10% | 100% | 29,742.4 | 161.8 |
| 4 × 4 | 0% | 0% | 5,000 | 5,000 |

## Key Findings

- A* Search explored approximately 99.46% fewer states than DFS on average for 3 × 3 puzzles.
- A* achieved a 100% success rate on 3 × 3 puzzles, compared with 10% for DFS.
- Both algorithms successfully solved every 2 × 2 puzzle.
- Neither algorithm solved the 4 × 4 puzzles within the configured expansion budget.

These results demonstrate the practical advantages of heuristic-guided search while highlighting the computational challenges associated with rapidly growing search spaces.

## Limitations and Future Improvements

- Develop stronger, admissible heuristic functions.
- Explore alternative search algorithms.
- Investigate memory-efficient search strategies.
- Evaluate performance under different computational budgets.
- Visualize algorithm performance and scalability.

## How to Run

1. Clone or download this repository.
2. Open `domino_search_comparison.ipynb` in Jupyter Notebook or Google Colab.
3. Run the notebook cells sequentially to generate puzzles, execute the algorithms, and reproduce the experiments.

The implementation uses Python's standard library without additional third-party Python dependencies.

## Academic Context

This project was completed as part of academic coursework in artificial intelligence. The provided starter code establishes the puzzle environment, while the search implementations and experimental analysis demonstrate the application and evaluation of AI search techniques.
