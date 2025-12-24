## Worked Example: Credibility in a Strike Negotiation

### Problem Statement

A **Labor Union** is negotiating with a **Factory Owner**.
- **Stage 1**: The Union demands a **$5/hour raise**.
- **Stage 2**: The Owner must choose to **Accept** or **Reject**.
- **Stage 3**: If the Owner rejects, the Union chooses to **Strike** or **Back Down**.

**Payoffs (Union, Owner)**:
- Union demands, Owner accepts: **(+5, -5)**.
- Owner rejects, Union backs down: **(0, 0)**.
- Owner rejects, Union strikes: **(-10, -50)**. (The Union loses wages, but the Owner loses massive production).

The Union says: "We will strike if you don't give us the raise!" Is this threat credible?

### Solution

**Step 1: Backward Induction**
We look at the Union's move in Stage 3 (after a rejection).
- Choice 1: Back Down (Payoff 0).
- Choice 2: Strike (Payoff -10).
- Since $0 > -10$, a **Rational** Union will always back down.

**Step 2: Conclusion**
The threat to strike is **Non-Credible**.
Consequently, in Stage 2, the Owner will rationally **Reject** the demand, knowing the Union will just back down and return to work at $0 raise.

**Step 3: Making the Threat Credible**
How can the Union win? They must **Commit**.
Suppose the Union sets up a "Strike Fund" that pays workers during the strike. 
- New payoff for Striking = **-2** (instead of -10).
- Wait, that's still worse than 0. The Union needs to make "Backing Down" worse than "Striking."
- If the Union leaders sign a public pledge: "We will resign in shame if we back down without a raise," and the disutility of resignation is **-15**.
- New Payoff for Backing Down: **-15**.
- New Payoff for Striking: **-10**.
- **Now**, Striking is better than Backing Down. The threat is **Credible**.

### Answer

In the original game, the threat is empty. The Owner will call the bluff. To make it credible, the Union must increase the "Cost of Retreating" or decrease the "Cost of Fighting." Only then will the Owner be forced to accept the $5 raise in Stage 2.

---

## Connections

### Related to
- **Subgame Perfect Equilibrium**: The formal concept used to disprove non-credible threats.
- **Commitment Devices**: Tools used to turn cheap talk into credible threats.

---

## Applications

### Industry Context

**API Stability (Meta/Google)**
Real-world problem: A platform (Meta) says: "We will never change this API." Developers are afraid to build on it because the promise is time-inconsistent (Meta might want to charge for it later).
How game theory applies: Meta makes the promise credible by **"Going Open Source."** By giving the code away, they make it physically impossible (or extremely costly) to "take it back" or charge for it, making their commitment to stability credible to the developer community.

**The "Poison Pill" in M&A**
Real-world problem: A company (Target) wants to prevent a hostile takeover by Company B.
How game theory applies: The Target creates a "Poison Pill"—a rule that says "If anyone buys 20% of our shares, we will issue massive new shares to everyone *except* the buyer, diluting them into oblivion." This threat is highly credible because it is **Automatic** (written into the corporate charter). Company B avoids the takeover because the threat is no longer a choice—it's a certainty.

---

## Interview Relevance

### Question Types

**Senior Management / Negotiation Interviews**
*   "Your biggest client is demanding a 50% discount and says they will leave if you don't give it to them. How do you respond?"
*   *Game Theory Angle*: Evaluate if the threat is **Credible**. Ask: "What are their switching costs?" and "Do they have an alternative supplier ready to go?" If their switching cost is $1M and your discount is only worth $100k, their threat to leave is **Non-Credible**. You should hold your ground. If their threat IS credible (e.g., they just signed a deal with a competitor), you should look for a **Commitment** to keep them (e.g., a tiered loyalty program).
