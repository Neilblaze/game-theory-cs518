# Expert Advice Algorithms

- **Prerequisites**: **Regret Minimization**, **Weighted Majority**
- **Related Notes**: **Multiplicative Weights** | **Hedge Algorithm** | **Online Learning**
- **Interview priority**: Medium (ML Research / Quant)
- **Tagged Companies**: Google (Research), Hedge Funds, Trading Firms.
- **Last updated**: 24-12-2025

---

## Overview

**Expert Advice Algorithms** (also called "Prediction with Expert Advice") are a class of online learning algorithms where you have access to $N$ "Experts," each making predictions about the future. Your goal is to combine their advice in a way that performs almost as well as the best expert in hindsight.

This is the foundation of **Ensemble Learning** in machine learning and **Portfolio Theory** in finance.

## The Problem Setup

At each time step $t = 1, 2, \ldots, T$:
1.  Each expert $i$ makes a prediction $p_{t,i} \in \{0, 1\}$ (or a probability).
2.  You choose a distribution over experts $w_t = (w_{t,1}, \ldots, w_{t,N})$.
3.  The true outcome $y_t$ is revealed.
4.  You suffer a loss based on how wrong your weighted prediction was.

**Goal**: Minimize regret compared to the best single expert:

$$R_T = \sum_{t=1}^T \text{Loss}(w_t, y_t) - \min_i \sum_{t=1}^T \text{Loss}(p_{t,i}, y_t)$$

## The Weighted Majority Algorithm

The simplest expert advice algorithm:
1.  Start with equal weights: $w_i = 1$ for all $i$.
2.  At each step, predict using a weighted vote of the experts.
3.  If expert $i$ is wrong, multiply their weight by $\beta \in (0, 1)$ (e.g., $\beta = 0.5$).

**Regret Bound**: $O(\log N)$ mistakes more than the best expert.

## The Hedge Algorithm (Multiplicative Weights)

A more sophisticated version that handles probabilistic predictions and continuous losses:

$$w_{i}^{(t+1)} = w_i^{(t)} \cdot \exp(-\eta \cdot \ell_{t,i})$$

Where $\ell_{t,i}$ is the loss of expert $i$ at time $t$, and $\eta$ is the learning rate.

**Regret Bound**: $O(\sqrt{T \log N})$.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
