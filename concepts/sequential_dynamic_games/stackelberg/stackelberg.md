# Stackelberg Competition

- **Prerequisites**: **Nash Equilibrium**, **Sequential Games**, **Cournot Competition**
- **Related Notes**: **First-Mover Advantage** | **Oligopoly** | **Backward Induction**
- **Interview priority**: High (Economics/BizOps)
- **Tagged Companies**: Amazon, Uber, Boeing, Airbus
- **Last updated**: 24-12-2025

---

## Overview

**Stackelberg Competition** is a model of imperfect competition (oligopoly) where one firm (the **Leader**) moves first and chooses its output level, and another firm (the **Follower**) moves second.

Unlike the **Cournot Model** (where firms act simultaneously), the Stackelberg Leader can "force" the market into a specific state. Because the Leader knows the Follower's reaction function, they can choose an output that maximizes their own profit, taking that reaction into account.

## Core Intuition: First-Mover Advantage

Being the first to move allows the Leader to **Commit** to a high level of production. 
- If the Leader produces a lot, the market price will drop if the Follower also produces a lot.
- The Follower, wanting to maximize their own profit, is forced to scale *back* their production to keep prices somewhat stable.
- **Result**: The Leader captures more market share and higher profits than they would in a simultaneous game.

## The Mathematical Process

1.  **Find the Follower's Reaction**: Treat the Leader's output ($q_L$) as a constant. Find the $q_F$ that maximizes the Follower's profit. This gives you $q_F = R(q_L)$.
2.  **Substitute into Leader's Profit**: The Leader replaces $q_F$ in their profit equation with the function $R(q_L)$.
3.  **Maximize for the Leader**: Find the $q_L$ that maximizes this 1-variable equation.

## Why it is Hard to sustain

The Leader must be able to **Commit** to their production level. If the Follower tries to "call the bluff" and produces a high amount anyway, the Leader might be tempted to cut back (Time Inconsistency). For Stackelberg to work, the Leader's move must be irreversible (e.g., building a massive factory).

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
