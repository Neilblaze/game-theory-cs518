## Worked Example: Cooperation with a Chance of Death

### Problem Statement

Two startups, **Alpha** and **Beta**, are sharing a workspace. 
- They can **Clean (C)** or **Litter (L)**.
- If both Clean: Payoff (2, 2).
- If one Litters: Payoff (3, 0).
- If both Litter: Payoff (1, 1).

The startups don't know how long they will be in business. There is a **20% chance** that both startups go bankrupt at the end of each month.
This is an **Infinitely Repeated Game** where the "probability of continuation" $p = 0.8$.

Can they maintain a (Clean, Clean) equilibrium?

### Solution

**Step 1: Calculate the effective Discount Factor**
The effective discount factor $\delta$ is the product of the "Time Value of Money" ($\beta$) and the "Probability of Continuation" ($p$). For simplicity, let's assume $\beta = 1$.
So $\delta = p = 0.8$.

**Step 2: Value of Cooperation**
$$V_{Clean} = \frac{2}{1 - 0.8} = \frac{2}{0.2} = \mathbf{10}$$

**Step 3: Value of Littering (using Grim Trigger)**
If Startup Alpha Litters today:
- Today: Get **3**.
- Tomorrow onwards: Both litter forever. Get **1**.
$$V_{Litter} = 3 + \frac{\delta \times 1}{1 - \delta} = 3 + \frac{0.8}{1 - 0.8} = 3 + 4 = \mathbf{7}$$

**Step 4: Comparison**
Since $V_{Clean} (10) > V_{Litter} (7)$, cooperation is **Sustainable**.

### Answer

Yes, (Clean, Clean) is an equilibrium. 
**Crucial Note**: If the chance of bankruptcy increased to 60% ($p=0.4$):
- $V_{Clean} = 2 / 0.6 = 3.33$.
- $V_{Litter} = 3 + (0.4 / 0.6) = 3 + 0.66 = 3.66$.
In this case, cooperation would **Fail** because the "Future" is too uncertain to act as a deterrent.

---

## Connections

### Related to
- **Trigger Strategies**: The method used to enforce the clean workspace.
- **Sustainability**: The mathematical definition of when cooperation works.

### Leads to
- **Reputation Games**: How this changes if new startups enter the office and observe the history.

---

## Applications

### Industry Context

**Corporate Joint Ventures**
Real-world problem: Sony and Ericsson making phones (Sony-Ericsson).
How game theory applies: JV partners face a repeated prisoner's dilemma. If they think the technology will be obsolete in 2 years ($\delta$ is low), they will try to "steal" tech from each other. If they think the market will last forever, they stay cooperative.

**SaaS Churn**
Real-world problem: Keeping a customer vs. charging them a hidden fee.
How game theory applies: A customer is an infinite-repetition game. If the company thinks the customer will stay for 10 years, they will be extremely honest. If the company is going bankrupt in 3 months, they might "loot" their customers with hidden charges.

---

## Interview Relevance

### Question Types

**Product Management Interviews**
*   "Should we prioritize a 'Viral Loop' that tricks users or a 'Retention Engine' that builds value?"
*   *Game Theory Angle*: A viral loop that tricks users is a 1-shot game. A retention engine is an **Infinitely Repeated Game**. Since modern tech valuations are based on LTV (Life Time Value), the "Repeated Game" strategy of building trust is mathematically superior for the company's valuation.
