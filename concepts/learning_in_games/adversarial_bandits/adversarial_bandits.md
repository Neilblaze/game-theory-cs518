# Adversarial Bandits

- **Prerequisites**: **Multi-Armed Bandits**, **Regret Minimization**
- **Related Notes**: **Exp3 Algorithm** | **No-Regret Learning** | **Minimax**
- **Interview priority**: High (ML / Online Learning / Ad Tech)
- **Tagged Companies**: Google (Ads), Meta, Amazon (Recommendations), DeepMind.
- **Last updated**: 24-12-2025

---

## Overview

An **Adversarial Bandit** is a variant of the Multi-Armed Bandit problem where the rewards are not drawn from a fixed probability distribution. Instead, they are chosen by an **Adversary** who sees your algorithm and tries to minimize your total reward.

This is the "Game Theory" version of the bandit problem. Unlike stochastic bandits (where nature is neutral), adversarial bandits assume the worst-case scenario: someone is actively trying to make you fail.

## Formal Definition

At each time step $t = 1, 2, \ldots, T$:
1.  You choose an arm $i_t \in \{1, 2, \ldots, K\}$.
2.  The adversary reveals a reward vector $r_t = (r_{t,1}, r_{t,2}, \ldots, r_{t,K})$ where $r_{t,j} \in [0, 1]$.
3.  You receive reward $r_{t, i_t}$ (only for the arm you pulled).

**Goal**: Minimize **Regret** compared to the best fixed arm in hindsight:

$$R_T = \max_{j} \sum_{t=1}^T r_{t,j} - \sum_{t=1}^T r_{t, i_t}$$

## The Exp3 Algorithm

The standard algorithm for adversarial bandits is **Exp3** (Exponential-weight algorithm for Exploration and Exploitation).

**Key Idea**: Maintain a weight $w_i$ for each arm. Sample arms proportionally to their weights. After observing a reward, update the weight using an exponential rule:

$$w_{i}^{(t+1)} = w_i^{(t)} \cdot \exp\left(\eta \cdot \frac{\hat{r}_{t,i}}{p_{t,i}}\right)$$

Where $\hat{r}_{t,i}$ is the "Importance-Weighted" reward estimate.

**Regret Bound**: Exp3 achieves $O(\sqrt{KT \log K})$ regret, which is optimal for adversarial bandits.

## Adversarial vs. Stochastic

| Feature | Stochastic | Adversarial |
| :--- | :--- | :--- |
| **Rewards** | Fixed distribution | Chosen by adversary |
| **Best Algorithm** | UCB, Thompson Sampling | Exp3 |
| **Regret** | $O(\log T)$ | $O(\sqrt{T})$ |
| **Assumption** | Nature is random | Nature is malicious |

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
