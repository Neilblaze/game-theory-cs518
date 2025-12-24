# Inefficiency of Equilibria

- **Prerequisites**: **Nash Equilibrium**, **Pareto Optimality**, **Price of Anarchy**
- **Related Notes**: **Social Welfare** | **Congestion Games** | **Tragedy of the Commons**
- **Interview priority**: High (Systems Design / Economics)
- **Tagged Companies**: Google, Amazon, Urban Planning, Policy Research.
- **Last updated**: 24-12-2025

---

## Overview

The **Inefficiency of Equilibria** refers to the fundamental observation that Nash Equilibria are often **not** socially optimal. Even when every individual is acting rationally, the collective outcome can be terrible for everyone.

This is formalized by the **Price of Anarchy (PoA)**, which measures how much worse the selfish equilibrium is compared to the best possible centrally coordinated outcome.

## The Price of Anarchy (PoA)

**Definition**:
$$\text{PoA} = \frac{\text{Cost of Worst Nash Equilibrium}}{\text{Cost of Social Optimum}}$$

For maximization problems (like social welfare):
$$\text{PoA} = \frac{\text{Social Welfare at Optimum}}{\text{Social Welfare at Worst Nash Equilibrium}}$$

**Interpretation**:
- PoA = 1: Equilibrium is optimal (no inefficiency).
- PoA = 2: Equilibrium is twice as bad as the optimum.
- PoA = ∞: Equilibrium can be arbitrarily bad.

## Classic Examples of Inefficiency

### 1. Prisoner's Dilemma
- **Nash Equilibrium**: (Defect, Defect) → Payoff (1, 1)
- **Social Optimum**: (Cooperate, Cooperate) → Payoff (3, 3)
- **PoA**: 3/1 = 3

### 2. Tragedy of the Commons
- **Nash Equilibrium**: Everyone overuses the resource.
- **Social Optimum**: Sustainable usage.
- **PoA**: Can be arbitrarily large as the resource collapses.

### 3. Braess's Paradox
- **Nash Equilibrium**: Adding a road makes traffic worse.
- **Social Optimum**: Remove the road.
- **PoA**: Can be 4/3 in simple networks.

## Why Does Inefficiency Occur?

1.  **Externalities**: Players don't account for the cost they impose on others (e.g., congestion).
2.  **Lack of Coordination**: Players can't make binding agreements.
3.  **Information Asymmetry**: Players don't know what others will do.
4.  **Strategic Behavior**: Players optimize for themselves, not the group.

## Solutions to Inefficiency

### 1. Pigovian Taxes
Charge players for the externality they create. This "internalizes" the cost and moves the equilibrium toward the optimum.

### 2. Regulation
A central authority enforces the optimal allocation (e.g., traffic lights, quotas).

### 3. Mechanism Design
Design the rules of the game so that the Nash Equilibrium coincides with the social optimum (e.g., VCG auctions).

### 4. Repeated Games
If the game is played repeatedly, cooperation can emerge as an equilibrium (Folk Theorem).

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
