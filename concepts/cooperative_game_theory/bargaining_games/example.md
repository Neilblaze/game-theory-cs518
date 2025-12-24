## Worked Example: Splitting a $100 Bonus

### Problem Statement

Two employees, **Alice** and **Bob**, worked together on a project and earned a **$100 bonus**.
- They must agree on how to split it.
- If they don't agree within 2 rounds, the bonus is forfeited.
- Each round of delay costs them $\delta = 0.9$ (a 10% discount).

Using **Rubinstein's Alternating Offers**, what is the equilibrium split?

### Solution

**Step 1: Backward Induction (Round 2)**
If they reach Round 2, Bob makes the final offer.
- The pot is now worth $100 \times 0.9 = $90$.
- Bob will offer Alice the minimum she'll accept: **$0**.
- Bob keeps **$90**.

**Step 2: Round 1 (Alice's Offer)**
Alice knows that if Bob rejects, Bob will get $90 in Round 2.
- Bob's "Continuation Value" is $90.
- Alice must offer Bob at least $90 to make him accept now.
- Alice offers: **Alice = $10, Bob = $90**.

**Step 3: Verification**
- If Bob accepts: He gets $90 now.
- If Bob rejects: He gets $90 next round (but it's worth $90 in present value).
- Bob is **indifferent**, so he accepts.

### Answer

The **Subgame Perfect Equilibrium** is for Alice to offer **(Alice: $10, Bob: $90)** in Round 1, and Bob accepts immediately.

This shows the **First-Mover Disadvantage** when there's a time discount. The player who moves first must give up most of the surplus to avoid delay.

---

## Connections

### Related to
- **Subgame Perfect Equilibrium**: The solution concept used here.
- **Discounting**: The reason the first mover is at a disadvantage.

---

## Applications

### Industry Context

**Startup Equity Negotiations**
Real-world problem: A founder and an early employee negotiating equity split.
How game theory applies: This is a bargaining game. The "Disagreement Point" is the employee walking away (Founder gets 100% but loses the employee's value). The Nash Bargaining Solution suggests the split should be proportional to each party's "Outside Option" (what they could get elsewhere).

**Mergers & Acquisitions**
Real-world problem: Two companies negotiating a merger price.
How game theory applies: The buyer makes an offer. The seller can accept or reject and wait for a better offer. But waiting has a cost (market conditions change, competitors enter). This is exactly the Rubinstein model. Investment bankers use it to calculate the "Fair Value" range.

---

## Interview Relevance

### Question Types

**Consulting / Strategy Interviews**
*   "Two divisions of a company both want to use the same budget. How should the CFO allocate it?"
*   *Game Theory Angle*: Frame this as a **Bargaining Game**. The disagreement point is "Neither division gets the budget, and it goes back to the general fund." Use the Nash Bargaining Solution: allocate proportionally to each division's marginal contribution to the company's overall value.
