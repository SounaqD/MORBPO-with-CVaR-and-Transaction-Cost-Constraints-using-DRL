# MORBPO-with-CVaR-and-Transaction-Cost-Constraints-using-DRL
Deep Reinforcement Learning for Portfolio Optimization
📌 Overview

This project implements a Deep Reinforcement Learning (DRL) framework for portfolio optimization with realistic financial constraints. The approach integrates:

GARCH(1,1) modeling for volatility estimation

Extreme Value Theory (EVT) for tail risk (CVaR) estimation

Deep Q-Network (DQN) for portfolio weight optimization

Transaction costs and turnover penalties for practical realism

The framework is benchmarked against equal-weighted portfolios, random feasible portfolios, and Pareto-optimal solutions.

📂 Project Structure

Revised_DRL.ipynb – Main notebook containing data preprocessing, model implementation, training, and evaluation.

requirements.txt – Python dependencies (to be created with pip freeze > requirements.txt).

saved_models/ – Directory for storing trained models (if used).

results/ – Directory for plots and performance outputs.

⚙️ Installation

Clone the repository:

git clone https://github.com/yourusername/DRL-Portfolio-Optimization.git
cd DRL-Portfolio-Optimization


Install dependencies:

pip install -r requirements.txt


Open the notebook in Google Colab or Jupyter:

jupyter notebook Revised_DRL.ipynb

📊 Methodology
Data

Daily adjusted closing prices of 8 BSE30 stocks: Reliance, HDFC Bank, Infosys, ICICI Bank, TCS, Bajaj Finance, Maruti Suzuki, and Nestlé India.

Period: January 2020 – June 2025.

Data source: Yahoo Finance.

Preprocessing

Log returns computed from price series.

Volatility modeled with GARCH(1,1).

Tail risks estimated using EVT + Generalized Pareto Distribution for CVaR.

Expected returns estimated with bootstrap resampling.

DRL Framework

State space: portfolio weights, expected returns, CVaR, risk metrics.

Action space: portfolio weights (bounded 5%–35%).

Reward function: balances returns, CVaR, volatility, and turnover costs.

Training setup:

Optimizer: AdamW

Learning rate: 
3
×
10
−
4
3×10
−4

Discount factor (
𝛾
γ): 0.95

Replay buffer: 50,000

Episodes: 1000

Benchmarks

Equal-weight portfolio

Best random feasible portfolio

Pareto-optimal portfolios via SLSQP

📈 Results

DRL portfolios outperform heuristic baselines.

Close approximation of the efficient return–CVaR frontier.

Improved risk-adjusted performance with realistic constraints.

🚀 Future Work

Extend to larger universes (ETFs, bonds, cryptocurrencies).

Explore alternative DRL methods (PPO, SAC).

Incorporate macroeconomic regime shifts.

Add explainability for practical adoption.
