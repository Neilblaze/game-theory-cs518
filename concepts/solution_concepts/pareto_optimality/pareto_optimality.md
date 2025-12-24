# Pareto Optimality

- **Prerequisites**: `Utility Theory`, `Nash Equilibrium`
- **Related Notes**: `Efficiency` | `Kaldor-Hicks Efficiency` | `Social Choice`
- **Interview priority**: High (Core Concept)
- **Tagged Companies**: All (Economics/Product context)
- **Last updated**: 24-12-2025

---

## Overview

**Pareto Optimality** (or Pareto Efficiency) is a measure of social efficiency. An outcome is Pareto optimal if there is **no other outcome** that makes at least one player better off without making any other player worse off.

It is important to note that Pareto optimality **does not imply fairness**. A situation where one person has everything and everyone else has nothing can be Pareto optimal (because you can't give to the others without taking from the one).

## The Definition

An allocation $X$ is Pareto optimal if for any other allocation $Y$:
- If $u_i(Y) > u_i(X)$ for some player $i$,
- Then there must be some player $j$ such that $u_j(Y) < u_j(X)$.

## Pareto Optimality vs. Nash Equilibrium

One of the most profound lessons in game theory is that **Nash Equilibria are often NOT Pareto optimal.**
The **Prisoner's Dilemma** is the classic example:
- Nash Equilibrium: (Defect, Defect) -> Payoff (1, 1).
- Beneficial State: (Cooperate, Cooperate) -> Payoff (3, 3).
- Since (3, 3) is better for *both* than (1, 1), the Nash Equilibrium is Pareto **inefficient**.

## Pareto Improvement

A **Pareto Improvement** is a change that makes at least one person better off without hurting anyone else. A state is Pareto Optimal when no more Pareto improvements are possible.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
