# Poker with Imperfect Information

- **Prerequisites**: `Zero-Sum Games`, `Bayesian Games`, `Mixed Strategy Equilibrium`
- **Related Notes**: `CFR (CFR+) Algorithms` | `GTO (Game Theory Optimal)` | `Bluffing`
- **Interview priority**: Very High (DeepMind/OpenAI context)
- **Tagged Companies**: DeepMind, Meta (Libratus), Jane Street, Susquehanna
- **Last updated**: 24-12-2025

---

## Overview

Poker is the ultimate testbed for AI because it combines **Imperfect Information** (hidden cards), **Stochasticity** (drawing from a deck), and **Multiple Players**.

In Chess, both players see the whole board. In Poker, you must infer your opponent's "Type" (their hand) based on their actions, while simultaneously hiding your own "Type."

## Key Concepts

### 1. Game Theory Optimal (GTO)
The Nash Equilibrium of Poker. A GTO strategy is **Unexploitable**. If you play GTO, you don't care how good your opponent is; they cannot beat you on average.
- GTO involves playing a range of hands (e.g., bluffing some percentage of the time and value-betting others) so that your opponent is indifferent to calling or folding.

### 2. Counterfactual Regret Minimization (CFR)
The breakthrough algorithm used to solve Poker (e.g., Libratus and Pluribus).
- Instead of solving the whole game at once, it "plays against itself" billions of times.
- For every decision, it calculates "How much do I regret NOT taking the other action?" and adjusts its future strategy proportionally.

### 3. Exploitative Play vs. GTO
- **GTO**: Defense-oriented. Focuses on being unexploitable.
- **Exploitative**: Offense-oriented. Focuses on finding a specific opponent's bias (e.g., "This guy folds too much") and deviating from GTO to crush them.

## The Role of Bluffing

Bluffing isn't just "lying." In game theory, bluffing is a **Requirement** for equilibrium.
- If you never bluffed, your opponent would only fold when you bet, and you would never make money on your big hands.
- By bluffing at a precise frequency, you force your opponent into a "Matching Pennies" dilemma where they don't know whether to catch a bluff or dodge a bullet.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
