# Bargaining Games

- **Prerequisites**: **Nash Equilibrium**, **Utility Theory**
- **Related Notes**: **Nash Bargaining Solution** | **Ultimatum Game** | **Rubinstein Bargaining**
- **Interview priority**: High (Negotiation / Economics / Market Design)
- **Tagged Companies**: eBay, Amazon (Marketplace), Law Firms, Consulting.
- **Last updated**: 24-12-2025

---

## Overview

A **Bargaining Game** is a game where two or more players must agree on how to divide a resource (money, time, territory). If they fail to reach an agreement, both get a "Disagreement Payoff" (often zero). 

Bargaining games are the mathematical foundation for **Negotiation Theory** and are used to model everything from labor union strikes to international peace treaties.

## The Nash Bargaining Solution (1950)

John Nash proved that under certain axioms (Pareto Efficiency, Symmetry, Independence of Irrelevant Alternatives, Invariance to Affine Transformations), there is a unique "Fair" solution to any bargaining problem.

The Nash Bargaining Solution maximizes the product of the players' gains over their disagreement points:

$$\max_{(x_1, x_2)} (x_1 - d_1)(x_2 - d_2)$$

Where $d_i$ is the disagreement payoff for player $i$.

## Rubinstein's Alternating Offers Model (1982)

A more realistic model where players take turns making offers:
1.  Player 1 makes an offer.
2.  Player 2 can Accept or Reject.
3.  If rejected, Player 2 makes a counter-offer (with a time discount $\delta$).
4.  This continues until someone accepts.

**Result**: The unique Subgame Perfect Equilibrium is for Player 1 to offer a split that makes Player 2 indifferent between accepting now and waiting to make their own offer next round. This gives Player 1 a "First-Mover Advantage."

## The Ultimatum Game

A simplified bargaining game:
- Player 1 (Proposer) offers a split of $10.
- Player 2 (Responder) can Accept or Reject.
- If rejected, both get $0.

**Rational Prediction**: Player 1 offers $0.01, Player 2 accepts (since $0.01 > $0).

**Behavioral Reality**: Most people reject offers below $3. This shows that humans have a preference for "Fairness" that standard game theory doesn't capture.

---

## More Examples

For a detailed worked example, see [example.md](./example.md)
