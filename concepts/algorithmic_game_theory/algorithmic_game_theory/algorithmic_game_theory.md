# Algorithmic Game Theory

- **Prerequisites**: **Nash Equilibrium**, **CS Complexity (P vs NP)**
- **Related Notes**: **PPAD Complexity** | **Mechanism Design** | **Price of Anarchy**
- **Interview priority**: High (Technical/DeepMind context)
- **Tagged Companies**: Google, Meta, Microsoft Research, DeepMind
- **Last updated**: 24-12-2025

---

## Overview

**Algorithmic Game Theory (AGT)** is the intersection of Computer Science and Strategy. It asks two fundamental questions:
1.  **Computational Complexity**: How hard is it to find an equilibrium? (Is it even possible for a computer in a reasonable time?)
2.  **Algorithmic Design**: How do we design rules (mechanisms) such that selfish players are guided toward a "good" computational result?

## The Complexity of Nash: PPAD

In classical CS, we care about **P** (can solve) vs **NP** (can verify). But Nash Equilibrium is special. Since John Nash proved an equilibrium *always* exists, it's not a "Yes/No" problem (NP). It's a "Find the point" problem.

This led to the creation of the **PPAD** complexity class.
- **Result**: Finding a Nash Equilibrium for 2 or more players is **PPAD-Complete**.
- **Meaning**: We believe there is no polynomial-time algorithm to find a Nash Equilibrium for large, general games. This implies that in very complex real-world systems, "Perfect Rationality" might be computationally impossible.

## Key AGT Concepts

### 1. The Price of Anarchy (PoA)
Quantifies the inefficiency of decentralization. 
$$PoA = \frac{\text{Social Cost of Worst Nash Equilibrium}}{\text{Optimal Social Cost}}$$
It tells us how much "value" we lose by letting people be selfish instead of having a dictator.

### 2. Truthful Mechanisms (Algorithmic)
Designing algorithms where the input is provided by strategic agents. 
- **Goal**: Make "Truth-telling" the dominant strategy while keeping the algorithm's running time low.
- **Example**: A Google Ad auction must happen in milliseconds. It must be both "Game Theoretically Robust" and "Algorithmically Fast."

### 3. VCG Mechanism (Computation Limit)
The VCG mechanism is theoretically perfect (truthful and efficient), but calculating the "Social Optimum" is often **NP-Hard**. Therefore, practical AGT often uses **Approximation Mechanisms** that are 99% efficient but millions of times faster.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
