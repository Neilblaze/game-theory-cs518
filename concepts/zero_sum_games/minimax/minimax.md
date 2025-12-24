# Minimax Theorem

- **Prerequisites**: `Zero-Sum Games`, `Mixed Strategy Equilibrium`
- **Related Notes**: `Nash Equilibrium` | `Linear Programming` | `Duality`
- **Interview priority**: High (Theory/Quant)
- **Tagged Companies**: Jane Street, Citadel, DeepMind
- **Last updated**: 24-12-2025

---

## Overview

The **Minimax Theorem** is a fundamental result in game theory, proved by John von Neumann in 1928. It provides the solution for all two-person zero-sum games. The theorem states that in such games, there is a strategy for each player that minimizes their maximum possible loss (or maximizes their minimum possible gain), and that these two values are equal.

This value is known as the **Value of the Game**.

## Formal Definition

**Theorem**: For every two-person zero-sum game with finite strategy sets $S_1$ and $S_2$, there exists a value $V$ and a pair of mixed strategies $(\sigma_1^*, \sigma_2^*)$ such that:

1.  If Player 1 plays $\sigma_1^*$, their expected payoff is at least $V$, regardless of what Player 2 does.
2.  If Player 2 plays $\sigma_2^*$, Player 1's expected payoff is at most $V$, regardless of what Player 1 does.

### Mathematical Formulation

$$\max_{\sigma_1} \min_{\sigma_2} E[u_1(\sigma_1, \sigma_2)] = \min_{\sigma_2} \max_{\sigma_1} E[u_1(\sigma_1, \sigma_2)] = V$$

Where:
- $\sigma_1$ and $\sigma_2$ are mixed strategies (probability distributions over pure strategies).
- $E[u_1]$ is the expected payoff to Player 1.
- $V$ is the **Value of the Game**.

## Core Intuition: The "Look-Ahead" Strategy

Imagine you are playing a game against a perfect opponent who knows your strategy (but not your actual move until you make it).
*   **Minimax**: Your opponent is trying to find the move that makes your best outcome as small as possible.
*   **Maximin**: You are trying to find the move that makes your worst-case outcome as large as possible.

Von Neumann proved that if you allow for **randomization** (Mixed Strategies), these two values meet perfectly. You don't need to know what your opponent will do; you just need to play the strategy that is unexploitable.

## Relationship with Linear Programming

The problem of finding the minimax strategy for a zero-sum game is equivalent to solving a **Linear Programming (LP)** problem. 
- Finding the Maximin is the "Primal" problem.
- Finding the Minimax is the "Dual" problem.
The **Strong Duality Theorem** in LP is essentially the Minimax Theorem in a different language.

## Why it Matters

1.  **Guaranteed Performance**: It allows an agent to calculate a strategy that guarantees a certain minimum win rate against **any** opponent (even if the opponent is infinitely smart).
2.  **Foundation of AI**: The "Minimax Algorithm" (with Alpha-Beta pruning) is the basis for classic AI in games like Chess and Go.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
