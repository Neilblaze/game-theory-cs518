# Market Equilibria

- **Prerequisites**: **Supply and Demand**, **Nash Equilibrium**, **Walrasian Equilibrium**
- **Related Notes**: **Price Discovery** | **General Equilibrium Theory** | **Market Clearing**
- **Interview priority**: High (Economics / Trading / Market Design)
- **Tagged Companies**: Trading firms, Central Banks, Amazon (Marketplace), Uber.
- **Last updated**: 24-12-2025

---

## Overview

A **Market Equilibrium** is a state where supply equals demand at a given price, and no buyer or seller has an incentive to change their behavior. It's the fundamental concept in economics for understanding how prices emerge from the interaction of many self-interested agents.

In game theory, market equilibrium is a special case of Nash Equilibrium applied to markets with many small players.

## Types of Market Equilibria

### 1. Partial Equilibrium (Single Market)
Focuses on one market in isolation.
- **Equilibrium Condition**: $Q_{\text{demand}}(p^*) = Q_{\text{supply}}(p^*)$
- **Example**: The market for wheat, ignoring effects on the corn market.

### 2. General Equilibrium (All Markets)
Considers the entire economy with all markets simultaneously.
- **Walrasian Equilibrium**: A price vector $(p_1^*, p_2^*, \ldots, p_n^*)$ where all markets clear simultaneously.
- **Arrow-Debreu Theorem**: Under certain conditions (convexity, no externalities), a competitive equilibrium exists and is Pareto efficient.

### 3. Competitive Equilibrium
A state where:
1.  All agents maximize their utility given prices.
2.  All markets clear (supply = demand).
3.  Prices are taken as given (no single agent can influence them).

## Key Properties

### Existence
**First Welfare Theorem**: If markets are competitive and complete, the equilibrium is Pareto efficient.

### Uniqueness
Equilibrium is **not always unique**. Multiple equilibria can exist, especially in markets with:
- Network effects (e.g., social media platforms).
- Complementary goods (e.g., game consoles and games).

### Stability
**Tatonnement Process**: A theoretical price adjustment process where an "Auctioneer" raises prices when demand exceeds supply and lowers them when supply exceeds demand. Under certain conditions, this converges to equilibrium.

## Computational Aspects

Finding market equilibria is a computational problem:
- **PPAD-Complete** for general markets.
- **Polynomial Time** for special cases (e.g., Fisher markets with linear utilities).

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
