# Computing Nash Equilibria

- **Prerequisites**: **Nash Equilibrium**, **Computational Complexity**, **PPAD**
- **Related Notes**: **Lemke-Howson Algorithm** | **Support Enumeration** | **Fixed Point Computation**
- **Interview priority**: Medium (Research / Theoretical CS)
- **Tagged Companies**: Google Research, Microsoft Research, DeepMind.
- **Last updated**: 24-12-2025

---

## Overview

**Computing Nash Equilibria** is the algorithmic problem of finding a Nash Equilibrium given a game's description. While Nash's Theorem (1950) guarantees that every finite game has at least one equilibrium, actually finding it is computationally challenging.

This is one of the most important open problems in algorithmic game theory, with deep connections to complexity theory and practical applications in AI.

## Complexity Results

### PPAD-Completeness (2006)
Daskalakis, Goldberg, and Papadimitriou proved that finding a Nash Equilibrium in a general 2-player game is **PPAD-Complete**.

**What this means**:
- It's unlikely to be solvable in polynomial time.
- But it's also unlikely to be NP-hard (because a solution is guaranteed to exist).
- PPAD (Polynomial Parity Arguments on Directed graphs) is a complexity class for "total search problems."

### Special Cases with Polynomial Algorithms

1.  **Zero-Sum Games**: Linear Programming (polynomial time).
2.  **2×2 Games**: Closed-form solution (trivial).
3.  **Symmetric Games**: Support enumeration can be efficient.
4.  **Potential Games**: Best-response dynamics converge.

## Algorithms for Computing Nash Equilibria

### 1. Support Enumeration
**Idea**: Guess which strategies each player will use with positive probability (the "support"), then solve a system of linear equations.

**Complexity**: Exponential in the worst case (must try all possible supports).

### 2. Lemke-Howson Algorithm (1964)
**Idea**: A pivoting algorithm similar to the Simplex method. Follows a path on the polytope of mixed strategies.

**Complexity**: Exponential in the worst case, but often fast in practice.

### 3. Fictitious Play
**Idea**: Players iteratively best-respond to the empirical distribution of their opponent's past plays.

**Convergence**: Guaranteed for zero-sum games, but can cycle in general games.

### 4. Regret Minimization (CFR)
**Idea**: Use no-regret learning algorithms. Over time, the average strategy profile converges to a Nash Equilibrium.

**Application**: This is how modern Poker AIs (Libratus, Pluribus) compute approximate equilibria in massive games.

## Approximate Equilibria

Since exact computation is hard, we often settle for **ε-Nash Equilibria**:
- A strategy profile where no player can improve their payoff by more than ε by deviating.

**Result**: There exist polynomial-time algorithms for finding ε-Nash equilibria for constant ε (e.g., ε = 0.5).

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
