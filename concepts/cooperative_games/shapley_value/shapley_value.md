# Shapley Value

- **Prerequisites**: **Cooperative Games**, **Combinatorics**
- **Related Notes**: **SHAP (Machine Learning)** | **Fair Allocation** | **Marginal Contribution**
- **Interview priority**: High
- **Tagged Companies**: Google, Meta, Jane Street (Explainability context)
- **Last updated**: 24-12-2025

---

## Overview

The **Shapley Value** is the most famous solution concept in cooperative game theory. It provides a unique, mathematically rigorous way to "fairly" distribute the total gains (or costs) created by a group of players.

While other concepts like **The Core** focus on stability (will players stay?), the Shapley Value focuses on **Justice** (what did each player contribute?).

## The Formula

The Shapley Value $\phi_i$ for player $i$ is the weighted average of their marginal contributions to all possible coalitions $S$:

$$\phi_i(v) = \sum_{S \subseteq N \setminus \{i\}} \frac{|S|! (n - |S| - 1)!}{n!} [v(S \cup \{i\}) - v(S)]$$

In plain English:
1.  Imagine players joining a room one by one in random order.
2.  When Player $i$ enters, record how much the total value $v$ increased because they arrived.
3.  Do this for every possible ordering (permutation) of players.
4.  The Shapley Value is the **Average** of all those recorded increases.

## The Axioms of Fairness

A distribution is a Shapley Value if and only if it satisfies these 4 axioms:
1.  **Efficiency**: The sum of all values equals the total value of the group.
2.  **Symmetry**: If two players contribute exactly the same amount to every possible coalition, they receive the same value.
3.  **Dummy**: A player who contributes zero to every possible coalition receives zero.
4.  **Additivity**: If we combine two different games, your total value is the sum of your values in each game.

## Use in Modern AI: SHAP

The Shapley Value has seen a massive resurgence in the field of **Explainable AI (XAI)**.
- **Players**: The input features of a model (e.g., Age, Income, Zip Code).
- **The Value**: The model's prediction (e.g., Credit Score).
- **SHAP Value**: Tells you exactly how many "points" of the credit score were contributed by each feature. It is currently the "Gold Standard" for feature importance.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
