# Discrete Event Simulation — Manufacturing Workshop

Practical assignment for the **Simulation Methods** course (Master in Artificial Intelligence — UPM), focused on modeling and analyzing a manufacturing workshop consisting of 4 processing cells and 3 part types with stochastic routing and processing times.

## Problem Overview

1. **Input Modeling:**
   * Estimation of empirical part type proportions from `piezas.txt`.
   * Maximum Likelihood Estimation (MLE) and goodness-of-fit tests (Kolmogorov-Smirnov, AIC/BIC) on `llegadas.txt` to identify the inter-arrival time distribution.
2. **Workshop Simulation (`SimPy`):**
   * Asynchronous discrete event simulation over an uninterrupted **2-month** horizon ($86,400\text{ minutes}$) to estimate part lead times, average queue lengths ($L_q$), and machine idle time proportions per cell.
   * Sensitivity analysis halving inter-cell transport times and evaluating the optimal cell placement for an additional machine.

## Repository Structure

* `simulacion_taller.ipynb`: Full code, statistical analysis, plots, and conclusions.
* `llegadas.txt`: Historical inter-arrival times (in minutes).
* `piezas.txt`: Historical part type arrivals ($1, 2, 3$).
* `requirements.txt`: Required Python dependencies.

## Libraries Used

* **`numpy` & `pandas`:** Data handling, seed-controlled random number generation, and summary tables.
* **`scipy`:** Probability distribution fitting (MLE) and statistical goodness-of-fit tests.
* **`simpy`:** Process-oriented discrete event simulation engine for modeling cells, FIFO queues, and transport delays.
* **`matplotlib` & `seaborn`:** Visualization of density fits and workshop performance comparisons.

## Installation & Usage

1. Clone the repository and navigate to the folder:
   ```bash
   git clone <REPOSITORY-URL>
   cd <REPOSITORY-NAME>
   pip install -r requirements.txt

2. Install required packages:
   ```bash
   pip install -r requirements.txt

3. Open `simulacion_taller.ipynb`.