# Folk Theorem

- **Prerequisites**: **Infinitely Repeated Games**, **Nash Equilibrium**
- **Related Notes**: **Cooperaton** | **Trigger Strategies** | **Sustainability**
- **Interview priority**: Medium (Theory)
- **Tagged Companies**: Research-heavy firms (Google DeepMind, Microsoft Research)
- **Last updated**: 24-12-2025

---

## Overview

The **Folk Theorem** is not a single theorem but a whole class of results in game theory. It is named "Folk" because the result was common knowledge among mathematicians long before someone (Aumann, Rubinstein, and others) finally proved it formally.

## The Core Concept

The theorem states that in an **Infinitely Repeated Game**, nearly *any* feasible and individually rational outcome can be sustained as a **Nash Equilibrium**, provided the players are **patient enough** (i.e., they have a high enough discount factor $\delta$).

### What does this mean?
- **Feasible**: An outcome that is physically possible given the payoffs (e.g., if the highest payoff in a game is 10, then "everyone gets 100" is not feasible).
- **Individually Rational**: Every player gets at least as much as they could get by themselves if everyone else was trying to hurt them (their "Minmax payoff").

## Why it is Revolutionary

In a one-shot game, we are often stuck in a bad equilibrium (like mutual defection). The Folk Theorem tells us that **the presence of the future** unlocks a massive menu of cooperative possibilities.

However, it also tells us that there are **infinitely many equilibria**. This is a problem for economists because if "anything can happen," it is hard to predict *what* will happen.

## Necessary Conditions

For the Folk Theorem to work:
1.  **Infinite Horizon**: No known end-date.
2.  **Patience ($\delta \to 1$)**: Players must value the future almost as much as the present.
3.  **Perfect Monitoring**: Players must be able to see exactly what others did in previous rounds to punish them if necessary.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
