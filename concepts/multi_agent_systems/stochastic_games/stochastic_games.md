# Stochastic Games

- **Prerequisites**: **Markov Decision Processes (MDPs)**, **Nash Equilibrium**
- **Related Notes**: **MARL** | **Markov Games** | **Extensive Form Games**
- **Interview priority**: High (AI / Robotics / Game Design)
- **Tagged Companies**: OpenAI, DeepMind, Tesla (FSD), Sony (GT Sophy).
- **Last updated**: 24-12-2025

---

## Overview

A **Stochastic Game** (also known as a **Markov Game**) is a game where the environment transitions between different **States** based on the joint actions of all players. 

In a standard repeated game, the "Stage Game" is the same every round. In a stochastic game, your actions today don't just give you a payoff; they **change the world** for tomorrow. This makes them the fundamental model for Multi-Agent Reinforcement Learning.

## Formal Definition: The 5-Tuple

A stochastic game is defined by $(N, S, A, P, R)$:
1.  **$N$**: Set of players.
2.  **$S$**: Set of states.
3.  **$A$**: Joint action space $A_1 \times A_2 \times \ldots \times A_n$.
4.  **$P$**: Transition probability function $P(s' | s, a)$. (The probability of moving to state $s'$ given everyone's action $a$ in state $s$).
5.  **$R$**: Reward function $R_i(s, a, s')$.

## Key Theoretical Results

### 1. The Shapley Theorem (1953)
Lloyd Shapley proved that in a **Zero-Sum** stochastic game with discounted rewards, there is always a unique value and a stationary Nash equilibrium (meaning agents use the same strategy every time they are in the same state, regardless of the time).

### 2. General-Sum Complexity
In general-sum stochastic games (like corporate competition), a Nash equilibrium is guaranteed to exist by Nash's Theorem, but finding it is **PPAD-Hard** and the equilibrium can be highly non-stationary and non-unique.

## Why it Matters in MARL

Training an AI in a stochastic game is hard because of the **Moving Target Problem**:
- As Agent A learns to be better, the environment (from Agent B's perspective) changes.
- This breaks the "Stationarity" assumption required for normal Reinforcement Learning.
- Solving this requires algorithms like **MAPPO** or **QMIX**, which coordinate the learning process.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
