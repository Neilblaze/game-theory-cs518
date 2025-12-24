# Coalitional Games

- **Prerequisites**: `Cooperative Games`, `Utility Theory`
- **Related Notes**: `The Core` | `Shapley Value` | `Fair Division`
- **Interview priority**: Medium
- **Tagged Companies**: Companies with supply chain or M&A focus.
- **Last updated**: 24-12-2025

---

## Overview

A **Coalitional Game** (or Cooperative Game) focuses on what groups of players can achieve together, rather than what individuals do against each other. 

In these games, we assume that players can communicate, make binding agreements, and pool their resources to create a "social surplus." The question is not "How do I play?", but **"How should we split the prize?"**

## Formal Definition

A coalitional game is defined by $(N, v)$, where:
- $N$ is the set of $n$ players.
- $v: 2^N \rightarrow \mathbb{R}$ is the **Characteristic Function**, which assigns a value $v(S)$ to every possible subset (coalition) $S \subseteq N$.

$v(S)$ represents the total payoff that the members of $S$ can guarantee for themselves by working together, regardless of what the players in $N \setminus S$ do.

## Key Properties

1.  **Superadditivity**: $v(S \cup T) \geq v(S) + v(T)$ for any two disjoint sets $S$ and $T$. This means there is always a "Synergy" from working together—the whole is greater than or equal to the sum of its parts.
2.  **Grand Coalition**: The coalition containing all players $N$. In superadditive games, the grand coalition is the most efficient state.

## Core Questions

1.  **Stability**: Is there a way to split $v(N)$ such that no smaller coalition $S$ has an incentive to break away? (See `The Core`).
2.  **Fairness**: Is there a way to split $v(N)$ based on each player's actual contribution? (See `Shapley Value`).

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
