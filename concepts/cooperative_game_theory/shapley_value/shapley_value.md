# Shapley Value

- **Prerequisites**: **Cooperative Games**, **Combinatorics**
- **Related Notes**: **SHAP (Machine Learning)** | **Fair Allocation** | **Marginal Contribution**
- **Interview priority**: High
- **Tagged Companies**: Google, Meta, Jane Street (Explainability context)
- **Last updated**: 24-12-2025

---

## Overview

The **Shapley Value** is a unique, mathematically rigorous way to "fairly" distribute the total gains (or costs) created by a group of players. It focuses on **Justice** (what did each player contribute?).

## The Formula

The Shapley Value $\phi_i$ for player $i$ is the average marginal contribution across all permutations:

$$\phi_i(v) = \sum_{S \subseteq N \setminus \{i\}} \frac{|S|! (n - |S| - 1)!}{n!} [v(S \cup \{i\}) - v(S)]$$

## The Axioms of Fairness

A distribution is a Shapley Value if and only if it satisfies:
1.  **Efficiency**: All value is distributed.
2.  **Symmetry**: Equal players get equal pay.
3.  **Dummy**: Zero contributors get zero.
4.  **Additivity**: Sum of games = Sum of values.

## Use in AI: SHAP

It is currently the "Gold Standard" for feature importance in machine learning.
- **Players**: Input features.
- **The Value**: Model's prediction.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
