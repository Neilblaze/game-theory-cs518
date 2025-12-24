# Load-Balancing Games

- **Prerequisites**: **Nash Equilibrium**, **Congestion Games**
- **Related Notes**: **Price of Anarchy** | **Routing Games** | **Potential Games**
- **Interview priority**: High (Systems / Infra roles)
- **Tagged Companies**: Google, AWS, Microsoft (Azure), Cloudflare, Netflix
- **Last updated**: 24-12-2025

---

## Overview

A **Load-Balancing Game** is a game where rational agents choose between several servers (or processors) to execute their tasks. Each agent wants to minimize their own completion time, but the processing time on each server depends on the total number of tasks assigned to it.

This is a specific, discrete version of a **Congestion Game**. It provides the mathematical foundation for distributed computing systems and cloud-based task scheduling.

## Formal Definition

A load-balancing game consists of:
- **Players**: $n$ tasks (or creators of tasks).
- **Resources**: $m$ machines/servers, each with a speed $s_j$.
- **Cost Function**: The cost for a player assigned to machine $j$ is the **Load** on that machine:
  $$L_j = \frac{\sum \text{sizes of tasks on machine } j}{s_j}$$

Each player chooses a machine $j$ to minimize $L_j$.

## Core Intuition: The Grocery Store Analogy

Imagine you are at a grocery store with 10 checkout lines.
- You look at the length of each line.
- You pick the shortest one.
- But everyone else is doing the same thing.
- If everyone spots a single "fast" cashier, they all rush to that line, making it the slowest line in the store. 
- A **Nash Equilibrium** is reached when moving to any other line would not save you any time.

## Key Theoretical Results

1.  **Pure Nash Equilibrium**: Like all congestion games, a pure strategy Nash Equilibrium always exists.
2.  **Convergence**: Simple "Best Response" dynamics (players switching to the fastest server one-by-one) always converge to the equilibrium.
3.  **Efficiency (PoA)**: While the Nash equilibrium is stable, it isn't always efficient. For example, if machines have different speeds, selfish agents might over-utilize the fast machine, leading to a higher total completion time than a centralized scheduler would achieve.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
