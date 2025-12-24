# Cooperative Games

- **Prerequisites**: **Nash Equilibrium**, **Mechanism Design**
- **Related Notes**: **Grand Coalition** | **The Core** | **Shapley Value**
- **Interview priority**: High
- **Tagged Companies**: Uber, DoorDash, Jane Street, Susquehanna
- **Last updated**: 24-12-2025

---

## Overview

**Cooperative Game Theory** focuses on what groups of players can achieve if they work together. Unlike non-cooperative theory, which asks "What should I do?", cooperative theory asks "How should we split the prize?"

It assumes that players can make **Binding Agreements** and form **Coalitions**.

## Key Concepts

### 1. The Coalition Function ($v$)
A mapping that assigns a value $v(S)$ to every possible subset $S$ of players. This value represents the total payoff the group $S$ can guarantee for itself.
- $v(\emptyset) = 0$.
- **Superadditivity**: Usually, $v(A \cup B) \geq v(A) + v(B)$ (Working together is better than working separately).

### 2. The Grand Coalition
The coalition of **Every Player** in the game. In a superadditive game, the grand coalition will always form because it maximizes the total "pie."

### 3. Solution Concepts: How to Split the Pie?

#### A. The Core
The set of all payoff distributions such that no sub-group has an incentive to break away. 

#### B. The Shapley Value
The "Fair" distribution. It calculates each player's **Average Marginal Contribution** across all possible orders in which they could have joined the group.

#### C. The Nucleolus
The distribution that minimizes the "Maximum Unhappiness."

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
