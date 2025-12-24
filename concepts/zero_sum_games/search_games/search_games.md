# Search Games

- **Prerequisites**: `Zero-Sum Games`, `Mixed Strategy Equilibrium`
- **Related Notes**: `Pursuit-Evasion Games` | `Princess and Monster`
- **Interview priority**: Medium
- **Tagged Companies**: Defense contractors, Cybersecurity firms
- **Last updated**: 24-12-2025

---

## Overview

A **Search Game** is a zero-sum game where a **Searcher** tries to locate a **Hider** in a given space (a set of boxes, a graph, or a continuous area).
- The Hider can be **Static** (hidden in one spot forever) or **Mobile** (moving to avoid the searcher).
- The "Payoff" is usually the **Time to Capture**. The Searcher wants to minimize it; the Hider wants to maximize it.

## Key Types

### 1. Discrete Search
The Hider is in one of $n$ boxes. The Searcher chooses boxes to open. If the Hider can move between boxes while the Searcher is busy, the game becomes significantly harder.

### 2. The Princess and the Monster
A classic mobile search game on a graph or in a room. The Searcher (Monster) and Hider (Princess) move with a speed limit. Because they don't know each other's current position, the optimal strategy for both is to follow a **Randomized Loop** that covers the space evenly.

### 3. Star Search
Searching for something on several rays emerging from a single point. (e.g., searching for a lost hiker in a forest of trails).

## The Core Solution: Maximum Entropy

For the Hider, the optimal strategy is to be as "Unpredictable" as possible. Mathematically, this often means choosing a location or path that maximizes the **Entropy** of the Searcher's beliefs. 
For the Searcher, the optimal strategy is to "Sweep" the space such that no matter where the Hider is, the expected time to find them is the same.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
