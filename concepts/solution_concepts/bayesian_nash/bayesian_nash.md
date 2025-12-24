# Bayesian Nash Equilibrium

- **Prerequisites**: `Nash Equilibrium`, `Bayesian Games`, `Probability Theory`
- **Related Notes**: `Incomplete Information` | `Signaling Games` | `Auctions`
- **Interview priority**: High (Quantitative/Trading)
- **Tagged Companies**: Jane Street, Citadel, Susquehanna, Google
- **Last updated**: 24-12-2025

---

## Overview

**Bayesian Nash Equilibrium (BNE)** is the standard solution concept for games of **incomplete information**. 
In most complex games, you don't know everything about your opponent. You might not know their costs, their true valuation of a product, or their level of risk aversion.

A BNE accounts for this uncertainty. Instead of just picking a best response to a known action, you pick a best response to your **beliefs** about what the other player might be, based on their "type."

## Formal Definition

In a Bayesian Game, a strategy profile is a **Bayesian Nash Equilibrium** if, for every player $i$ and every possible "type" $t_i$ of that player, the strategy $\sigma_i(t_i)$ maximizes their **expected utility**, given their beliefs about the types of other players and the strategies those other types will follow.

### The Strategy Space
A strategy in a BNE is a function: **$\text{Type} \rightarrow \text{Action}$**.
- It's not just "I play Heads."
- it's **"If I am type A, I play Heads; if I am type B, I play Tails."**

## Core Intuition: Average Best Response

Think of a **Sealed-Bid Auction**:
- You know your own value for the car ($t_{you} = \$100$).
- You don't know the other person's value ($t_{other}$). You only know it's somewhere between $0 and $200.
- Your bid isn't a response to their *actual* bid (which you can't see), but a response to the **expected** bids they would make across all their possible values.

## Solving for BNE (Harsanyi Transformation)

1.  **Assume a Distribution**: Nature chooses types for everyone (e.g., Uniform, Gaussian).
2.  **Expected Utility**: Write the utility function for player $i$, integrating over the probability of all other players' types.
3.  **Find the Best Response**: Solve the FOC (First Order Condition) to find the optimal action as a function of your own type.
4.  **Consistency**: Ensure that if everyone follows these rules, their beliefs remain consistent with the actual probabilities.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
