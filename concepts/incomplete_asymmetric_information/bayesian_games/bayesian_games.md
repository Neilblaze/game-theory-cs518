# Bayesian Games

- **Prerequisites**: `Nash Equilibrium`, `Probability Theory`
- **Related Notes**: `Incomplete Information` | `Bayesian Nash Equilibrium` | `Auctions`
- **Interview priority**: high
- **Tagged Companies**: Google, Jane Street, Citadel, Susquehanna (SIG)
- **Last updated**: 24-12-2025

---

## Overview

A **Bayesian Game** is a game of **incomplete information**. In standard games, everyone knows the payoffs and identities of the other players. In a Bayesian game, at least one player is uncertain about some characteristics (their "type") of the other players—such as their costs, valuations, or intentions.

Players use **Bayesian updating** to maintain beliefs about the types of others and choose strategies that maximize their **expected utility** based on those beliefs.

## Formal Definition

**Definition**: A Bayesian game consists of:
1.  **Players** ($N$).
2.  **Actions** ($A$).
3.  **Types** ($T$): Each player $i$ has a private type $t_i \in T_i$.
4.  **Beliefs**: A probability distribution $p$ over the types.
5.  **Payoffs**: $u_i(a, t)$, which depend on both actions and the actual types.

### Mathematical Formulation: Bayesian Nash Equilibrium (BNE)

A strategy profile $\sigma$ is a **Bayesian Nash Equilibrium** if, for every player $i$ and every type $t_i$:

$$\sigma_i(t_i) \in \arg \max_{a_i \in A_i} \sum_{t_{-i} \in T_{-i}} p(t_{-i} | t_i) u_i(a_i, \sigma_{-i}(t_{-i}), t_i, t_{-i})$$

In simple terms: **"Given my type, and given my belief about your type, I am playing the action that maximizes my average payoff."**

## Core Intuition: The "Nature" Move

To solve Bayesian games, we often use the **Harsanyi Transformation**:
1.  "Nature" moves first and assigns a secret type to each player.
2.  Each player sees their own type but only has a probability distribution for others.
3.  The game then proceeds as a normal extensive-form game with imperfect information.

## Key Examples

### 1. Auctions
In a sealed-bid auction, you know your own value for the item, but you don't know the values of your competitors. You have a "belief" (e.g., they value it between $10 and $100). Your bid depends on this belief.

### 2. Bayesian Chicken
Two cars racing. One driver might be "Crazy" (never swerves) or "Rational" (swerves to avoid death). If you think there's a 90% chance the other driver is Crazy, your best response is to swerve immediately.

## Why it Matters

Bayesian games are the foundation of **Mechanism Design**. If you are designing an auction or a voting system, you have to assume that you don't know the private preferences of the participants. You must create rules that work well across all possible types of players.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
