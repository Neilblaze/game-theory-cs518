# Subgame Perfect Equilibrium

- **Prerequisites**: `Nash Equilibrium`, `Extensive-Form Games`
- **Related Notes**: `Backward Induction` | `Sequential Games` | `Credible Threats`
- **Interview priority**: High (Strategic/System Design)
- **Tagged Companies**: Google, Meta, Jane Street
- **Last updated**: 24-12-2025

---

## Overview

**Subgame Perfect Equilibrium (SPE)** is a refinement of the Nash Equilibrium for sequential games. While a standard Nash Equilibrium only requires that strategies be best responses at the start of the game, an SPE requires that strategies remain optimal at **every possible decision point** (subgame) throughout the game.

The primary purpose of SPE is to eliminate **non-credible threats**—promises or threats that a rational player would not actually carry out if they were actually reached in the course of play.

## Formal Definition

**Definition**: A strategy profile is a Subgame Perfect Equilibrium if it constitutes a Nash Equilibrium in every subgame of the original game.

### What is a Subgame?
A subgame is a part of a game that:
1.  Starts at a single node (not a set of nodes).
2.  Contains all nodes that are successors to that starting node.
3.  Does not "break" any information sets.

## Core Intuition: The Power of Credibility

In a sequential game, Player 1 makes a move, then Player 2 reacts. Player 2 might try to influence Player 1 by saying, *"If you do X, I will do Y, which will hurt us both!"*
*   If doing Y also hurts Player 2, then the threat is **not credible**.
*   A rational Player 1 knows that if they actually do X, Player 2 will choose the move that is best for them at *that* moment, ignoring the previous threat.

**Subgame Perfect Equilibrium assumes everyone will act rationally in the future, regardless of what happened in the past.**

## Solving for SPE: Backward Induction

The standard method for finding an SPE in a finite game of perfect information is **Backward Induction**:
1.  Go to the very last decision points in the game tree.
2.  Determine the optimal move for the player at those nodes.
3.  Replace those nodes with the resulting payoffs.
4.  Move one step backward in time and repeat the process for the next player.
5.  Continue until you reach the start of the game.

## Key Insights

*   **Robustness**: SPE is a more "believable" equilibrium than Nash because it accounts for the sequential nature of choices.
*   **Information Matter**: In games of **imperfect information** (where you don't know what others did previously), SPE becomes more complex and leads to concepts like **Perfect Bayesian Equilibrium**.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
