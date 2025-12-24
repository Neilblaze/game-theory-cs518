## Worked Example: Pigou's Example

### Problem Statement

Consider a simple network with two parallel links between a source and a destination.
- **Top Link**: Latency $L_1(x) = x$. (The delay equals the fraction of traffic).
- **Bottom Link**: Latency $L_2(x) = 1$. (A fixed delay).

Show that the Wardrop Equilibrium (Selfish) is different from the System Optimum.

### Solution

**Step 1: Find the Wardrop Equilibrium**
In equilibrium, the latency on used paths must be equal.
If any traffic is on the bottom link, then the latency on the top link must be at least 1.
- If $x$ is the traffic on the top link, we need $L_1(x) = L_2(x)$.
- $x = 1$.
- Everyone takes the top link. **Total Cost = 1**.

**Step 2: Find the System Optimum**
Minimize $Total Cost = x \cdot (x) + (1-x) \cdot 1 = x^2 - x + 1$.
- $f'(x) = 2x - 1 = 0 \implies x = 0.5$.
- Total Cost = $0.5^2 + (1-0.5) = 0.25 + 0.5 = \mathbf{0.75}$.

**Step 3: Implementing a Toll (Pigovian Tax)**
How can we force the selfish drivers to reach the 0.75 optimum?
- We add a toll $\tau$ to the top link.
- Now, drivers choose based on $Latency + Toll$.
- We want them to split 50/50, so $(0.5 + \tau) = 1 \implies \tau = 0.5$.
- By charging a 0.5-unit toll, the selfish drivers will naturally split 50/50, and the total travel time drops to 0.75.

### Answer

In the absence of tolls (Selfishness), the network is inefficient. By using **Congestion Pricing** (The Toll), we internalize the "Externality" (the delay one driver causes for others) and achieve the system optimum.

---

## Connections

### Related to
- **Price of Anarchy**: The ratio (1/0.75 = 1.33) calculated here.
- **Braess Paradox**: A more complex topology where adding edges makes this even worse.

---

## Applications

### Industry Context

**BGP Traffic Engineering**
Real-world problem: An ISP has two links to the internet. One is a fast but small 10G link, one is a slow but big 100G link.
How game theory applies: If all packets selfishly go to the 10G link, it saturates. ISPs use "Local Preference" values (Tolls) to manually shift some "Selfish" traffic to the 100G link to keep the overall network healthy.

**Waze / Google Maps Routing**
Real-world problem: If Waze tells *everyone* to take the same residential side-street shortcut, that street becomes a parking lot.
How game theory applies: Navigation apps are a "Coordination Device." To avoid a bad Nash Equilibrium, the apps might distribute different "Fastest" paths to different users to achieve something closer to a System Optimum.

---

## Interview Relevance

### Question Types

**Data Science / Ops Research Interviews**
*   "How do you determine the optimal price for a toll road?"
*   *Solution*: Discuss **Wardrop Equilibrium**. Explain that the toll should be set equal to the **Marginal Cost** that an extra vehicle imposes on all other vehicles (The Externality). This is the "Pigovian Tax" approach.
