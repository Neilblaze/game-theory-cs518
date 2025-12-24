# Evolutionary Games

- **Prerequisites**: `Nash Equilibrium`, `Probability Theory`
- **Related Notes**: `Evolutionarily Stable Strategies` | `Replicator Dynamics` | `Hawk-Dove Game`
- **Interview priority**: Medium (Biology/Simulation context)
- **Tagged Companies**: DeepMind, OpenAI (Multi-agent training)
- **Last updated**: 24-12-2025

---

## Overview

**Evolutionary Game Theory (EGT)** moves the focus from "Rational Individuals" to "Large Populations." Instead of players sitting down to think about their best move, we imagine a population where individuals are pre-programmed with a specific strategy. 

Strategies that lead to higher payoffs (biological fitness or profit) result in those individuals reproducing more (or being copied more). Over time, the distribution of strategies in the population changes. 

## Key Differences from Standard Game Theory

1.  **No Rationality Required**: Players don't need to be smart; they just need to survive and replicate.
2.  **Dynamics vs. Statics**: Standard game theory looks for an equilibrium point. EGT looks at the **Process** of how the population reaches that point.
3.  **Stability**: We look for strategies that are resistant to "invaders" (Mutation).

## Core Concepts

### 1. Fitness (Payoff)
In EGT, the "Payoff" is usually fitness—the rate of growth of a strategy. If $f(A)$ is the fitness of strategy $A$, then the frequency of $A$ in the population $x_A$ evolves according to how much better $f(A)$ is compared to the average fitness of the whole population.

### 2. Evolutionarily Stable Strategy (ESS)
A strategy is an **ESS** if, when most members of a population adopt it, no small group of "mutants" (playing a different strategy) can invade and take over.

### 3. Replicator Dynamics
A system of differential equations that describes how the proportions of different strategies in a population change over time.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
