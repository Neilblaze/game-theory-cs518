# Double Auctions

- **Prerequisites**: **Auction Theory**, **Walrasian Equilibrium**
- **Related Notes**: **Stock Markets** | **Price Discovery** | **Continuous Double Auction**
- **Interview priority**: High (Trading/HFT)
- **Tagged Companies**: NYSE, NASDAQ, Jane Street, Citadel
- **Last updated**: 24-12-2025

---

## Overview

A **Double Auction** is a market mechanism where both **Sellers** and **Buyers** submit their desired prices simultaneously. This is the foundation of almost all modern financial markets.
- **Buyers** submit **Bids** (max they will pay).
- **Sellers** submit **Asks** (min they will accept).

The auctioneer (or the exchange's matching engine) matches bids and asks to execute trades.

## Types of Double Auctions

1.  **Periodic (Call) Market**: Orders are collected over a period of time. At a specific moment, a single "Clearing Price" is calculated that maximizes the volume of trades.
2.  **Continuous Double Auction (CDA)**: Orders are matched as soon as they arrive. If a new Bid matches an existing Ask, the trade happens instantly. This is how the **Limit Order Book** works.

## Strategic Behavior

In a double auction, players face a trade-off:
- **Misreporting**: Buyers bid less than their true value, and sellers ask more than their true cost to increase their individual profit.
- **Wait/Speed**: In continuous markets, traders compete on speed (HFT) to "hit" an attractive bid/ask before others do.

## Theoretical Results

### The Myerson-Satterthwaite Theorem
A famous "Impossibility" result: **No double auction can be simultaneously budget-balanced, efficient, and incentive-compatible.**
- If you make it fair (VCG), the auctioneer has to subsidize the trades (budget-unbalanced).
- If you make it profitable for the exchange, some efficient trades won't happen.

### Convergence
Experiments (like those by Vernon Smith) show that in real-world double auctions, prices converge to the **Competitive Equilibrium** (where Supply = Demand) very quickly, even if participants don't know the math.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
