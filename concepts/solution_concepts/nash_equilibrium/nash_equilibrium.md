# Nash Equilibrium

- **Prerequisites**: `Game Basics`, `Best Response`
- **Related Notes**: `Subgame Perfect Equilibrium` | `Mixed Strategy Equilibrium` | `Pareto Optimality`
- **Interview priority**: Must-know
- **Tagged Companies**: Google, Meta, Jane Street, Goldman Sachs
- **Last updated**: 24-12-2025

---

## Overview

The **Nash Equilibrium (NE)** is the most fundamental solution concept in non-cooperative game theory. Named after John Nash, it describes a state where each player's strategy is an optimal response to the strategies of all other players. In a Nash Equilibrium, no player can benefit by unilaterally changing their own strategy.

It is the standard tool for predicting the outcome of strategic interactions in economics, biology, and computer science.

## Formal Definition

**Definition**: A strategy profile $(s_1^*, s_2^*, \ldots, s_n^*)$ is a Nash Equilibrium if, for every player $i$:

$$u_i(s_i^*, s_{-i}^*) \geq u_i(s_i, s_{-i}^*) \quad \forall s_i \in S_i$$

Where:
- $s_i^*$ is the equilibrium strategy for player $i$.
- $s_{-i}^*$ represents the equilibrium strategies of all players other than $i$.
- $u_i$ is the payoff function for player $i$.

In plain English: **"Given what everyone else is doing, I am doing the best I possibly can."**

## Core Intuition

Imagine a room full of people where everyone has made a choice. If the choices are an NE, then if you allowed anyone to change their mind (keeping others' choices fixed), they would choose to stay exactly where they are. There are **no regrets**.

Note that:
1.  **Mutual Best Response**: A Nash Equilibrium is a set of strategies where everyone is playing their best response to everyone else simultaneously.
2.  **Stability**: It's a "steady state" from which no rational, self-interested player would deviate.
3.  **Not necessarily optimal**: As seen in the Prisoner's Dilemma, an NE can be bad for everyone. It is about individual rationality, not group happiness.

## Finding Nash Equilibria

1.  **Best Response Analysis**: For each strategy of Player B, find the best move for Player A (and vice-versa). The cells where both players are doing their best are Nash Equilibria.
2.  **Iterated Deletion**: Removing dominated strategies can reveal a unique equilibrium.
3.  **Mathematical Calculation**: For continuous games (like Cournot Competition), using calculus to find where derivatives of payoff functions are zero.

## Existence
John Nash proved that every finite game (finite players and finite strategies) has **at least one** Nash Equilibrium, provided we allow for **Mixed Strategies**.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
