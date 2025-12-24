## Worked Example: Calculating Price of Anarchy in a Routing Game

### Problem Statement

100 commuters travel from **Home** to **Work**.
Two routes available:
- **Highway (H)**: Travel time = 45 minutes (constant, regardless of traffic).
- **Local Road (L)**: Travel time = $x$ minutes, where $x$ is the number of cars on the road.

Find the Nash Equilibrium and calculate the Price of Anarchy.

### Solution

**Step 1: Find the Nash Equilibrium (Selfish Routing)**

In equilibrium, no driver can improve by switching routes.
- If $n$ drivers take the Local Road, travel time on L = $n$ minutes.
- Travel time on Highway = 45 minutes.

Drivers will switch to L until: $n = 45$

**Nash Equilibrium**: 
- 45 drivers on Local Road (time = 45 min)
- 55 drivers on Highway (time = 45 min)
- **Total Social Cost** = $45 \times 45 + 55 \times 45 = 2025 + 2475 = \mathbf{4500}$ person-minutes

**Step 2: Find the Social Optimum (Centralized Routing)**

A central planner minimizes total travel time:
$$\text{Total Cost} = n \cdot n + (100-n) \cdot 45$$
$$= n^2 + 4500 - 45n$$

Take derivative:
$$\frac{d}{dn} = 2n - 45 = 0$$
$$n^* = 22.5 \approx 23$$

**Social Optimum**:
- 23 drivers on Local Road (time = 23 min)
- 77 drivers on Highway (time = 45 min)
- **Total Social Cost** = $23 \times 23 + 77 \times 45 = 529 + 3465 = \mathbf{3994}$ person-minutes

**Step 3: Calculate Price of Anarchy**

$$\text{PoA} = \frac{\text{Nash Equilibrium Cost}}{\text{Social Optimum Cost}} = \frac{4500}{3994} \approx \mathbf{1.127}$$

### Answer

The **Price of Anarchy is 1.127**, meaning the selfish equilibrium is about **12.7% worse** than the optimal centrally-planned solution.

**Insight**: Even though each driver is making a rational choice, the collective outcome wastes 506 person-minutes of time every day. This is the cost of decentralization and lack of coordination.

---

## Connections

### Related to
- **Braess's Paradox**: Sometimes adding capacity makes PoA worse.
- **Congestion Pricing**: A way to reduce PoA by charging for externalities.

### Leads to
- **Mechanism Design**: How to design tolls or incentives to push the equilibrium toward the optimum.

---

## Applications

### Industry Context

**Cloud Resource Allocation (AWS / GCP)**
Real-world problem: Multiple users competing for shared CPU/memory.
How game theory applies: If users selfishly request resources, the system reaches a Nash Equilibrium that's inefficient (some resources idle, others overloaded). Cloud providers use **Pricing** (spot instances) and **Quotas** to reduce the PoA and push toward better resource utilization.

**Network Routing (BGP on the Internet)**
Real-world problem: Autonomous Systems (ISPs) choosing routes for traffic.
How game theory applies: Each ISP chooses the "Shortest Path" for their own traffic (Nash Equilibrium). But this can lead to congestion on popular links. The PoA of BGP routing has been studied—it's typically between 1.0 and 1.5, meaning the internet is reasonably efficient despite being fully decentralized.

**Cryptocurrency Mining (Bitcoin)**
Real-world problem: Miners competing for block rewards.
How game theory applies: Miners form "Pools" to reduce variance. The Nash Equilibrium is for everyone to join the largest pool. But this creates centralization risk (high PoA in terms of security). Bitcoin's design tries to keep PoA low by making solo mining still viable for large players.

---

## Interview Relevance

### Question Types

**Systems Design Interviews**
*   "Design a load balancer for a distributed system."
*   *Game Theory Angle*: Discuss that if each request greedily picks the "Least Loaded" server, you might get oscillations or inefficiency (high PoA). Mention using **Randomization** (Power of Two Choices) or **Centralized Scheduling** to reduce PoA and achieve near-optimal load distribution.

**Product Strategy Interviews**
*   "Users are gaming our referral system. How do we fix it?"
*   *Game Theory Answer*: "The current system has a Nash Equilibrium where gaming is profitable. This creates inefficiency (high PoA)—we're paying for fake referrals instead of real growth. We need to redesign the mechanism (change the rules) so that the Nash Equilibrium aligns with our goal (genuine referrals). This is classic **Mechanism Design** to reduce PoA."

---

## Common Pitfalls

### Misconception: "We should always eliminate all inefficiency."
**Correction**: Sometimes the cost of coordination (enforcement, monitoring, computation) exceeds the benefit. A PoA of 1.1 might be acceptable if achieving PoA = 1.0 requires expensive infrastructure. The goal is to balance efficiency with implementation cost.
