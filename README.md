# Sudoku CSP Solver

A Python-based Sudoku solver built as an AI assignment, implementing classical Constraint Satisfaction Problem (CSP) techniques.

## Techniques Used

- **Forward Checking** — Naked Single & Hidden Single inference rules
- **AC-3 (Arc Consistency)** — Global domain pruning across all peer-cell pairs
- **MRV Heuristic** — Minimum Remaining Values for fail-first variable selection
- **Backtracking Search** — Recursive search with deep-copy undo on failure

## Files

| File | Description |
|------|-------------|
| `solver.py` | Main solver implementation |
| `easy.txt` | Easy difficulty puzzle |
| `medium.txt` | Medium difficulty puzzle |
| `hard.txt` | Hard difficulty puzzle |
| `veryhard.txt` | Very hard difficulty puzzle |

## How to Run

```bash
python solver.py
