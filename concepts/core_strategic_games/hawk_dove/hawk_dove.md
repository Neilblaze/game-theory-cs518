# Hawk-Dove Game

- **Prerequisites**: `Anti-coordination Games`, `Evolutionary Game Theory`
- **Related Notes**: `Evolutionary Stable Strategies` | `Game of Chicken`
- **Interview priority**: Important (for Research/Quant roles)
- **Tagged Companies**: DeepMind, OpenAI, Citadel
- **Last updated**: 24-12-2025

---

## Overview

The **Hawk-Dove Game** is the fundamental model of **Evolutionary Game Theory**. It explains how different behaviors (aggressive vs. passive) can coexist within a population. Originally developed to model animal conflicts over resources (like food or mates), it has direct applications in economics, international relations, and multi-agent AI.

The game demonstrates that while aggression (Hawk) can be highly rewarding, too much aggression in a population leads to mutual destruction, creating space for more passive strategies (Dove).

## Formal Definition

**Definition**: A contest over a resource of value $V$, where conflict incurs a cost $C$.

### Mathematical Formulation

Players choose between two strategies:
1.  **Hawk ($H$)**: Aggressive, fights until injured or the opponent retreats.
2.  **Dove ($D$)**: Passive, retreats immediately if threatened, or shares if the opponent is also a Dove.

Payoff Matrix:

|           | Hawk | Dove |
|-----------|------------|------------|
| **Hawk**  | $\frac{V-C}{2}$ | $V$ |
| **Dove**  | 0     | $\frac{V}{2}$ |

Where we usually assume **$C > V$** (the cost of a fight is greater than the value of the resource).

## Core Intuition

*   **If you are a Hawk** in a world of Doves, you win everything.
*   **If you are a Hawk** in a world of Hawks, you spend all your time fighting and getting injured.
*   **If you are a Dove** in a world of Hawks, you get nothing but stay safe.

The game is an **anti-coordination game**. If your opponent is a Hawk, you'd rather be a Dove. If your opponent is a Dove, you'd rather be a Hawk.

## Evolutionary Stable Strategy (ESS)

The most important concept in this game is the **ESS**. 
- If $V > C$, being a Hawk is a dominant strategy (everyone fights).
- If $C > V$, there is no pure ESS. The stable state is a **mixed population** where a certain percentage of individuals are Hawks and others are Doves.

The stable proportion of Hawks ($p$) is:
$$p = \frac{V}{C}$$

At this point, the expected fitness of a Hawk equals the expected fitness of a Dove, so neither can evolve to displace the other.

## Key Insights

1.  **Frequency-Dependent Selection**: The success of a strategy depends on how common it is in the population.
2.  **The Cost of Aggression**: In societies or systems where conflict is very expensive, we expect to see more "Dove-like" behavior or conventions to avoid fighting.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
