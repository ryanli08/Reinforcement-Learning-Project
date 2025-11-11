# Reinforcement Learning: Behavioral Performance and Policy Convergence in Blackjack and CartPole  
**Author:** Ryan Li | Georgia Institute of Technology — ML7641 (Reinforcement Learning Assignment)

---

## 🧠 Overview
This project investigates **tabular reinforcement learning algorithms** — **Value Iteration (VI)**, **Policy Iteration (PI)**, and **SARSA** — across two contrasting environments:  
- **Blackjack-v1:** a fully discrete, stochastic, episodic game  
- **CartPole-v1:** a continuous control task requiring real-time balance  

The goal is to compare convergence behavior, policy quality, and reward performance between model-based (VI, PI) and model-free (SARSA) methods, and to analyze how **state discretization** and **exploration decay** affect learning outcomes.

---

## ⚙️ Methods

### Algorithms Implemented
| Algorithm | Type | Description |
|------------|------|--------------|
| **Value Iteration (VI)** | Model-based | Iteratively updates value estimates using Bellman optimality until convergence. |
| **Policy Iteration (PI)** | Model-based | Alternates between policy evaluation and greedy improvement steps. |
| **SARSA** | Model-free | On-policy temporal-difference control with ε-greedy exploration. |

### Environments
| Environment | State Space | Key Design |
|--------------|--------------|-------------|
| **Blackjack** | Fully discrete (player hand, dealer card, usable ace) | Rewards: +1 win, -1 loss, 0 draw. Episodic, stochastic. |
| **CartPole** | Continuous (position, velocity, angle, angular velocity) | Rewards: +1 per timestep; must discretize to apply tabular RL. |

### Discretization Levels for CartPole
| Level | Bins per dimension | Description |
|--------|--------------------|--------------|
| Coarse | 5 | Fast but less precise |
| Medium | 10 | Balance of detail and cost |
| Fine | 15 | Most granular, slowest convergence |

### Exploration (SARSA)
SARSA uses a **decaying ε-greedy** policy with ε decreasing from 0.9 → 0.1.  
Different ε-decay ratios (0.3, 0.5, 0.7) were tested to study exploration–exploitation balance.

---

## 📊 Results Summary

### 🂡 Blackjack (Discrete Environment)
| Metric | VI | PI | SARSA |
|--------|----|----|--------|
| Time to Converge (s) | 0.0619 | 0.0901 | N/A |
| Average Reward | -0.037 | -0.042 | -0.042 |
| Converged Policy | Identical between VI and PI | Similar, with small differences in 16 states |

- VI converged smoothly but required more iterations than PI.  
- PI converged faster but took longer per iteration due to full policy evaluation.  
- SARSA learned a near-optimal policy without a model; its fluctuations reflected inherent game randomness.  

📈 *Figures:* Policy heatmaps (VI, PI, SARSA), convergence curve (ΔV per iteration), and reward trajectory.

---

### 🎯 CartPole (Continuous → Discretized)
#### Model-Based (VI, PI)
| Discretization | Iterations to Converge | Avg Reward (VI) | Avg Reward (PI) |
|----------------|------------------------|------------------|-----------------|
| Coarse (5 bins) | 10 | 16.64 | 16.79 |
| Medium (10 bins) | 20 | 29.85 | 29.87 |
| Fine (15 bins) | 58 | 98.87 | 98.90 |

- Finer discretization improved reward but drastically increased runtime.
- VI and PI yielded nearly identical policies and convergence trends.

#### Model-Free (SARSA)
| Discretization | Avg Reward | Notes |
|----------------|-------------|-------|
| Coarse (5 bins) | **496.17** | Highest performance, fastest convergence |
| Medium (10 bins) | 275.31 | Slower learning, more noise |
| Fine (15 bins) | 422.80 | Improved stability but longer convergence |

SARSA **outperformed both VI and PI** in CartPole due to its sample-based, adaptive learning.  
Coarser discretization generalized better, while excessive granularity slowed exploration.

#### Effect of ε-Decay (Exploration)
| ε Decay | Coarse | Medium | Fine |
|----------|---------|---------|-------|
| 0.3 | 66.11 | **289.7** | 70.74 |
| 0.5 | 72.08 | 264.35 | 77.53 |
| 0.7 | **87.12** | 243.71 | **118.03** |

Higher ε-decay (slower exploration) improved performance for simpler (coarse) representations.

---

## 🧩 Discussion
- **VI vs PI:** Identical final policies; VI smoother, PI faster per convergence but costlier per iteration.  
- **SARSA:** Learned competitive or superior policies via experience-based updates; performance varied by discretization.  
- **Discretization Tradeoff:** Finer bins improved model-based accuracy but harmed SARSA efficiency.  
- **Exploration Balance:** Slower ε decay improved long-term performance for simple state spaces.  

---

## 🧠 Key Insights
- Model-based RL excels in **small, fully-known** MDPs (e.g., Blackjack).  
- Model-free RL (SARSA) excels in **dynamic, continuous** domains (e.g., CartPole).  
- Over-discretization can reduce sample efficiency and stability.  
- Tuning **exploration decay** is critical for stable SARSA convergence.  

---

## 🧾 Repository Structure

