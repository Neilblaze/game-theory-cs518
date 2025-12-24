# Optimal Auctions

- **Prerequisites**: **Auction Theory**, **Mechanism Design**
- **Related Notes**: **Revenue Equivalence** | **Reserve Prices** | **Myerson Auction**
- **Interview priority**: High
- **Tagged Companies**: Google, Meta, Amazon
- **Last updated**: 24-12-2025

---

## Overview

An **Optimal Auction** is an auction designed specifically to maximize the **expected revenue** for the seller. While many auctions aim for **Efficiency** (giving the item to whoever values it most), an optimal auction might sacrifice efficiency to extract more money from the bidders.

The most famous result in this field is **Myerson's Optimal Auction Theory** (1981).

## Key Components: Virtual Valuations

The core of optimal auction design is the concept of **Virtual Valuation** ($\psi$). Instead of looking at a bidder's true value $V$, the seller looks at:

$$\psi(V) = V - \frac{1 - F(V)}{f(V)}$$

Where $F(V)$ is the probability distribution of the bidder's value. 
- The virtual valuation accounts for the "Information Rent" the bidder gets by knowing their own value. 
- To maximize revenue, the seller should give the item to the bidder with the highest **positive** virtual valuation.

## The Optimal Reserve Price

The most practical takeaway from optimal auction theory is the **Reserve Price**. 
- Even if there is only one bidder, the seller should not just sell for a penny. 
- They should set a minimum price (Reserve) where the virtual valuation is exactly zero.
- Surprisingly, the optimal reserve price **does not depend on the number of bidders**.

## Myerson's Theorem

An auction is optimal if and only if:
1.  It is **Incentive Compatible**.
2.  It allocates the item to the bidder with the highest virtual valuation.
3.  The highest bidder pays the lowest value they could have reported and still won.

## Why it Matters

In online advertising (Google/Meta), the platform has thousands of potential bidders. By setting the correct reserve prices and slightly "tuning" the auction rules away from pure efficiency, they can significantly increase their total revenue without driving away advertisers.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
