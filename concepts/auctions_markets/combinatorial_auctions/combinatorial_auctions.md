# Combinatorial Auctions

- **Prerequisites**: **Auction Theory**, **Mechanism Design**
- **Related Notes**: **VCG Mechanism** | **Complementarity** | **Spectrum Auctions**
- **Interview priority**: High (Strategic/Ops roles)
- **Tagged Companies**: Amazon, Uber, SpaceX, FCC
- **Last updated**: 24-12-2025

---

## Overview

A **Combinatorial Auction (CA)** is an auction where participants can bid on **bundles** of items rather than just individual items. This is essential when items have **Complementary** or **Substitutive** relationships.

- **Complements**: You value Item A ($10) and Item B ($10), but you value the pair $\{A, B\}$ at $50 (e.g., left shoe and right shoe).
- **Substitutes**: You value Item A ($10) and Item B ($10), but you only value the pair $\{A, B\}$ at $12 (e.g., two identical copies of a book).

## The Exposure Problem

In traditional auctions (selling items one by one), a bidder who needs $\{A, B\}$ might win $A$ for a high price, then lose $B$ to someone else. Now they are left with $A$ which is useless to them alone—they have been "exposed" to a loss. Combinatorial auctions solve this by allowing "All-or-Nothing" bids.

## Mechanism Logic: Winner Determination Problem (WDP)

The biggest challenge in CA is the **Winner Determination Problem**. 
1.  Bidders submit thousands of bids on different combinations.
2.  The auctioneer must find the set of non-overlapping bundles that maximizes the total revenue.
3.  **Computational Complexity**: This is a version of the "Set Packing Problem," which is **NP-Hard**.

## Solving for Prices: The VCG Mechanism

To ensure bidders are honest about their bundle valuations, we use the **VCG Mechanism**:
- Each winner pays the "opportunity cost" they impose on others.
- **Example**: If Company X takes Bundle $\{A, B\}$, they pay the amount of revenue the seller *lost* by not being able to sell those items to the next-best bidders.

## Why it is Hard in Practice

- **Communication Complexity**: There are $2^n$ possible subsets for $n$ items. Bidders can't even list all their preferences if $n$ is large.
- **Complexity of Bidding**: Bidders need sophisticated software to determine which bundles facilitate their business goals.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
