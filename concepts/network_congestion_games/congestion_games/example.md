## Worked Example: Selfish Routing and the Price of Anarchy

### Problem Statement

100 drivers need to travel from Point A to Point B.
There are two possible roads:
1.  **Road High (H)**: A large highway. The travel time is always **45 minutes**, regardless of traffic ($T_H = 45$).
2.  **Road Local (L)**: A narrow street. The travel time depends on the number of cars $n$: $T_L = n / 2$.

What is the Nash Equilibrium, and what is the Price of Anarchy?

### Solution

**Step 1: Find the Nash Equilibrium**
In equilibrium, drivers will switch to Road L until its travel time equals Road H.
$$T_L = T_H$$
$$n / 2 = 45 \implies n = 90$$
So, **90 drivers** take Road L and **10 drivers** take Road H.
- Travel time for everyone: **45 minutes**.
- **Total Social Cost**: $100 \times 45 = \mathbf{4,500 \text{ minutes}}$.

**Step 2: Find the Social Optimum**
We want to minimize $Total Cost = n(n/2) + (100 - n)(45)$.
$f(n) = 0.5n^2 + 4500 - 45n$.
Take derivative and set to zero:
$f'(n) = n - 45 = 0 \implies \mathbf{n = 45}$.
- 45 drivers take Road L. Their time: $45 / 2 = 22.5$ min.
- 55 drivers take Road H. Their time: $45$ min.
- **Social Optimum Cost**: $(45 \times 22.5) + (55 \times 45) = 1,012.5 + 2,475 = \mathbf{3,487.5 \text{ minutes}}$.

**Step 3: Calculate Price of Anarchy**
$$PoA = \frac{\text{Selfish Cost}}{\text{Optimal Cost}} = \frac{4500}{3487.5} \approx \mathbf{1.29}$$

### Answer

The selfish behavior leads to a **29% increase** in total travel time for the population. This is why tools like Google Maps are valuable—by showing everyone the "fastest" route, they actually move the system closer to the Nash Equilibrium, which is better than random choice but still worse than a centrally managed "Social Optimum."

---

## Connections

### Related to
- **Braess Paradox**: How adding a new road can actually make PoA *worse*.
- **Traffic Assignment**: The industry term for solving these equilibria.

### Leads to
- **Pigovian Taxes**: The idea of "Congestion Pricing" (like in London or NYC) as a way to force selfish drivers to act in a socially optimal way.

---

## Applications

### Industry Context

**Content Delivery Networks (CDNs)**
Real-world problem: A user in Japan wants to watch a video. Should the traffic come from a server in Tokyo (busy) or Osaka (less busy but further)?
How game theory applies: Load balancers solve a congestion game. They must balance "Network Latency" (the fixed H-Road) with "Server Load" (the variable L-Road).

**Blockchain (Gas Fees)**
Real-world problem: There is limited space in a block. 
How game theory applies: Users play a congestion game where the "Cost" is the time they wait to be included. To jump the queue, they pay a gas fee. This fee acts as a dynamic price that reaches equilibrium when the cost of waiting equals the fee.

---

## Interview Relevance

### Question Types

**Backend / Infrastructure Interviews**
*   "How would you design a load balancer for a million concurrent requests?"
*   *Game Theory Angle*: Discuss why "Least Connections" is generally better than "Round Robin." Mention that the system is essentially a **Congestion Game** and the goal of the load balancer is to minimize the **Price of Anarchy** by directing traffic to under-utilized resources.
