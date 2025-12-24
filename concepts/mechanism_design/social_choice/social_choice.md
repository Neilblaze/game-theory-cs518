# Social Choice Theory

- **Prerequisites**: **Preference Ordering**, **Utility Theory**
- **Related Notes**: **Arrow's Impossibility Theorem** | **Voting Games** | **Fair Allocation**
- **Interview priority**: Medium
- **Tagged Companies**: Google (Decision science), Meta (Governance)
- **Last updated**: 24-12-2025

---

## Overview

**Social Choice Theory** is the study of how individual preferences are aggregated to make a collective decision for a group. It asks: *"If everyone wants something different, what does the group 'want'?"*

It is a bridge between economics and political science, providing the mathematical rigorous look at voting systems, welfare distribution, and the inherent paradoxes of "The Will of the People."

## Key Concepts

### 1. The Social Welfare Function
A function that takes every individual's preference profile and produces a single, consistent preference ranking for the whole society.

### 2. Axioms of "Fairness"
Is a voting system fair? We check for:
- **Pareto Efficiency**: If *everyone* prefers A over B, the society must rank A over B.
- **Independence of Irrelevant Alternatives (IIA)**: The group's choice between A and B shouldn't change if a third option C is added.
- **Non-Dictatorship**: No single person's preference should determine the outcome regardless of everyone else.

## The Famous Theorems

### Arrow's Impossibility Theorem
Kenneth Arrow proved that it is **impossible** to design a voting system that satisfies all of the "fairness" axioms above if there are more than two choices. Every system will eventually have a "paradox" or be a dictatorship.

### Condorcet's Paradox
A classic example where individual preferences are transitive (consistent), but the resulting group preference is **cyclic** (irrational).
- Person 1: A > B > C
- Person 2: B > C > A
- Person 3: C > A > B
Result: Majority prefers A over B, B over C, and **C over A**. The "Group" doesn't know what it wants!

## Why it Matters in Tech

As AI agents and DAOs (Decentralized Autonomous Organizations) begin making decisions for users, we must use Social Choice Theory to determine how to aggregate diverse "User Intent." 
- How should a self-driving car choose between protecting its passenger and a pedestrian?
- How should a content algorithm balance "What users click" vs. "What users say they value"?

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
