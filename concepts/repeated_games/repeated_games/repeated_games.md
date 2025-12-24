# Repeated Games

- **Prerequisites**: **Nash Equilibrium**, **Discounting / Time Value of Money**
- **Related Notes**: **Folk Theorem** | **Trigger Strategies** | **Cooperaton**
- **Interview priority**: High
- **Tagged Companies**: Google, Meta, Jane Street (Market making context)
- **Last updated**: 24-12-2025

---

## Overview

A **Repeated Game** is a game consisting of some fixed number of repetitions of a base game (the "Stage Game"). Repeated games are the core of how society builds **Trust** and **Coordination** in the absence of a central law.

The key difference from a one-shot game is that players can condition their future behavior on what happened in the past, allowing for **Rewards** and **Punishments**.

## Finitely vs. Infinitely Repeated

1.  **Finitely Repeated**: The game is played $N$ times.
    - If the stage game has a unique Nash Equilibrium (like Prisoner's Dilemma), the **Backward Induction** logic says that players will defect in the last round. Knowing this, they defect in the second-to-last... and eventually, they defect in every round.
2.  **Infinitely Repeated**: The game has no fixed end, or a probability $p$ of ending each round.
    - Since there is no "last round," the backward induction logic fails. Cooperation becomes possible because the "Future Value of Cooperation" can outweigh the "Current Gain of Betrayal."

## Key Formulas

### The Discount Factor ($\delta$)
To compare money today with money tomorrow, we use $\delta \in (0, 1)$.
Total Payoff = $P_0 + \delta P_1 + \delta^2 P_2 + \ldots$

For cooperation to be stable, the gain from defecting **once** must be less than the lost future value of the cooperative relationship.

## The Folk Theorem

The **Folk Theorem** states that if players are sufficiently patient ($\delta$ is high enough), *any* outcome that is better for everyone than the worst-case Nash Equilibrium can be sustained as a stable equilibrium in the infinitely repeated game.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
