## Worked Example: Price of Anarchy in a 2-Link Network

### Problem Statement

1 unit of traffic needs to go from A to B.
- **Link 1**: Latency $L_1(s) = s$ (Delayed by the amount of traffic on it).
- **Link 2**: Latency $L_2(s) = 1$ (Fixed delay).

Calculate the PoA.

### Solution

**Step 1: Nash Equilibrium**
Selfish agents will choose the link with the smallest latency. They will stay on Link 1 until $s = 1$.
- Total Cost (Selfish) = $s \times L_1(s) + (1-s) \times L_2(s) = 1 \times 1 + 0 = \mathbf{1}$.

**Step 2: Social Optimum**
Minimize $f(s) = s^2 + (1-s) \times 1 = s^2 - s + 1$.
- $f'(s) = 2s - 1 = 0 \implies s = 0.5$.
- Total Cost (Optimum) = $(0.5)^2 + (1-0.5) = 0.25 + 0.5 = \mathbf{0.75}$.

**Step 3: PoA Calculation**
$PoA = 1 / 0.75 = \mathbf{1.33}$ (or $4/3$).

### Answer

In this network, selfish behavior leads to a **33% increase** in total latency.

---

## Connections

### Related to
- **Routing Games**: The most common domain for PoA analysis.
- **Braess Paradox**: A specific network phenomenon that increases PoA.

---

## Applications

### Industry Context

**Internet Peering (BGP)**
Real-world problem: Packets choose the "Shortest Path" through the internet based on the number of hops (AS_PATH).
How game theory applies: This is often selfish routing. The path with the fewest hops might be highly congested, while a longer path is empty. The **Price of Anarchy** on the internet is the extra milliseconds of latency we all experience because routers don't coordinate globally.

---

## Interview Relevance

### Question Types

**Distributed Systems Interviews**
*   "We have a fleet of 1000 workers and 10 queues. How do we ensure the total work time is minimized?"
*   *Game Theory Angle*: Mention that if workers pick queues "Selfishly" (e.g., just looking at the shortest queue length), you are at a Nash Equilibrium. Discuss the **Price of Anarchy** of this approach. Mention that a centralized scheduler can achieve a 25-30% improvement by directing workers to queues that might look longer but have faster "throughput" types.
