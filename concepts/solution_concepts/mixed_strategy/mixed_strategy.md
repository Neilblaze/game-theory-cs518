# Mixed Strategy Equilibrium

- **Prerequisites**: **Nash Equilibrium**, **Probability Basics**
- **Related Notes**: **Zero-Sum Games** | **Rock-Paper-Scissors** | **Expected Utility**
- **Interview priority**: High (especially for Quants/HFT)
- **Tagged Companies**: Jane Street, Two Sigma, Citadel, OpenAI
- **Last updated**: 24-12-2025

---

## Overview

A **Mixed Strategy Equilibrium** is a type of Nash Equilibrium where players choose their actions randomly according to a specific probability distribution. In many games (like Rock-Paper-Scissors), there is no single "correct" pure strategy. If you always play Rock, you are easily beaten. To be unexploitable, you must be unpredictable.

A mixed strategy ensures that your opponent cannot gain an advantage by knowing your strategy, effectively making them **indifferent** between their own available strategies.

## Formal Definition

**Definition**: A Nash Equilibrium where at least one player randomizes over two or more pure strategies.

### Mathematical Formulation

Let $S_i = \{s_{i1}, s_{i2}, \ldots, s_{ik}\}$ be the set of pure strategies for player $i$.
A **mixed strategy** $\sigma_i$ is a probability distribution over $S_i$:

$$\sigma_i = (p_{i1}, p_{i2}, \ldots, p_{ik}) \quad \text{where } \sum_{j=1}^k p_{ij} = 1, \quad p_{ij} \geq 0$$

The expected payoff $E[u_i]$ is the weighted average:
$$E[u_i(\sigma_i, \sigma_{-i})] = \sum_{s \in S} \left( \prod_{j=1}^n \sigma_j(s_j) \right) u_i(s)$$

## Core Intuition: The Indifference Principle

This is the key to solving mixed strategy games:
**In a Mixed Strategy Equilibrium, a player is only willing to randomize between strategies if those strategies yield the exact same expected payoff.**

If Strategy A paid more than Strategy B, a rational player would put 100% probability on A (back to a pure strategy). Therefore, for you to be mixing, your opponent must be choosing their probabilities such that your options A and B are equally good for you.

## Why Randomize?

1.  **Unpredictability**: In competitive games (Sport, War, HFT), being predictable is a fatal flaw. 
2.  **Exploitation Prevention**: If you randomize correctly, your opponent's skill doesn't matter; they can't do better than the equilibrium payoff.
3.  **Existence**: Nash's Theorem guarantees an equilibrium in all finite games *if and only if* we include mixed strategies.

## How to Find a Mixed Equilibrium ($2 \times 2$)

1.  Assume Player 1 plays Row 1 with prob $p$ and Row 2 with $1-p$.
2.  Set Player 2's expected payoffs for Column 1 and Column 2 equal to each other.
3.  Solve for $p$.
4.  Repeat for Player 2 (prob $q$) to find Player 1's indifference.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
