# Duels (Timing Games)

- **Prerequisites**: `Zero-Sum Games`, `Mixed Strategy Equilibrium`
- **Related Notes**: `Preemption Games` | `War of Attrition`
- **Interview priority**: Medium (Unless in specialized Finance)
- **Tagged Companies**: Hedge Funds, High-Frequency Trading
- **Last updated**: 24-12-2025

---

## Overview

In game theory, a **Duel** is a zero-sum timing game between two players. Each player has a "bullet" and must decide **when** to fire as they approach each other.
- If you fire early, your accuracy is low, and you might miss.
- If you wait, your accuracy increases, but your opponent might fire and hit you first.

This models any situation where there is a **Trade-off between Timing and Certainty**.

## Types of Duels

### 1. The Silent Duel
Neither player knows if the other has fired. If your opponent fires and misses, they are now defenseless, but you don't know it! You might keep waiting for a perfect shot while they have already "lost."

### 2. The Noisy Duel
Both players hear when a shot is fired. If my opponent fires and misses, I now know for certain that I am safe. I can walk up to them and "fire at point-blank range" with 100% accuracy.
- **Equilibrium**: You fire at the exact moment when your probability of hitting equals $1/2$.

## The Logic: The $1/n$ Rule
In its simplest form, if accuracy increases linearly with distance (0 to 1), the optimal time to act is when your chance of success is exactly **50%**. Why? 
- If you act sooner, you are too likely to fail. 
- If you act later, you are too likely to be beaten by a slightly more aggressive opponent.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
