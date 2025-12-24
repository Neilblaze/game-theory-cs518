## Worked Example: A Second-Price All-Pay Auction (The $20 Bill Auction)

### Problem Statement

An auctioneer is auctioning off a **$20 bill**.
- Rules: Highest bidder gets the $20.
- **The Catch**: **Both** the highest and the second-highest bidders must pay their bids to the auctioneer.

Suppose Alice bids $1 and Bob bids $2. 
- If the auction ends now: Bob gets +$18 (gets $20, pays $2). Alice gets -$1 (pays $1, gets nothing).

If Alice is currently the "Loser" at -$1, she is tempted to bid $3. 
- If she bids $3: She would now be the "Winner." If the auction ends, she gets +$17 (gets $20, pays $3).
- Bob would now be the "Loser" at -$2.

How does this end?

### Solution: The Escalation Ladder

1.  **Stage 1: Low Bids**: Alice and Bob bid small amounts.
2.  **Stage 2: The $20 Threshold**: Once the bid reaches $19, the next person bids $20.
    - If Bob bids $20, he breaks even (+$0). Alice is at -$19.
3.  **Stage 3: The Rationality Trap**: Alice is at -$19. If she gives up, she loses $19.
    - If she bids **$21**, and Bob gives up, she gets the $20 bill. 
    - Her final result: $20 - 21 = \mathbf{-\$1}$.
    - **Crucial Insight**: Losing $1 is better than losing $19.
4.  **Stage 4: Infinite Escalation**: Bob is now at -$20. He bids $22 to "only" lose $2.

### Answer

This is a **War of Attrition**. There is no pure strategy equilibrium. In experiments, this auction often ends with two people bidding **hundreds of dollars** for a single $20 bill. The only "rational" way to win is to not play, or to make an opening bid so high ($21+) that the other player doesn't even start.

---

## Connections

### Related to
- **Sunk Cost Fallacy**: Continuing to fight because you already spent so much.
- **Escalation of Commitment**: Common in failed software projects or wars.

---

## Applications

### Industry Context

**The Uber vs. Lyft Price War (2014-2019)**
Real-world problem: Two ride-sharing companies spending billions on "Driver Incentives" to drive the other out of the market.
How game theory applies: This was a War of Attrition. Both companies were losing money on every ride, hoping the other would run out of VC cash first. The "Winner" would then have a monopoly. Eventually, they reached a "Peace" (Attrition Equilibrium) because the cost of fighting further was higher than the value of the monopoly.

**Patent Litigation (Samsung vs. Apple)**
Real-world problem: Two giants sue each other in 10 countries for years.
How game theory applies: Legal fees are the "Cost of Attrition." Often, the goal isn't to win the patent case, but to make the process so expensive for the competitor that they concede and agree to a cross-licensing deal.

---

## Interview Relevance

### Question Types

**Strategy / Management Interviews**
*   "We have a competitor who just lowered their price by 20%. Should we match them?"
*   *Game Theory Angle*: Identify this as a potential **War of Attrition**. Ask: "What is our relative cash runway vs. theirs?" and "What is the value of the market share we are fighting for?" If the cost of the price war exceeds the market value, suggest a **Differentiation Strategy** instead of matching, to exit the attrition game.
