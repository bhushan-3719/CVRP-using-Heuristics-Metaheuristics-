# Vehicle Routing Problem Solver

## Overview

This project implements and compares various algorithms to solve the **Vehicle Routing Problem (VRP)** for a dataset with 33 nodes, including a depot and 32 customer nodes. The goal is to optimize routes for a fleet of vehicles to minimize total distance traveled while satisfying vehicle capacity constraints and ensuring all customers are served.

The project includes both **heuristic** and **metaheuristic** approaches to solve the VRP, leveraging the **Google OR-Tools** library for route optimization. The dataset is provided in `Demand_data.csv`, which includes node coordinates (`X_cor`, `Y_cor`) and demand values (`Demand`).

## Algorithms Implemented

1. **Heuristic Algorithms**:
   - **Sweep Algorithm**: Clusters customers based on polar angles relative to the depot and assigns them to routes within vehicle capacity constraints.
   - **Clarke-Wright Savings Algorithm**: Merges routes based on savings in distance to form efficient routes.

2. **Metaheuristic Algorithms**:
   - **Simulated Annealing (SA)**: Uses a probabilistic approach to explore the solution space, accepting worse solutions with a probability that decreases over time.
   - **Genetic Algorithm (GA)**: Evolves a population of solutions through selection, crossover, and mutation to find near-optimal routes.

## Key Features

- **Input Data**: Reads node coordinates and demands from `Demand_data.csv`.
- **Parameters**:
  - Vehicle capacity: 100 units
  - Number of vehicles: 5
  - Total nodes: 33 (1 depot + 32 customers)
- **Distance Calculation**: Computes Euclidean distances between nodes, scaled for precision.
- **Optimization**: Uses OR-Tools for final route optimization within each algorithm.
- **Metrics**:
  - Total distance traveled
  - Number of vehicles used
  - Average vehicle utilization (%)
  - Computation time (seconds)
- **Output**: Displays optimized routes and performance metrics for each algorithm.

## Results

The algorithms were evaluated based on the following metrics:

- **Sweep Algorithm**:
  - Total Distance: 973.80 units
  - Vehicles Used: 5
  - Avg. Utilization: 82.00%
  - Computation Time: 25.01 seconds

- **Clarke-Wright Savings Algorithm**:
  - Total Distance: 830.66 units
  - Vehicles Used: 5
  - Avg. Utilization: 82.00%
  - Computation Time: 25.01 seconds

- **Simulated Annealing**:
  - Total Distance: 1255.29 units
  - Vehicles Used: 5
  - Avg. Utilization: 82.00%
  - Computation Time: 10.04 seconds

- **Genetic Algorithm**:
  - Total Distance: 1140.21 units
  - Vehicles Used: 5
  - Avg. Utilization: 82.00%
  - Computation Time: 200.19 seconds

The **Clarke-Wright Savings Algorithm** achieved the shortest total distance, while **Simulated Annealing** was the fastest in terms of computation time.

## Prerequisites

- Python 3.12.4
- Required libraries:
  - `pandas`
  - `numpy`
  - `ortools`
  - `math`
  - `random`
  - `time`

Install dependencies using:
```bash
pip install pandas numpy ortools
```

## How to Run

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd <repository-directory>
   ```

2. Ensure `Demand_data.csv` is in the project directory.

3. Run the Jupyter notebook:
   ```bash
   jupyter notebook Untitled-1.ipynb
   ```

4. Execute the notebook cells to run the heuristic and metaheuristic algorithms and view the results.

## File Structure

- `Untitled-1.ipynb`: Jupyter notebook containing the VRP solver implementation.
- `Demand_data.csv`: Input dataset with node coordinates and demands.
- `README.md`: This file, providing an overview of the project.

## Future Improvements

- **Parameter Tuning**: Optimize parameters like `max_iterations`, `population_size`, `mutation_rate`, `T_initial`, and `alpha` for better performance.
- **Additional Algorithms**: Implement other metaheuristics like Tabu Search or Ant Colony Optimization.
- **Constraints**: Add time windows or heterogeneous fleet constraints to make the model more realistic.
- **Visualization**: Add route visualization using libraries like `matplotlib` or `plotly`.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Acknowledgments

- **Google OR-Tools**: For providing a robust optimization framework.
- **Dataset**: The `Demand_data.csv` dataset used for testing the algorithms.