# Fair Allocation

- **Prerequisites**: **Utility Theory**, **Pareto Optimality**
- **Related Notes**: **Cake-Cutting** | **Resource Allocation** | **Envy-Freeness**
- **Interview priority**: Medium
- **Tagged Companies**: Google, Amazon, Uber
- **Last updated**: 24-12-2025

---

## Overview

**Fair Allocation** (also called Fair Division) is the branch of game theory that deals with dividing a set of resources among multiple parties such that each party feels they have received their "fair share."

The goal is to design a **Rule** or **Algorithm** that achieves fairness without requiring a central authority to know everyone's private preferences. Instead, the players themselves reveal their preferences through their actions in the game.

## Key Definitions of Fairness

1.  **Proportionality**: Every player (out of $n$) believes they received at least $1/n$ of the total value.
2.  **Envy-Freeness**: No player prefers any other player's share to their own. (This is a stronger condition than proportionality).
3.  **Equity**: Players receive shares proportional to their contribution or need (often used in social policy).
4.  **Pareto Efficiency**: There is no way to redistribute the shares to make someone better off without making someone else worse off.

## Classic Algorithms

### 1. Divide and Choose (2 Players)
- **Rule**: One person cuts the cake into two pieces they think are equal. The other person chooses which piece they want.
- **Equilibrium**: The "Cutter" must cut perfectly to avoid getting the smaller piece. It is **Envy-Free** and **Proportional**.

### 2. The Moving Knife (N Players)
- **Rule**: A knife moves across the cake from left to right. Any player can yell "Cut!" at any time. The first person to yell gets the piece current to the knife and exits.
- **Equilibrium**: A player yells "Cut!" when they believe the piece is exactly $1/n$ of the total cake.

### 3. Adjusted Winner Procedure
Used for dividing **indivisible items** (like a house and a car in a divorce).
1. Players assign points to items.
2. Items go to whoever gave them more points.
3. Points are balanced by "sharing" a fractional item until both have equal value.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
