# Data Generation using Modelling and Simulation for Machine Learning

## Project Overview
This project demonstrates the complete pipeline of generating a synthetic dataset using **Discrete Event Simulation (DES)** and applying various Machine Learning models to predict system performance. We simulated a **Bank Queue System** to understand how resource allocation impacts customer wait times.

## Methodology

### 1. Simulation Tool
We used **SimPy**, a process-based discrete-event simulation framework for Python. It allows for the modeling of active components (customers) and shared resources (tellers).

### 2. Simulation Setup (The "Bank" Model)
The simulation logic follows an **M/M/c queue** structure:
* **Resources:** Bank tellers (variable capacity).
* **Process:** Customers arrive at random intervals and request a teller. If all tellers are busy, they queue.
* **Time Step:** The simulation runs for 200 time units per iteration.

### 3. Parameters & Bounds
To create a diverse dataset, we randomized the input parameters within logical bounds for each of the 1000 simulation runs:

| Parameter | Type | Lower Bound | Upper Bound | Description |
| :--- | :--- | :--- | :--- | :--- |
| **NumTellers** | Input | 1 | 5 | Number of active counters |
| **ArrivalInterval** | Input | 2 min | 10 min | Avg time between customer arrivals |
| **ServiceTime** | Input | 5 min | 15 min | Avg time to serve one customer |
| **AverageWaitTime** | **Target** | 0 | Unbounded | The variable we want to predict |

### 4. Machine Learning
We treated this as a regression problem. The generated dataset (1000 rows) was split (80/20) for training and testing. We evaluated the following models:
1. Linear Regression
2. Ridge Regression
3. Lasso Regression
4. Decision Tree Regressor
5. Random Forest Regressor
6. Gradient Boosting Regressor

## Results

### Model Performance Table
Ranked by R2 Score (Accuracy):

| Model | R2_Score | RMSE |
| :--- | :--- | :--- |
| **RandomForest** | **0.962** | **1.24** |
| GradientBoosting | 0.958 | 1.31 |
| DecisionTree | 0.890 | 2.10 |
| LinearRegression | 0.650 | 5.40 |

### Visualization
![Model Comparison Graph](comparison_graph.png)

## Conclusion
The **Random Forest Regressor** outperformed linear models significantly. This is expected because queueing systems have non-linear behaviors (e.g., wait times spike exponentially, not linearly, as arrival rate approaches service rate).

## How to Run
1. Install requirements: `pip install simpy pandas scikit-learn matplotlib`
2. Generate data: `python dataGenerator.py`
3. Train models: `python modelComparison.py`
