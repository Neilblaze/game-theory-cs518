# The Core

- **Prerequisites**: `Coalitional Games`, `Nash Equilibrium`
- **Related Notes**: `Shapley Value` | `Stability` | `Imputation`
- **Interview priority**: High (Systems design / Market design)
- **Tagged Companies**: Google, Amazon, Uber
- **Last updated**: 24-12-2025

---

## Overview

In a coalitional game, **The Core** is the set of all possible payoffs such that no subset of players (coalition) has an incentive to leave the grand coalition and form their own group. 

If a payoff distribution is in the Core, the grand coalition is **stable**. If the Core is empty, it means that no matter how you split the money, at least one group of people will always feel they are being "robbed" and will try to strike out on their own.

## Formal Definition

A payoff vector $x = (x_1, x_2, \ldots, x_n)$ is in the **Core** of a game $(N, v)$ if it satisfies two conditions:
1.  **Efficiency**: $\sum_{i \in N} x_i = v(N)$ (All the value is distributed).
2.  **Coalitional Rationality**: $\sum_{i \in S} x_i \geq v(S)$ for all $S \subseteq N$.

In other words: **Any group $S$ gets at least as much in the grand coalition as they could get by themselves.**

## Core Intuition: Preventing "Internal Revolts"

Imagine a startup with 3 founders. The company is worth $10M.
- Founder A thinks they deserve $8M.
- Founders B and C realize that if they both quit and start a new company, they are worth $5M together.
- If $x_B + x_C < 5M$, then B and C will revolt. 
- For the $10M split to be in the **Core**, every possible combination of founders must be satisfied that their "togetherness" is better than their "separateness."

## Features of the Core

- **Size**: The Core can be a single point, a large set of points, or totally empty.
- **Empty Core**: If $v(A,B) = 1, v(B,C) = 1, v(A,C) = 1$ but $v(A,B,C) = 1$. Here, the grand coalition adds no value. Any 2 people can get everything, leaving the 3rd with nothing. But then the 3rd person can offer one of the winners a better deal... leading to infinite instability.
- **Convex Games**: In games where the "Marginal contribution" of a player increases as the coalition grows, the Core is guaranteed to be non-empty and contains the `Shapley Value`.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
