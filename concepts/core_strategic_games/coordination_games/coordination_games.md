# Coordination Games

- **Prerequisites**: `Game Basics`, `Nash Equilibrium`
- **Related Notes**: `Battle of the Sexes` | `Stag Hunt` | `Schelling Points`
- **Interview priority**: Important
- **Tagged Companies**: Meta, Google, Uber
- **Last updated**: 24-12-2025

---

## Overview

A **Coordination Game** is a type of simultaneous game where players benefit most when they choose the same or compatible strategies. Unlike conflict-heavy games like the Prisoner's Dilemma, coordination games emphasize the mutual gain from alignment. The challenge isn't whether to cooperate, but **how to agree** on which equilibrium to target when multiple exist.

These games are central to understanding standards (like Blu-ray vs. HD-DVD), social norms, and technical interoperability.

## Formal Definition

**Definition**: A game is a coordination game if it has multiple pure-strategy Nash Equilibria where players choose matching strategies.

### Mathematical Formulation

In a symmetric $2 \times 2$ coordination game, the payoff matrix looks like this:

|           | Strategy A | Strategy B |
|-----------|------------|------------|
| **Strategy A** | (a, a)     | (c, d)     |
| **Strategy B** | (d, c)     | (b, b)     |

Where $a > d$ and $b > c$.
Both $(A, A)$ and $(B, B)$ are Nash Equilibria.

## Core Types of Coordination Games

### 1. Pure Coordination
In this version, players are indifferent between the equilibria.
*   **Condition**: $a = b$.
*   **Example**: Driving on the left vs. driving on the right. Both are equally good as long as everyone does the same thing.

### 2. Battle of the Sexes (Bach or Stravinsky)
Players want to coordinate but have different preferences over *which* equilibrium is better.
*   **Condition**: $a > b$ for Player 1, but $b > a$ for Player 2.
*   **Key Insignt**: Highlights the struggle for power/influence within a cooperative framework.

### 3. Stag Hunt (Assurance Game)
One equilibrium is "better" (Payoff Dominant), but the other is "safer" (Risk Dominant).
*   **Scenario**: Two hunters can catch a **Stag** if they work together, or a **Hare** individually.
*   **Key Insight**: Cooperation requires **trust**. If I think you might defect to the safe hare, I must hunt the hare too, even though we'd both prefer the stag.

## Focal Points (Schelling Points)

In coordination games without communication, players often rely on **Focal Points**—solutions that seem natural, special, or relevant based on culture, framing, or prominence.

**Example**: If you are told to meet someone in New York City on a specific day but aren't told where or when:
*   **Time**: Noon. (A prominent time)
*   **Place**: Grand Central Terminal or Empire State Building. (Prominent landmarks)

## Solving Coordination Failures

1.  **Communication**: Explicitly agreeing on a standard.
2.  **Conventions/Norms**: Existing cultural patterns (e.g., swerving right).
3.  **Authority**: A central entity (like the ISO or W3C) setting a standard.
4.  **History**: "Path dependence" where an early lead becomes the standard (e.g., QWERTY keyboard).

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
