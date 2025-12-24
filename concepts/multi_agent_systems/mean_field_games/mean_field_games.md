# Mean-Field Games (MFG)

- **Prerequisites**: **Stochastic Games**, **Partial Differential Equations (PDEs)**
- **Related Notes**: **Population Games** | **Large Scale Systems** | **Social Dynamics**
- **Interview priority**: Low (Except for Quantitative Finance or Advanced Research)
- **Tagged Companies**: Hedge Funds, Central Banks, Google Research.
- **Last updated**: 24-12-2025

---

## Overview

**Mean-Field Games (MFG)** study strategic decision-making in large populations of small, identical agents. The key assumption is that any single agent's impact on the system is negligible, but the **aggregate** behavior of the population (the "Mean Field") significantly affects each agent's rewards and transitions.

It is the game-theoretic equivalent of **Statistical Mechanics** in physics. Instead of modeling $10^6$ separate agents, we model a single "Representative Agent" interacting with the "Density" of the whole population.

## The Mathematical Framework

An MFG is typically described by two coupled equations:
1.  **Hamilton-Jacobi-Bellman (HJB) Equation**: Describes how the representative agent optimizes their behavior given the current population density. (Backward in time).
2.  **Fokker-Planck (Kolmogorov) Equation**: Describes how the population density evolves given the agents' optimal behavior. (Forward in time).

The solution is a **Fixed Point** where the behavior predicted by the first equation generates the density used in the second.

## Core Intuition: The Commuting Analogy

Imagine a million people driving to work.
- You don't care what "Driver #492,831" is doing.
- You only care about the **Density of Traffic** on the highway.
- If the density is high, the "Fitness" of the highway drops, and you might switch to a side road.
- But if *everyone* switches to the side road, the density there rises...
- The Mean-Field Equilibrium is the steady-state flow of traffic across the entire city.

## Advantages of MFG

- **Scalability**: While normal stochastic games become impossible to solve with more than ~10 agents, MFG actually becomes **more accurate** as the number of agents goes to infinity.
- **Micro-to-Macro**: It allows researchers to predict macro-scale social trends (like wealth inequality or market crashes) starting from simple micro-scale individual incentives.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
