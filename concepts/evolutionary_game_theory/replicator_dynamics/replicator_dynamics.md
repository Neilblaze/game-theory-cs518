# Replicator Dynamics

- **Prerequisites**: **Evolutionary Game Theory**, **Differential Equations**
- **Related Notes**: **ESS** | **Population Games** | **Stability**
- **Interview priority**: Low (unless specializing in Dynamics or Bio-computing)
- **Tagged Companies**: Research labs, HFT firms (modeling strategy decay).
- **Last updated**: 24-12-2025

---

## Overview

**Replicator Dynamics** is the mathematical framework that describes how the distribution of strategies in a population changes over time. It assumes a simple, intuitive rule: **Strategies that perform better than the population average will grow in frequency, while those that perform worse will shrink.**

It bridging the gap between static game theory (Nash Equilibrium) and biology (Natural Selection).

## The Replicator Equation

For a population where $x_i$ is the frequency of strategy $i$:

$$\dot{x_i} = x_i \cdot [f_i(x) - \bar{f}(x)]$$

Where:
- $\dot{x_i}$: The rate of change of strategy $i$.
- $f_i(x)$: The fitness (expected payoff) of strategy $i$ given the current population mix.
- $\bar{f}(x)$: The weighted average fitness of the entire population ($\sum x_j f_j(x)$).

## Key Properties

1.  **Selection**: The term $[f_i(x) - \bar{f}(x)]$ acts as the selection pressure. If you are doing better than average, your growth rate is positive.
2.  **Fixed Points**: The dynamics stop moving ($\dot{x_i} = 0$) when:
    - Only one strategy remains ($x_i = 1$).
    - All remaining strategies have exactly the same fitness. (This is the definition of a Nash Equilibrium).
3.  **Stability**: A fixed point is **Asymptotically Stable** if the population returns to it after a small perturbation. This is closely related to the concept of **Evolutionarily Stable Strategies (ESS)**.

## Why it Matters in CS/AI

Replicator dynamics is used to model **Multi-Agent Learning**. If agents learn by imitating successful peers, their collective behavior often follows replicator dynamics. It helps AI researchers understand if their multi-agent systems will converge to a stable state or cycle forever (like in Rock-Paper-Scissors).

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
