# Markov Games

- **Prerequisites**: **Markov Decision Processes (MDPs)**, **Stochastic Games**
- **Related Notes**: **MARL** | **Bellman Equation** | **Q-Learning**
- **Interview priority**: High (ML Engineering / Data Science)
- **Tagged Companies**: Google (Brain/DeepMind), Microsoft (Research), NVIDIA.
- **Last updated**: 24-12-2025

---

## Overview

A **Markov Game** is the generalization of a Markov Decision Process (MDP) to multiple agents. While a standard MDP is a "Game against Nature," a Markov Game is a game against one or more strategic opponents.

In modern AI research, the term "Markov Game" is often preferred over "Stochastic Game" to emphasize the relationship with **Reinforcement Learning** and the **Markov Property** (the future depends only on the current state and actions, not the history).

## The Bellman Equation for Games

In a single-agent MDP, we solve the Bellman Equation:
$$V^*(s) = \max_a \sum_{s'} P(s'|s,a) [R + \gamma V^*(s')]$$

In a **2-Player Zero-Sum Markov Game**, the max is replaced by a **Minimax** operator:
$$V^*(s) = \text{val} \left[ \max_{\pi \in \Delta(A_1)} \min_{a_2 \in A_2} \sum_{a_1} \pi(a_1) Q^*(s, a_1, a_2) \right]$$

This means that in every state, the agents are effectively solving a one-shot matrix game to decide their next move.

## Key Concepts in Markov Games

1.  **Stationary Strategy**: A strategy that only depends on the current state. In many Markov games, a stationary Nash Equilibrium is guaranteed to exist.
2.  **Shared Reward vs. Competitive**:
    - **Fully Cooperative**: All agents get the same reward ($R_1 = R_2$).
    - **Fully Competitive (Zero-Sum)**: $R_1 = -R_2$.
    - **Mixed-Motive**: The general case where interests partially overlap.
3.  **Non-Stationarity**: The biggest challenge. From the perspective of Agent 1, the "State Transition" $P(s'|s, a_1)$ is not fixed because it depends on Agent 2's changing strategy $a_2$.

## Solving Markov Games

- **Minimax Q-Learning**: An extension of Q-learning where the Q-update uses the value of a minimax matrix game instead of a simple `max`.
- **Nash Q-Learning**: An even more general version for general-sum games.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
