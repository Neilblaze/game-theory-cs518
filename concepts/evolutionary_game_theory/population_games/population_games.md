# Population Games

- **Prerequisites**: **Evolutionary Game Theory**, **Nash Equilibrium**
- **Related Notes**: **Congestion Games** | **Replicator Dynamics** | **Social Norms**
- **Interview priority**: Medium (Behavioral Economics / Sociology)
- **Tagged Companies**: Companies modeling large-scale user behavior (Meta, Uber, Netflix).
- **Last updated**: 24-12-2025

---

## Overview

A **Population Game** is a game played by a massive, anonymous, and continuous number of players (a "continuum"). Unlike standard game theory where you worry about what "Player A" is doing, here you only care about the **Frequencies** of each strategy in the population.

This models scenarios where you are just "one of many"—like choosing which side of the road to drive on, which social network to join, or whether to wear a tie to a wedding.

## Main Characteristics

1.  **Mass Action**: Individual players have zero "Market Power." Your single choice doesn't change the payoffs for anyone else.
2.  **Anonymity**: It doesn't matter *who* plays a strategy, only *how many* people play it.
3.  **Payoff Functions**: The payoff for a strategy $i$ is a function $F_i(x)$, where $x$ is the vector of population frequencies.

## The Concept of Nash Equilibrium in Populations

In a population game, a distribution $x^*$ is a Nash Equilibrium if everyone is playing a "Best Response" to the current distribution. 
**Equivalence**: For any strategies $i$ and $j$ that are currently being played ($x_i, x_j > 0$), their payoffs must be equal. If Strategy $i$ paid more than Strategy $j$, people would switch, and the population wouldn't be in equilibrium.

## Dynamics: How Populations Move

Standard game theory is static (find the equilibrium and stop). Population games are almost always **Dynamic**. We use **Revision Protocols** to describe how players switch:
- **Imitation**: "I'll switch to whatever my more successful neighbor is doing."
- **Best Response**: "I'll switch to whatever strategy currently has the highest payoff."
- **Comparison**: "I'll switch if I see another strategy is performing better than mine."

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
