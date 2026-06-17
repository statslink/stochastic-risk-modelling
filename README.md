# Cramér-Lundberg Modelling

Python implementation of ruin probability modelling under the classical Cramér-Lundberg insurance risk model. The project combines stochastic process simulation, Monte Carlo estimation, geometric-sum representation, and Laplace-transform inversion to study ruin probabilities under different capital and premium settings.

## Overview

The Cramér-Lundberg model describes the surplus process of an insurer exposed to random claims arriving according to a Poisson process. Starting from an initial reserve, the surplus increases through premium income and decreases through claim payments. Ruin occurs when the surplus becomes negative.

This repository explores the model computationally through:

- sample-path simulation of surplus trajectories;
- crude Monte Carlo estimation of finite-time ruin probabilities;
- comparison with the geometric-sum representation of ultimate ruin;
- numerical Laplace-transform inversion for analytical validation;
- sensitivity to initial reserve, claim intensity, premium loading, and claim-size distribution.

Although the model comes from actuarial risk theory, the same modelling ideas are relevant to broader quantitative finance problems involving capital buffers, drawdowns, rare events, stress scenarios, and simulation-based validation.

## Current Contents

The current notebook includes:

- custom claim-size and integrated-tail distributions;
- simulation of surplus trajectories with absorbing ruin behaviour;
- visualisation of ruined and non-ruined paths;
- Monte Carlo estimation of ruin probability;
- parallelised simulation using `joblib`;
- geometric-sum approximation;
- Laplace-transform-based probability estimation using `mpmath`.

## Repository Structure

```text
.
├── main.ipynb          # Main notebook with simulations, plots, and probability estimates
└── README.md           # Project description
```

Additional scripts, experiments, and a fuller mathematical write-up are planned.

## Methods Used

### 1. Surplus Process Simulation

The surplus process is simulated by generating claim arrival times from a Poisson process and claim sizes from a custom distribution. Between claims, surplus grows linearly through premium income. At each claim time, the surplus decreases by the claim amount.

### 2. Crude Monte Carlo Estimation

The notebook estimates ruin probability by repeatedly simulating surplus trajectories and recording whether the process crosses below zero over a fixed time horizon.

### 3. Parallel Simulation

The Monte Carlo routine is also parallelised with `joblib` to reduce runtime when running many independent simulations.

### 4. Geometric-Sum Representation

The project uses the integrated-tail distribution and geometric-sum representation to estimate ultimate ruin probability and compare it with simulation-based results.

### 5. Laplace Transform Inversion

Numerical Laplace inversion is used as an additional analytical check for ruin probability estimates.

## Dependencies

The project uses:

```text
numpy
scipy
mpmath
joblib
matplotlib
seaborn
```

Install them with:

```bash
pip install numpy scipy mpmath joblib matplotlib seaborn
```

## How to Run

Clone the repository:

```bash
git clone git@github.com:statslink/cramer-lundberg-modelling.git
cd cramer-lundberg-modelling
```

Open the notebook:

```bash
jupyter notebook main.ipynb
```

or run it in JupyterLab:

```bash
jupyter lab
```

## Example Questions Explored

- How does the initial reserve affect the probability of ruin?
- How does claim intensity influence the stability of the surplus process?
- How sensitive is ruin probability to the premium loading factor?
- How do Monte Carlo estimates compare with analytical or semi-analytical representations?
- What are the limitations of simulation-based estimation for rare events?

## Status

Work in progress. The core implementation and initial experiments are available. A fuller write-up with mathematical derivations, cleaner experiment structure, and additional validation is being prepared.

## Author

Yurii Liudomyrskyi  
GitHub: [github.com/statslink](https://github.com/statslink)  
Website: [liudomyrskyi.com](https://www.liudomyrskyi.com/)
