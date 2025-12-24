## Worked Example: Stackelberg vs. Cournot

### Problem Statement

Two firms, **Leader (L)** and **Follower (F)**, produce the same product.
- **Demand**: $P = 120 - (q_L + q_F)$
- **Marginal Cost**: $c = 0$ (for simplicity).

1.  What are the quantities if they move **simultaneously** (Cournot)?
2.  What are the quantities if the **Leader moves first** (Stackelberg)?

### Solution

**Step 1: Simultaneous Move (Cournot Equilibrium)**
Both firms maximize: $\pi = (120 - q_i - q_j)q_i$.
Taking the derivative: $120 - 2q_i - q_j = 0 \implies q_i = (120 - q_j) / 2$.
Since they are identical: $q_L = (120 - q_L) / 2 \implies 2q_L = 120 - q_L \implies \mathbf{q_L = q_F = 40}$.
- **Total Output**: 80.
- **Profit**: $40 \times (120 - 80) = \mathbf{1600}$ each.

**Step 2: Sequential Move (Stackelberg Equilibrium)**
- **Part A: Follower's Reaction**. If the Leader chooses $q_L$, the Follower will choose $q_F = (120 - q_L) / 2$.
- **Part B: Leader's Optimization**. The Leader knows this, so they maximize:
    - $\pi_L = (120 - q_L - q_F)q_L$
    - $\pi_L = (120 - q_L - \frac{120 - q_L}{2})q_L$
    - $\pi_L = (60 - 0.5q_L)q_L = 60q_L - 0.5q_L^2$
- **Part C: Solve for q_L**. 
    - $\frac{d\pi_L}{dq_L} = 60 - q_L = 0 \implies \mathbf{q_L = 60}$.
- **Part D: Solve for q_F**.
    - $q_F = (120 - 60) / 2 = \mathbf{30}$.

### Answer

- **Cournot (Simultaneous)**: Both produce 40. Profit is 1600 each.
- **Stackelberg (Sequential)**: Leader produces **60**, Follower produces **30**. 
- **Profit**: Leader wins **1800** (+$200$), Follower only gets **900** (-$700$).

Moving first allowed the Leader to "steal" market share from the Follower and increase their total profit.

---

## Connections

### Related to
- **Cournot Competition**: The simultaneous version of the same market.
- **First-Mover Advantage**: The primary lesson of the Stackelberg model.

---

## Applications

### Industry Context

**Semiconductor Fab Construction (TSMC / Intel)**
Real-world problem: Deciding how much "Capacity" to build for the next 5 years.
How game theory applies: This is a Stackelberg game. TSMC "moves first" by announcing a $40B investment in a new factory (Leader). Intel (Follower) observes this and must decide whether to match it (which might oversupply the market and crash prices) or scale back their own plans to keep the industry profitable. By *committing* to the physical factory, TSMC captures the market.

**Feature Launch in SaaS**
Real-world problem: A big player (e.g., Salesforce) and a small player are developing the same feature.
How game theory applies: If Salesforce announces and launches the feature first (Stackelberg Leader), the small player might realize they can't win on volume and shift their focus to a "niche" integration (Follower).

---

## Interview Relevance

### Question Types

**BizOps / Strategy Interviews**
*   "As the market leader, how do you prevent a new startup from entering your space?"
*   *Game Theory Angle*: Use the **Stackelberg logic**. Explain that you should use your first-mover advantage to **Over-invest** in capacity or features. By "flooding" the market with your product early, you make the potential profit for the second mover (the startup) so low that it is no longer rational for them to enter.
