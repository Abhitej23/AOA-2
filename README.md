# Algorithm Analysis Project 2

## Marine Protected Area Network Design & Wildlife Corridor Design

This project implements computational solutions for two conservation planning problems:

1. **Problem 1**: Marine Protected Area Network Design (Network Flow) - 50 pts
2. **Problem 2**: Wildlife Corridor Design (NP-Complete via Steiner Tree) - 50 pts

## Project Overview

### Problem 1: Marine Protected Area Network Design

**Real Problem:** Design MPA networks to maximize larval connectivity through ocean currents while respecting budget constraints.

**Approach:**
- Reduction to Maximum Flow problem
- Edmonds-Karp algorithm implementation
- Time Complexity: O(VE²)
- Complete polynomial-time solution

**Results:**
- Successfully tested on networks up to 102 vertices and 842 edges
- Experimental validation confirms O(VE²) complexity
- Maximum larval flow optimization achieved

### Problem 2: Wildlife Corridor Design

**Real Problem:** Connect fragmented habitat patches with minimum-cost corridor network.

**Approach:**
- Reduction to Steiner Tree problem (NP-Complete)
- Greedy approximation algorithm with 2(1-1/k) approximation ratio
- NP-completeness proof via reduction from Vertex Cover
- Time Complexity: O(k·(V log V + E))

**Results:**
- Tested on networks up to 200 vertices with 40 terminals
- Practical solutions despite NP-completeness
- Experimental validation of polynomial-time greedy heuristic

## Directory Structure

```
AOA-2/
├── src/                    # C++ source files
│   ├── problem1_maxflow.cpp    # Max-Flow implementation
│   └── problem2_steiner.cpp    # Steiner Tree implementation
├── results/                # Experimental results
│   ├── problem1_data.csv       # Problem 1 timing data
│   ├── problem2_data.csv       # Problem 2 timing data
│   ├── plot_problem1.png       # Problem 1 visualization
│   └── plot_problem2.png       # Problem 2 visualization
├── latex/                  # LaTeX report
│   ├── main.tex               # Main report document
│   └── README.md              # LaTeX compilation guide
├── scripts/                # Analysis scripts
│   └── plot_results.py        # Plotting and visualization
├── Makefile                # Build automation
└── README.md
```

## Quick Start

### Building and Running

```bash
# Build all programs
make all

# Run experiments and generate data
make run

# Generate plots (requires Python 3 with matplotlib, pandas, scipy)
make plot

# Clean build artifacts
make clean
```

### Manual Compilation

```bash
# Compile Problem 1 (Max-Flow)
g++ -std=c++17 -O3 src/problem1_maxflow.cpp -o bin/problem1

# Compile Problem 2 (Steiner Tree)
g++ -std=c++17 -O3 src/problem2_steiner.cpp -o bin/problem2
```

### Running Individual Programs

```bash
# Run Problem 1
./bin/problem1

# Run Problem 2
./bin/problem2
```

## Requirements

### C++ Compilation
- C++17 compatible compiler (g++ 7.0+, clang++ 5.0+)
- Standard library support

### Python (for plotting)
- Python 3.7+
- matplotlib
- pandas
- scipy
- numpy

Install Python dependencies:
```bash
pip3 install matplotlib pandas scipy numpy
```

## LaTeX Report

The complete report is in `latex/main.tex` using ACM conference template.

**Compilation:**
- **Recommended:** Use Overleaf (https://www.overleaf.com) - upload all files from `latex/` directory
- **Local:** See `latex/README.md` for detailed compilation instructions

The report includes:
- Formal problem formulations
- Polynomial reductions with proofs
- Algorithm descriptions and pseudocode
- Complexity analyses
- Experimental results with graphs
- Complete NP-completeness proof
- Source code appendix
- LLM usage documentation

## Experimental Results

### Problem 1 (Max-Flow)
- **Input sizes:** 12-102 vertices, 19-842 edges
- **Runtime:** 0.005ms - 0.259ms
- **Complexity:** Confirmed O(VE²)
- **Maximum flow:** 512-5762 larvae units

### Problem 2 (Steiner Tree)
- **Input sizes:** 10-200 vertices, 3-40 terminals
- **Runtime:** 0.007ms - 45.476ms
- **Complexity:** Confirmed O(k·V log V)
- **Solution quality:** Near-optimal with bounded approximation

## Project Components

### Core Implementations

1. **problem1_maxflow.cpp**
   - Edmonds-Karp algorithm for maximum flow
   - MPANetwork class for marine conservation problem
   - Experimental validation framework
   - Random network generation

2. **problem2_steiner.cpp**
   - Greedy Steiner Tree approximation
   - Dijkstra's shortest path algorithm
   - CorridorNetwork class for wildlife corridors
   - NP-completeness demonstration

3. **plot_results.py**
   - Data visualization with matplotlib
   - Curve fitting for complexity analysis
   - Publication-quality graphs
   - Statistical analysis

4. **main.tex**
   - Complete research paper
   - ACM conference format
   - Mathematical proofs
   - Experimental results

## Key Achievements

✓ **Problem 1:** Complete polynomial-time algorithm for MPA network design
✓ **Problem 2:** NP-completeness proof with practical approximation
✓ **Implementation:** Efficient C++ code with O(VE²) and O(k·V log V) verified
✓ **Experiments:** Comprehensive testing with visualization
✓ **Report:** Professional LaTeX document with all required components
✓ **Bonus:** Full implementation with experimental running time analysis

## Authors

Algorithm Analysis Course - Fall 2025
Due: December 11, 2025

## License

Academic project - all rights reserved.
