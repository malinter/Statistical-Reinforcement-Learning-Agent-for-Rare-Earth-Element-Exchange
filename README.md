# Statistical Reinforcement Learning Agent: REE Exchange Simulation

## 📌 Project Overview
This repository implements an autonomous multi-agent simulation for the **Rare Earth Element (REE)** exchange. The system integrates time-series trend identification, unsupervised anomaly detection, and Q-Learning to optimize trading policies in volatile commodity environments.

## 🏗️ Technical Architecture

### 1. Communication Hub
Utilizes a **Publish-Subscribe (Pub-Sub)** pattern to ensure decoupled, scalable interaction between disparate agents.

### 2. Analytical Engine
- [cite_start]**Trend Identification:** Implements Holt-Winters **Exponential Smoothing** to filter high-frequency market noise[cite: 1241].
- [cite_start]**Risk Assessment:** Employs an **Isolation Forest** (unsupervised) to detect market anomalies with a 5% contamination threshold[cite: 1241, 1250].

### 3. Reinforcement Learning Module
The agent utilizes a custom **Q-Learning** algorithm:
- **State-Reward Cycles:** Iteratively updates a Q-Table based on market performance.
- **$\epsilon$-greedy Strategy:** Balances exploration of new market conditions with the exploitation of known profitable states.

## ⚙️ Requirements
- `numpy`
- `pandas`
- `scikit-learn`
- `statsmodels`

## ⚖️ Usage
The implementation is provided in `statistical_rl.py` and includes a simulation bootstrap using synthetic commodity price data.
