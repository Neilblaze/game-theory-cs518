# Computing Equilibria (Complexity)

- **Prerequisites**: `Nash Equilibrium`, `PPAD-Completeness`, `Algorithmic Game Theory`
- **Related Notes**: `Sperner's Lemma` | `Brouwer's Fixed Point` | `P vs NP`
- **Interview priority**: High (Theory / Quantitative roles)
- **Tagged Companies**: Google Research, DeepMind, Microsoft Research
- **Last updated**: 24-12-2025

---

## Overview

While John Nash proved that a Nash Equilibrium **exists** for every finite game, he did not provide an efficient algorithm to find it. For decades, computer scientists searched for a polynomial-time algorithm, eventually discovering that finding a Nash Equilibrium is **PPAD-Complete**.

This implies that for a game with many players or large strategy spaces, computing the perfect equilibrium is effectively impossible on modern hardware. This realization changed game theory from a study of "What is the equilibrium?" to "How close can we get?"

## The Complexity Classes

1.  **P (Polynomial Time)**: Problems we can solve quickly (e.g., Shortest Path).
2.  **NP (Nondeterministic Polynomial)**: Problems where we can quickly *verify* a solution if given one (e.g., Traveling Salesperson).
3.  **PPAD**: A class between P and NP. It encompasses problems where a solution is **guaranteed** to exist but finding it is hard. 
    - *The Logic*: In an NP-complete problem, there might be no solution. In a PPAD-complete problem, there is always at least one.

## Finding the Equilibrium: Algorithms

Despite the "Hardness" of the general case, specific games can be solved:

### 1. Zero-Sum Games
Solved via **Linear Programming**. 
- Complexity: **P**.
- This is why we can "Solve" games like Chess (theoretically) or simplify Poker.

### 2. General-Sum (2 Players)
The **Lemke-Howson Algorithm** is the standard tool.
- Complexity: Worst-case **Exponential**.
- It works like the Simplex algorithm, moving along the "edges" of the strategy polytopes.

### 3. Many Players
Computation becomes extremely difficult. We often use **No-Regret Learning** or **Self-Play** to "approximate" the result over millions of iterations.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
