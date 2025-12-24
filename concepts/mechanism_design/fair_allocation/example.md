## Worked Example: Dividing a House in a Breakup (Adjusted Winner)

### Problem Statement

Two people, **Alice** and **Bob**, are dividing three high-value assets. They must assign 100 points total to the items based on how much they want them.

| Item | Alice's Points | Bob's Points |
| :--- | :---: | :---: |
| **House** | 50 | 40 |
| **Car** | 20 | 50 |
| **Art** | 30 | 10 |
| **Total** | **100** | **100** |

How should the assets be distributed so that the result is **Equitable** and **Envy-Free**?

### Solution

**Step 1: Initial Allocation**
We give each item to the person who gave it more points.
- **House**: Alice (50 points)
- **Car**: Bob (50 points)
- **Art**: Alice (30 points)

**Current Scores**:
- Alice: $50 + 30 = \mathbf{80}$
- Bob: **50**

**Step 2: Balance the Values**
Alice has too much value (80 vs 50). We must move some value from Alice to Bob.
We look at the items Alice has and find the one with the smallest ratio of $\frac{\text{Alice's Points}}{\text{Bob's Points}}$.
- House Ratio: $50/40 = 1.25$
- Art Ratio: $30/10 = 3.0$

The **House** is the contested item because its values are closest. We will transfer a fraction $x$ of the house from Alice to Bob until their points are equal.

**Step 3: Solve for $x$**
Let $x$ be the portion of the house Alice keeps.
Alice's New Score: $50x + 30$
Bob's New Score: $50 + 40(1-x)$

$50x + 30 = 50 + 40 - 40x$
$50x + 30 = 90 - 40x$
$90x = 60 \implies \mathbf{x = 2/3}$.

### Answer

- **Alice gets**: The **Art** and **2/3** of the ownership value of the **House**.
- **Bob gets**: The **Car** and **1/3** of the ownership value of the **House**.
- **Final Points**: Both receive **63.3 points** (according to their own valuations).

This division is **Envy-Free** (neither thinks the other's pile is worth more) and **Equitable** (they both get the same utility score).

---

## Connections

### Related to
- **Knotter-Steinhaus (Lone Divider)**: A more complex version for 3+ players.
- **Envy-Freeness**: The gold standard of fair division.

---

## Applications

### Industry Context

**Divorce and Estate Settlements**
Real-world problem: Dividing a family estate when siblings don't agree on the value of a piano vs. a bank account.
How game theory applies: Lawyers use the Adjusted Winner procedure (or variants) to ensure both parties feel the split is "fair." Because the parties assign their own points, they can't complain that the lawyer "undersold" an item they loved.

**Cloud Instance Preemption (AWS Spot Instances)**
Real-world problem: Two users want the same high-memory GPU.
How game theory applies: This is a resource allocation problem. AWS uses a "Price" as the divider. The person who values the resource more (bids more) gets it, while the other is "Fairly" compensated by not having to pay.

---

## Interview Relevance

### Question Types

**BizOps / Finance / Supply Chain Interviews**
*   "How do you split a shared marketing budget between five different branches with different sizes?"
*   *Game Theory Angle*: Discuss **Proportionality** vs. **Equity**. Mention that a simple proportional split (by branch size) might be "unfair" if the smallest branch has the highest growth potential. Suggest using a **Bespoke Point-Allocation** system where branches bid for budget based on expected ROI, similar to Fair Allocation algorithms.
