# Infinitely Repeated Games

- **Prerequisites**: **Repeated Games**, **Discounting**
- **Related Notes**: **Subgame Perfect Equilibrium** | **Trigger Strategies** | **Sustainability**
- **Interview priority**: High
- **Tagged Companies**: Companies with long-term partnerships (Apple/Intel, etc.)
- **Last updated**: 24-12-2025

---

## Overview

An **Infinitely Repeated Game** is a game that is played over and over again with no fixed end date. Mathematically, it is often modeled as a game that concludes in each round with a fixed small probability $(1-p)$.

This lack of an end-date is the "Secret Sauce" of cooperation. Because there is no "Last Move" to work back from (**Backward Induction fails**), players can maintain cooperation indefinitely by promising to punish defectors in the future.

## Key Theoretical Result: The Folk Theorem

The most important result for infinitely repeated games is the **Folk Theorem**. It states that *almost any* outcome that is "Better for everyone" than the worst-case Nash Equilibrium can be achieved if players are patient enough. 

In other words: **Infinite repetition makes the set of possible equilibria huge.**

## Equilibrium Requirements

For a strategy (like cooperation) to be an equilibrium in an infinite game, it must satisfy:
1.  **Nash Equilibrium**: No one wants to change their plan today.
2.  **Subgame Perfection**: The threats of punishment must be **Credible**. (e.g., If I say I will punish you, I must actually want to do it when the time comes).

## Common Strategy Classes

- **Memoryless Strategies**: You only care what happened in the very last round (e.g., **Tit-for-Tat**).
- **History-Dependent**: You care about the entire sequence of play (e.g., **Grim Trigger**).
- **Forgiving Strategies**: You punish for a while and then try to return to cooperation (e.g., **Tit-for-Two-Tats**).

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
