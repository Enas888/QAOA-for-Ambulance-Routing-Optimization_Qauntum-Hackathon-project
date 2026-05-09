## Quantum Ambulance Routing Optimization with QAOA

This project implements a Quantum Approximate Optimization Algorithm (QAOA) approach for solving an ambulance routing optimization problem with operational constraints. The goal is to determine the most efficient ambulance routes for patient pickup while minimizing total travel distance.

## Problem Statement

The ambulance routing problem follows these constraints:

The ambulance starts from the Hospital
It can pick up a maximum of 3 patients per trip
After each trip, the ambulance must return to the Hospital
Each patient location must be visited exactly once
The objective is to minimize the total travel distance

This problem is formulated as a combinatorial optimization task, where valid patient pickup routes are generated and optimized using quantum techniques.

## Project Workflow

1. Cost Matrix Loading
Loads a JSON file containing distances between the hospital and patient locations.
Identifies:
Hospital node
Patient nodes
Distance relationships between locations
2. Valid Route Generation

The system generates all feasible ambulance routes by:

Partitioning patients into trips
Ensuring each trip contains at most 3 patients
Generating all valid permutations of patient visit orders
Creating complete routes in the form:

Hospital → Patients → Hospital

3. Route Cost Calculation

For every valid route:

Calculates total travel distance
Sums distances between consecutive locations
4. QUBO Formulation

The routing problem is transformed into a Quadratic Unconstrained Binary Optimization (QUBO) problem where:

Each binary variable represents a possible route set
Diagonal values represent route costs
Penalty terms enforce:
Selecting exactly one valid route set
Preventing invalid solutions
5. QAOA Optimization

- A simulator-friendly implementation of QAOA is used to solve the generated QUBO problem:

Reduces large route spaces into smaller toy instances when needed
Uses a p-layer QAOA ansatz
Performs optimization using Statevector expectation evaluation
Finds near-optimal ambulance routing solutions

## Technologies Used
Python
NumPy
Qiskit / Quantum Computing libraries
JSON
Combinatorial Optimization
QUBO Formulation
QAOA
Objective

This project demonstrates how quantum optimization can be applied to real-world healthcare logistics problems, specifically ambulance routing, by combining classical route generation with quantum optimization techniques.
