# Matching Pennies

- **Prerequisites**: `Zero-Sum Games`, `Mixed Strategy Equilibrium`
- **Related Notes**: `Rock-Paper-Scissors` | `Information Sets`
- **Interview priority**: High (Quant/Trader roles)
- **Tagged Companies**: Optiver, Flow Traders, Susquehanna
- **Last updated**: 24-12-2025

---

## Overview

**Matching Pennies** is the simplest possible zero-sum game that **requires a mixed strategy**. It models pure conflict where one player wants to coordinate (match) and the other wants to decoordinate (differ).

It is the "Building Block" for understanding why randomization is necessary in competitive environments.

## The Payoff Matrix

| | Bob: Heads | Bob: Tails |
| :--- | :---: | :---: |
| **Alice: Heads** | (1, -1) | (-1, 1) |
| **Alice: Tails** | (-1, 1) | (1, -1) |

- **Alice (The Matcher)**: Wins (+1) if the pennies match (HH or TT).
- **Bob (The Mismatcher)**: Wins (+1) if the pennies differ (HT or TH).

## Why There Is No Pure Nash Equilibrium

If Alice plays Heads:
- Bob's best response is Tails.
If Bob plays Tails:
- Alice's best response is Tails.
If Alice plays Tails:
- Bob's best response is Heads.
If Bob plays Heads:
- Alice's best response is Heads.

The game is a **Cycle**. If either player is predictable, the other can exploit them for a guaranteed win.

## The Solution: Mixed Strategy

The only Nash Equilibrium is for both players to play **Heads 50% of the time and Tails 50% of the time**.
- At this point, the expected payoff for both is **0**.
- Neither player can improve their result by changing their probabilities (they are indifferent).

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
