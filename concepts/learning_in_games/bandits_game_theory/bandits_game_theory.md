# Multi-Armed Bandits (Game Theory)

- **Prerequisites**: **Probability**, **Expected Value**, **Exploration vs. Exploitation**
- **Related Notes**: **UCB Algorithm** | **Thompson Sampling** | **Regret Minimization**
- **Interview priority**: High (ML / Data Science / Product)
- **Tagged Companies**: Google, Meta, Netflix, Spotify, Amazon.
- **Last updated**: 24-12-2025

---

## Overview

The **Multi-Armed Bandit (MAB)** problem is a classic decision-making framework where you must choose between multiple options (arms) with unknown reward distributions. The name comes from slot machines in casinos ("One-Armed Bandits"), where you must decide which machine to play.

In game theory, MAB is a "Game against Nature" where you balance **Exploration** (trying new arms to learn their rewards) with **Exploitation** (playing the best-known arm to maximize immediate reward).

## Formal Definition

You have $K$ arms. At each time step $t$:
1.  You pull arm $i_t \in \{1, 2, \ldots, K\}$.
2.  You receive a reward $r_t \sim D_i$ (drawn from arm $i$'s distribution).
3.  **Goal**: Maximize cumulative reward $\sum_{t=1}^T r_t$.

**Regret**: The difference between your total reward and the reward you would have gotten if you always pulled the best arm:

$$R_T = T \cdot \mu^* - \sum_{t=1}^T r_t$$

Where $\mu^* = \max_i \mathbb{E}[D_i]$.

## Key Algorithms

### 1. Epsilon-Greedy
- With probability $\epsilon$: Explore (pick a random arm).
- With probability $1 - \epsilon$: Exploit (pick the best arm so far).
- **Regret**: $O(T)$ (Linear, not great).

### 2. Upper Confidence Bound (UCB)
- Pick the arm with the highest "Optimistic Estimate":
  $$i_t = \arg\max_i \left[ \hat{\mu}_i + \sqrt{\frac{2 \log t}{n_i}} \right]$$
- **Regret**: $O(\log T)$ (Logarithmic, optimal for stochastic bandits).

### 3. Thompson Sampling
- Maintain a Bayesian posterior for each arm's mean.
- Sample from each posterior and pick the arm with the highest sample.
- **Regret**: $O(\log T)$ (Empirically often better than UCB).

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
