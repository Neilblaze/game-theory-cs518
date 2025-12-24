## Worked Example: Allocating Bandwidth in a CDN

### Problem Statement

A Content Delivery Network (CDN) has **100 Gbps** of capacity. 
Two customers are competing for it:
- **StreamCo**: Wants as much as possible to stream video. Their utility is $U_S(b) = 10 \times \sqrt{b}$ (logarithmic, high value for first 10Gbps, then tapers off).
- **UpdateCo**: Wants as much as possible for game downloads. Their utility is $U_U(b) = 2 \times b$ (linear, consistent value per Gbps).

How should the 100 Gbps be allocated to maximize social welfare?

### Solution

**Step 1: Set up the optimization**
We want to maximize $Total Utility = 10\sqrt{b_S} + 2b_U$.
Subject to: $b_S + b_U \leq 100$.

Substitute $b_U = 100 - b_S$:
$$f(b_S) = 10\sqrt{b_S} + 2(100 - b_S)$$
$$f(b_S) = 10b_S^{1/2} + 200 - 2b_S$$

**Step 2: Take the derivative and set to zero**
$$f'(b_S) = 5b_S^{-1/2} - 2 = 0$$
$$\frac{5}{\sqrt{b_S}} = 2$$
$$\sqrt{b_S} = 2.5$$
$$b_S = 6.25 \text{ Gbps}$$

**Step 3: Calculate remaining bandwidth**
$b_U = 100 - 6.25 = 93.75 \text{ Gbps}$.

### Answer

The socially optimal allocation is **6.25 Gbps for StreamCo** and **93.75 Gbps for UpdateCo**.
Even though StreamCo's multiplier (10) is much higher than UpdateCo's (2), their "marginal utility" drops very fast. After the first 6.25 Gbps, every additional Gbps is worth less to them than it is to UpdateCo.

---

## Connections

### Related to
- **Pareto Efficiency**: The allocation (6.25, 93.75) is on the Pareto frontier.
- **Congestion Games**: If the total bandwidth was shared without rules, they would collide.

### Leads to
- **Kelly Criterion**: A way to think about resource allocation in probability and betting.

---

## Applications

### Industry Context

**Operating System Scheduling**
Real-world problem: A CPU allocating cycles between a background virus scan (UpdateCo) and an active UI (StreamCo).
How game theory applies: The OS gives the UI just enough high-priority cycles to feel "smooth" (high early utility) and then lets the background task soak up the rest.

**Electricity Grids**
Real-world problem: Allocating power during a heatwave.
How game theory applies: Hospitals (High value) get priority, then essential services, then residential AC (Proportional fairness).

---

## Interview Relevance

### Question Types

**Backend/Distributed Systems Interviews**
*   "You have a multi-tenant database. How do you prevent one 'noisy neighbor' from taking all the resources?"
*   *Game Theory Angle*: You can't just limit everyone to 10%. That's inefficient if others aren't using their share. You use **Max-Min Fairness** or **Deficit Round Robin** to ensure that everyone gets their fair share when busy, but can use more when the system is idle.
