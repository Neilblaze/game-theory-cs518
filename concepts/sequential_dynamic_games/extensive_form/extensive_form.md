# Extensive Form

- **Prerequisites**: **Sequential Games**, **Game Theory Basics**
- **Related Notes**: **Subgame Perfect Equilibrium** | **Imperfect Information** | **Backward Induction**
- **Interview priority**: High (Technical)
- **Tagged Companies**: Google, Jane Street, Susquehanna
- **Last updated**: 24-12-2025

---

## Overview

The **Extensive Form** is the mathematical way to represent games that involve a sequence of moves. While the Normal Form (matrix) is great for "everyone acts at once," the Extensive Form uses a **Decision Tree** to map out who knows what and when.

## Components of an Extensive Form Game

1.  **Players**: $1, 2, \ldots, n$.
2.  **The Game Tree**: A directed tree where each non-leaf node belongs to a player.
3.  **Actions**: The labels on the edges coming out of a node.
4.  **Information Sets**: A set of nodes for a player where they **cannot distinguish** which node they are currently at (Imperfect Information).
5.  **Nature**: A special "Pseudo-Player" that makes random moves (e.g., flipping a coin or dealing cards).
6.  **Payoffs**: A vector of numbers at each leaf, one for each player.

## Perfect vs. Imperfect Information

*   **Perfect Information**: Every information set contains exactly one node. You always know exactly what has happened before your move (e.g., Chess).
*   **Imperfect Information**: Some information sets contain multiple nodes. You know it's your turn, but you don't know exactly what move your opponent made (e.g., Poker, or a simultaneous game represented in a tree).

## Strategy in Extensive Form

A **Strategy** in extensive form is not just a single move. It is a **complete plan of action** that specifies what the player will do at *every* possible node they might reach, even nodes they don't expect to reach.

## Subgames

A **Subgame** is a part of the tree that can be treated as a standalone game. It must:
- Begin at a single node.
- Include all of that node's descendants.
- Not "cut through" any information sets.

Solving every subgame using **Nash Equilibrium** gives us the **Subgame Perfect Equilibrium (SPE)**.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
