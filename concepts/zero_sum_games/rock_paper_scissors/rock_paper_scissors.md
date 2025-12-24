# Rock-Paper-Scissors

- **Prerequisites**: `Zero-Sum Games`, `Mixed Strategy Equilibrium`
- **Related Notes**: `Matching Pennies` | `Cycle Logic`
- **Interview priority**: High (Conceptual)
- **Tagged Companies**: Meta, Google (as a test for simple AI)
- **Last updated**: 24-12-2025

---

## Overview

**Rock-Paper-Scissors (RPS)** is the quintessential cyclic zero-sum game. It expands the logic of **Matching Pennies** from two strategies to three, creating a non-transitive "circle" of dominance.

## The Payoff Matrix

| | Bob: R | Bob: P | Bob: S |
| :--- | :---: | :---: | :---: |
| **Alice: R** | (0, 0) | (-1, 1) | (1, -1) |
| **Alice: P** | (1, -1) | (0, 0) | (-1, 1) |
| **Alice: S** | (-1, 1) | (1, -1) | (0, 0) |

- **Non-Transitivity**: $R > S$, $S > P$, $P > R$.
- **Symmetry**: The game is perfectly balanced.

## The Solution: Nash Equilibrium

The unique Nash Equilibrium is $(1/3, 1/3, 1/3)$ for both players.
- Any pure strategy is easily beaten.
- Any biased mixed strategy (e.g., playing Rock 50% of the time) can be exploited by an opponent playing Paper more often.

## Beyond the Math: Psychology and Exploitation

While the game theory solution is simple (randomize), humans are notoriously bad at being random.
- **Winner's Bias**: Players who win a round are likely to play the same move again.
- **Loser's Bias**: Players who lose a round are likely to "cycle forward" to the move that would have beaten their opponent's last move.

This makes RPS a popular "Toy Problem" for training AI to detect patterns in human behavior.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
