## Worked Example: Calculating the Price of Anarchy in a Communication Network

### Problem Statement

A shared communication channel connects two routers. 
- Total packet flow is **1 unit**.
- There are two parallel links:
    1.  **Fiber Link (F)**: Latency $L_F(s) = s$. (If 100% of traffic uses it, delay is 1).
    2.  **Copper Link (C)**: Latency $L_C(s) = 1$. (Fixed delay of 1).

Find the **Price of Anarchy** (PoA) between the Nash Equilibrium (selfish routing) and the Social Optimum (centralized routing).

### Solution

**Step 1: Find the Nash Equilibrium**
In equilibrium, selfish packets will choose the link with the smallest latency. They will move to the Fiber Link until $L_F(s) = L_C(s)$.
$$s = 1$$
So, **100% of traffic** uses the Fiber Link.
- Average Latency: **1**.
- **Social Cost (Selfish)**: $1 \times 1 = \mathbf{1}$.

**Step 2: Find the Social Optimum**
We want to minimize $Total Cost = s \cdot (s) + (1-s) \cdot 1$.
$f(s) = s^2 + 1 - s$.
Take the derivative and set to zero:
$f'(s) = 2s - 1 = 0 \implies \mathbf{s = 0.5}$.
- Half the traffic uses Fiber (latency 0.5).
- Half the traffic uses Copper (latency 1.0).
- **Social Cost (Optimum)**: $(0.5 \times 0.5) + (0.5 \times 1.0) = 0.25 + 0.5 = \mathbf{0.75}$.

**Step 3: Calculate Price of Anarchy**
$$PoA = \frac{\text{Selfish Cost}}{\text{Optimal Cost}} = \frac{1}{0.75} = \mathbf{1.33} \text{ (or } 4/3 \text{)}$$

### Answer

The Price of Anarchy is **1.33**. This means that selfish behavior results in a network that is **33% slower** than it could be with a central controller. This is a classic result for networks with linear latency functions.

---

## Connections

### Related to
- **Pigovian Taxes**: In a network, this works by charging a fee to "Fiber" users until they naturally split 50/50.
- **Braess Paradox**: A more counter-intuitive version where adding a *third* link can make PoA even worse.

---

## Applications

### Industry Context

**Load Balancing (NGINX / HAProxy)**
Real-world problem: A web cluster has one fast server and several slow ones.
How game theory applies: If the load balancer is "too simple" (always picks the fastest available), it might overload the fast server while the slow ones sit idle, leading to a high PoA. Sophisticated "Least-Loaded" algorithms try to minimize this inefficiency.

**Blockchain (Ethereum Block Priority)**
Real-world problem: Every user wants their transaction in the next block.
How game theory applies: The Ethereum gas market is a game. Because every user is selfish, the "Price of Anarchy" is paid in the form of extremely high gas fees during busy periods. Layer 2 solutions attempt to lower this PoA by batching transactions centrally.
