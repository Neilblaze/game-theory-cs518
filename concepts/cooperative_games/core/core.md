# The Core

- **Prerequisites**: **Cooperative Games**, **Nash Equilibrium**
- **Related Notes**: **Grand Coalition** | **Shapley Value** | **Stability**
- **Interview priority**: High (Strategic roles)
- **Tagged Companies**: Companies involved in M&A, Syndication, or Partner ecosystems.
- **Last updated**: 24-12-2025

---

## Overview

The **Core** is the set of all possible ways to distribute the total winnings of a cooperative game such that the distribution is **Stable**.

"Stable" means that no group of players (coalition) has an incentive to "defect" from the current group and form their own separate group. If a distribution is NOT in the core, there exists at least one group of people who are saying: *"We can make more money by ourselves than what you're offering us to stay here."*

## Mathematical Definition

An allocation $(x_1, x_2, \ldots, x_n)$ is in the Core if:
1.  **Efficiency**: The total distributed equals the total value of the Grand Coalition: $\sum x_i = v(N)$.
2.  **Coalitional Rationality**: For *every* possible subset of players $S$:
    $$\sum_{i \in S} x_i \geq v(S)$$

## Properties of the Core

- **May be Empty**: Some games are purely unstable. For example, in a 3-player game where any 2 players can split a $100 prize, there is no stable distribution. (Whatever you offer {A, B}, Player C can always bribe one of them away with a slightly better deal).
- **May be Large**: There might be thousands of ways to split the money that keep everyone happy.
- **Fairness vs. Stability**: The Core only cares about **Stability**. An allocation in the Core can be very "unfair" (e.g., one player gets almost everything) as long as the others still get at least what they could get alone.

## Comparison to Shapley Value

*   **Shapley Value**: Focuses on **Fairness** (what do you deserve?). It is always a unique point.
*   **The Core**: Focuses on **Stability** (will you stay?). It is a set (sometimes empty).

The Shapley Value is not always in the Core. You might have a "fair" distribution that is unstable!

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
