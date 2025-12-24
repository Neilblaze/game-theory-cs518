# Dominant Strategy Games

- **Prerequisites**: `Game Basics`, `Payoff Matrices`
- **Related Notes**: `Nash Equilibrium` | `Prisoner's Dilemma` | `Strictly Dominant Strategy`
- **Interview priority**: Must-know
- **Tagged Companies**: Google, Amazon, Jane Street
- **Last updated**: 24-12-2025

---

## Overview

**Dominant Strategy Games** are the simplest yet most powerful category of games in strategic analysis. A game is said to be solvable via dominant strategies if for at least one player, there is a single strategy that is better than all others, **no matter what the opponents do**.

When all players have a dominant strategy, the outcome is highly predictable (a Dominant Strategy Equilibrium), which is a particularly robust type of Nash Equilibrium.

## Formal Definition

**Definition**: A strategy $s_i^*$ is **strictly dominant** for player $i$ if it provides a higher payoff than any other strategy $s_i$, regardless of the strategies chosen by other players $s_{-i}$.

### Mathematical Formulation

$s_i^* \in S_i$ is strictly dominant if:

$$u_i(s_i^*, s_{-i}) > u_i(s_i, s_{-i}) \quad \forall s_i \in S_i, s_i \neq s_i^*, \quad \forall s_{-i} \in S_{-i}$$

If the inequality is $\geq$, the strategy is **weakly dominant**.

## Core Intuition

If you have a dominant strategy, you don't need to overthink what others are doing. Your best move is "hardcoded." 

Think of it this way: 
*   If you are offered $100 for $A$ and $50 for $B$ regardless of the weather, $A$ is your dominant strategy.
*   In the **Prisoner's Dilemma**, "Defect" is a dominant strategy because it's better whether your partner stays silent or betrays you.

## Iterated Deletion of Strictly Dominated Strategies (IDSDS)

While not every player has a dominant strategy, many games can be simplified by removing **dominated strategies** (strategies that are always worse than another).
1.  Identify a strategy for Player $i$ that is always worse than another strategy.
2.  Assume Player $i$ will never play it and remove it from the matrix.
3.  Analyze the remaining smaller matrix for new dominated strategies.
4.  The final remaining strategy-profile is the equilibrium.

## Why it Matters

Games with dominant strategies are **stable**. Even if players are not perfectly informed about each other's preferences, they will likely arrive at the same conclusion because their best move doesn't depend on others.

This is a key principle in **Mechanism Design**: designers try to create rules where "telling the truth" is a dominant strategy for all participants (Incentive Compatibility).

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
