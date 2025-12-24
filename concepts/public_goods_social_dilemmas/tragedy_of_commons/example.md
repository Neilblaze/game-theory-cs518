## Worked Example: Over-Fishing a Shared Lake

### Problem Statement

Two fishermen, **A** and **B**, share a small lake.
There are **10 tons of fish** in the lake.
- If they both fish **Sustainably (S)**, they each get 3 tons, and the lake replenishes for next year.
- If one fishes **Aggressively (A)** and the other Sustainably, the Aggressor gets 6 tons, the Sustainable one gets 1 ton, and the lake is damaged.
- If both fish **Aggressively**, they each get 4 tons, and the lake is destroyed (0 fish next year).

Find the Nash Equilibrium.

### Solution

**Step 1: Construct the Payoff Matrix**

| A \ B | Sustainable (S) | Aggressive (A) |
| :--- | :---: | :---: |
| **Sustainable (S)** | (3, 3) | (1, 6) |
| **Aggressive (A)** | (6, 1) | (4, 4) |

**Step 2: Analyze Dominant Strategies**
- **From A's perspective**:
    - If B plays S, A prefers A (6 > 3).
    - If B plays A, A prefers A (4 > 1).
    - **Result**: Aggressive is a dominant strategy for A.
- **From B's perspective**:
    - The matrix is symmetric. Aggressive is a dominant strategy for B.

### Answer

The Nash Equilibrium is **(Aggressive, Aggressive)**. 
Even though they both know that (Sustainable, Sustainable) yields a total of 6 tons and a healthy lake, the individual incentive to "get ahead" leads them to the (4, 4) outcome where the lake is destroyed.

---

## Connections

### Related to
- **Prisoner's Dilemma**: Structurally, the tragedy of the commons is a multi-player Prisoner's Dilemma.
- **Social Welfare**: The equilibrium is **Pareto Inefficient**.

---

## Applications

### Industry Context

**Cloud Storage (The "Free tier" problem)**
Real-world problem: A company offers "Unlimited" storage to users.
How game theory applies: Users treat the storage as a "Commons." They upload large irrelevant files (backups of junk). The storage fills up, costs skyrocket, and the company is forced to cancel the free tier for everyone. This is Why Google Photos and Dropbox moved away from true unlimited plans.

**Antibiotic Resistance**
Real-world problem: People taking antibiotics for a viral cold.
How game theory applies: For the individual, taking the pill might provide a "peace of mind" (small benefit). But it contributes to the mutation of bacteria (Shared Cost). The "Commons" here is the **effectiveness** of antibiotics. Because everyone consumes them selfishly, the resource is being depleted for the group.

---

## Interview Relevance

### Question Types

**Strategy / Product Design Interviews**
*   "We want to build a feature where users can request a callback from support. How do we prevent everyone from spamming the button?"
*   *Game Theory Angle*: Identify this as a **Tragedy of the Commons**. If the button is "Free," users will spam it (Dominant Strategy). You must create a "Cost"—either a literal fee, or a limited number of "Tokens" per month, or a priority system that penalizes frequent users. This internalizes the cost of the shared resource (support agent time).
