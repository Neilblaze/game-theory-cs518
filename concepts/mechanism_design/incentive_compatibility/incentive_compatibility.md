# Incentive Compatibility

- **Prerequisites**: **Mechanism Design**, **Bayesian Games**
- **Related Notes**: **Revelation Principle** | **Truthful Bidding** | **VCG Mechanism**
- **Interview priority**: High
- **Tagged Companies**: Google, Jane Street, Amazon
- **Last updated**: 24-12-2025

---

## Overview

**Incentive Compatibility (IC)** is the defining property of a well-designed mechanism. A system is incentive-compatible if every participant achieves their best possible outcome by acting **honestly** according to their true preferences.

In most strategic environments, people have an incentive to lie to gain an advantage. An IC mechanism removes this incentive by ensuring that the "cost of lying" (in terms of final utility) is always greater than the "benefit of lying."

## Formal Definition

**Definition**: A mechanism is incentive-compatible (or "truthful") if for every player $i$ and every possible type $t_i$:

$$u_i(f(t_i, t_{-i}), t_i) \geq u_i(f(t_i', t_{-i}), t_i) \quad \forall t_i', t_{-i}$$

Where:
- $t_i$ is the player's true type.
- $t_i'$ is any "fake" type they might report.
- $f$ is the outcome function of the mechanism.
- $u_i$ is the utility function.

In plain English: **"Telling the truth is a Nash Equilibrium (or even a Dominant Strategy)."**

## Types of Incentive Compatibility

1.  **Dominant Strategy Incentive Compatibility (DSIC)**: Truth-telling is the best move regardless of what others do. This is the strongest and most desirable form (e.g., **Second-Price Auctions**).
2.  **Bayesian Incentive Compatibility (BIC)**: Truth-telling is the best move *on average*, given your beliefs about other players' types. This is easier to achieve but less robust than DSIC.

## Core Intuition: No More "Game Theorying" the System

If a system is IC, it simplifies life for the users. They don't have to hire consultants to "guess" what others will bid or how to "game" the algorithm. They simply state their true needs, and the system handles the rest.

## Why it is Hard to Achieve

The **Gibbard-Satterthwaite Theorem** states that for any non-dictatorial voting system with more than two options, there is always at least one situation where players have an incentive to vote strategically (i.e., it is **NOT** IC).

To achieve IC, designers often have to use **Transfers** (money). By charging players for the "negative externality" they impose on others, the designer can balance the ledger and make truth-telling the optimal path.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
