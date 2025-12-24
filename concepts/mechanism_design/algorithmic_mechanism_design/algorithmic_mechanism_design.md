# Algorithmic Mechanism Design

- **Prerequisites**: **Mechanism Design**, **Computational Complexity**, **VCG Mechanism**
- **Related Notes**: **Incentive Compatibility** | **Computational Efficiency** | **Approximation Algorithms**
- **Interview priority**: High (Systems Design / Distributed Systems)
- **Tagged Companies**: Google, Amazon, Microsoft, Blockchain platforms.
- **Last updated**: 24-12-2025

---

## Overview

**Algorithmic Mechanism Design (AMD)** is the intersection of mechanism design and algorithm design. While classical mechanism design asks "What rules make people tell the truth?", AMD adds a second constraint: "Can we compute the outcome efficiently?"

This field was pioneered by Noam Nisan and Amir Ronen in the late 1990s and is essential for designing large-scale systems like ad auctions, cloud resource allocation, and blockchain protocols.

## The Two Goals

1.  **Incentive Compatibility**: The mechanism should make it a dominant strategy for agents to report their true preferences.
2.  **Computational Efficiency**: The mechanism should run in polynomial time (not exponential).

**The Tension**: Many incentive-compatible mechanisms (like VCG) require solving NP-hard optimization problems. AMD seeks mechanisms that achieve both goals simultaneously.

## Key Concepts

### 1. Strategyproof Approximation
If we can't compute the exact optimal allocation, can we compute an approximation that's still strategyproof?

**Example**: In a combinatorial auction, finding the optimal allocation is NP-hard. But we can design a mechanism that:
- Finds a 2-approximation to the optimal social welfare.
- Is still strategyproof.
- Runs in polynomial time.

### 2. The Revelation Principle (Computational Version)
The classical revelation principle says we can focus on truthful direct mechanisms. AMD extends this: we can focus on truthful mechanisms that are **computationally efficient**.

### 3. Monotonicity (DSIC)
A mechanism is **Dominant Strategy Incentive Compatible (DSIC)** if truthfulness is a dominant strategy. For computational mechanisms, we need the allocation rule to be **monotone**: if you increase your bid, you can't lose.

## Classic Results

### The Nisan-Ronen Theorem (1999)
For the **Shortest Path Problem** with selfish edges:
- Each edge is owned by a selfish agent who reports a cost.
- We want to find the shortest path and pay the edges fairly.
- **Result**: The VCG mechanism is strategyproof and computes the optimal path in polynomial time.

### Impossibility Results
For many problems (like combinatorial auctions with general valuations), there is **no** polynomial-time mechanism that is both strategyproof and achieves a good approximation ratio.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
