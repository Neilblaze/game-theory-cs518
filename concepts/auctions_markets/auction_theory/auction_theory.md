# Auction Theory

- **Prerequisites**: **Nash Equilibrium**, **Bayesian Games**, **Mechanism Design**
- **Related Notes**: **Optimal Auctions** | **First-Price Auction** | **Second-Price Auction**
- **Interview priority**: High
- **Tagged Companies**: Google, Meta, eBay, Jane Street
- **Last updated**: 24-12-2025

---

## Overview

**Auction Theory** is the study of how people behave in auction markets and how the rules of those markets affect the final price and allocation of goods. Auctions are a special case of **Bayesian Games** because bidders have private information about how much they value the item.

## The Four Classic Auction Formats

1.  **First-Price Sealed-Bid**: Everyone submits a hidden bid. Highest wins and pays their own bid.
    - *Strategic Effect*: Bidders "shade" their bids (bid less than their value) to create a profit margin.
2.  **Second-Price Sealed-Bid (Vickrey)**: Highest wins but pays the **second-highest** bid.
    - *Strategic Effect*: Truth-telling is a dominant strategy.
3.  **English Auction (Open Ascending)**: Price goes up until only one bidder remains.
    - *Strategic Effect*: Mathematically equivalent to a Second-Price auction (you drop out when the price exceeds your value).
4.  **Dutch Auction (Open Descending)**: Price starts high and drops until someone yells "Mine!"
    - *Strategic Effect*: Mathematically equivalent to a First-Price auction.

## Key Theoretical Results

### The Revenue Equivalence Theorem
One of the most famous results in economics, proved by Roger Myerson. It states that under certain conditions (risk-neutral bidders, independent private values), **all four classic auction formats result in the same expected revenue for the seller.**

### The Winner's Curse
In a **Common Value Auction** (where the item has the same value to everyone, like an oil field, but no one knows it exactly), the person who wins is the one who made the most optimistic estimate. Because they were more optimistic than everyone else, they likely **overpaid**. Rational bidders adjust for this by bidding even lower.

## Private Value vs. Common Value

*   **Private Value**: I value a painting because I like it. Your value doesn't affect mine.
*   **Common Value**: I value a jar of coins because of the money inside. Your estimate tells me something about the true value.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
