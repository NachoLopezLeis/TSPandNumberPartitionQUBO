# Quantum Adiabatic Computing – Practice 2

## QUBO Models for Number Partition and Traveling Salesman Problem (TSP)

This project implements the second practice of Adiabatic Quantum Computing, focused on solving classical combinatorial optimization problems using QUBO formulations and two solution strategies: exhaustive search (Brute Force) and Simulated Annealing.

## Overview

The notebook develops a complete workflow for two NP-hard problems:

1. **Number Partition**

   * Split a set of positive integers into two subsets with minimal difference in their sums.
   * QUBO model derived from the squared subset difference.
   * Includes solution analysis and visualization.

2. **Traveling Salesman Problem (TSP)**

   * Find a Hamiltonian cycle of minimal distance across a set of cities.
   * QUBO formulation includes:

     * Route cost term
     * City uniqueness constraints
     * Position uniqueness constraints
   * Validates and visualizes the resulting tour.

The project compares Brute Force and Simulated Annealing in terms of solution quality, speed, and convergence.

## Features

* QUBO construction for Number Partition and TSP
* Generic QUBO energy evaluation
* Brute Force solver for exact optimization
* Custom Simulated Annealing solver
* Validation of solutions and constraint checking
* Convergence plots and comparative visualizations
* Side-by-side comparison of BF vs SA performance

## Requirements

* Python 3.8+
* NumPy
* SciPy
* Matplotlib
* Seaborn
* scikit-learn
* Jupyter Notebook

## How to Run

Open the notebook in Jupyter or Google Colab and execute the cells:

```bash
jupyter notebook Practica2Adiabatica.ipynb
```

## Learning Goals

* Understand QUBO formulations for Number Partition and TSP
* Compare exact and heuristic QUBO solvers
* Analyze convergence behaviors in Simulated Annealing
* Explore scalability limitations of brute-force optimization
