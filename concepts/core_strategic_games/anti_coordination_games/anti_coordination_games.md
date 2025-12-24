# Anti-coordination Games

- **Prerequisites**: `Game Basics`, `Nash Equilibrium`
- **Related Notes**: `Hawk-Dove Game` | `Chicken Game` | `Market Entry`
- **Interview priority**: Important
- **Tagged Companies**: Uber, Lyft, Airbnb
- **Last updated**: 24-12-2025

---

## Overview

**Anti-coordination Games** are a class of games where players maximize their payoffs by choosing **different** strategies rather than matching them. These games model situations involving scarce resources, market entry, or high-stakes brinkmanship where mutual choice of the same action leads to a negative outcome (congestion, collision, or surplus).

In contrast to coordination games where you want to "follow the crowd," in anti-coordination games, you want to "do what others aren't doing."

## Formal Definition

**Definition**: A game where the pure-strategy Nash Equilibria occur when players choose different strategies.

### Mathematical Formulation

In a $2 \times 2$ anti-coordination game, the payoff matrix generally looks like:

|           | Strategy A | Strategy B |
|-----------|------------|------------|
| **Strategy A** | (c, c)     | (a, b)     |
| **Strategy B** | (b, a)     | (c, c)     |

Where $a > c$ and $b > c$. 
The pure Nash Equilibria are $(A, B)$ and $(B, A)$.

## Core Intuition

The fundamental idea is **crowding**. If everyone tries to use the same resource (A), it becomes overused and less valuable (payoff $c$). If you are the only one using a different resource (B), you get a unique advantage ($a$ or $b$).

Think of it this way: 
*   If everyone is driving on Route 1, it's jammed. You should take Route 2.
*   If everyone is building a social media app, you should build a biotech startup.

## Classic Examples

### 1. The Game of Chicken
Two drivers heading toward each other.
*   **Swerve/Swerve**: Both safe but no glory.
*   **Straight/Straight**: Both crash (Disaster).
*   **Straight/Swerve**: One wins, one loses face.

### 2. Hawk-Dove Game
Used in biology to model aggression over resources.
*   **Hawk/Hawk**: Fight (Costly).
*   **Dove/Dove**: Share (Moderate).
*   **Hawk/Dove**: Hawk wins, Dove retreats.

### 3. Market Entry
Two firms deciding whether to enter a niche market that only has room for one profitable operator.
*   **Both Enter**: Price war, both lose money.
*   **Both Stay Out**: Zero profit.
*   **One Enters**: That firm makes a monopoly profit.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
