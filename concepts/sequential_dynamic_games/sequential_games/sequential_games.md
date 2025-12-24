# Sequential Games

- **Prerequisites**: **Nash Equilibrium**, **Extensive Form**
- **Related Notes**: **Backward Induction** | **Subgame Perfection** | **Stackelberg Competition**
- **Interview priority**: High
- **Tagged Companies**: Google, Jane Street, Susquehanna, Meta
- **Last updated**: 24-12-2025

---

## Overview

A **Sequential Game** is a game where players make moves one after another, rather than all at once. Crucially, the player making the second move **observes** what the first player did.

This leads to a different kind of strategic thinking: **"Looking forward and reasoning backward."** You must anticipate how your opponent will react to your move *before* you make it.

## Formal Representation: Extensive Form

While simultaneous games use a matrix, sequential games use a **Game Tree** (Extensive Form).
- **Nodes**: Points where a player makes a decision.
- **Edges/Branches**: The possible actions at each node.
- **Leaves**: The final payoffs for all players.

## Core Solution: Backward Induction

To solve a sequential game, you start at the very last decision point (the "tips" of the branches):
1.  Identify what the last player will do to maximize their payoff.
2.  Go one step back to the second-to-last player. They know what the last player will do, so they choose the move that leads to their own best result.
3.  Continue until you reach the first move.

This process results in a **Subgame Perfect Equilibrium (SPE)**, which is a Nash Equilibrium that also makes sense at every point in the tree.

## Key Concepts

### 1. First-Mover Advantage
In many games (like **Stackelberg Competition**), moving first allows you to "set the stage" and force your opponent into a specific reactive position, leading to higher profits.

### 2. Second-Mover Advantage
In some games (like **Rock-Paper-Scissors** played sequentially), moving second is a massive advantage because you can perfectly counter the first player's move.

### 3. Non-Credible Threats
A sequential game reveals if a threat is actually "empty." If the tree shows that you would lose money by carrying out a threat, your opponent will ignore it.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
