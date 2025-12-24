## Worked Example: Balancing 10 Tasks on 2 Servers

### Problem Statement

You have **10 identical tasks** (size = 1 unit each) to assign to two servers.
- **Server A (Fast)**: Speed $s_A = 2$. Load $L_A = n_A / 2$.
- **Server B (Slow)**: Speed $s_B = 1$. Load $L_B = n_B / 1$.

Find the Nash Equilibrium and the total time to finish all tasks.

### Solution

**Step 1: Set Up the Indifference Condition**
In a Nash Equilibrium, the load (time spent) on both servers must be approximately equal (since tasks are discrete).
$$L_A \approx L_B$$
$$\frac{n_A}{2} \approx \frac{n_B}{1}$$

**Step 2: Use the Constraint**
We know $n_A + n_B = 10$.
Substitute $n_B = 10 - n_A$ into the equilibrium equation:
$$\frac{n_A}{2} = 10 - n_A$$
$$n_A = 20 - 2n_A \implies 3n_A = 20 \implies n_A = 6.66$$

**Step 3: Handle Discrete Tasks**
Since we can't have 6.66 tasks, we check points near it:
- **Case 1: $n_A = 7, n_B = 3$**
    - $L_A = 7/2 = 3.5$
    - $L_B = 3/1 = 3.0$
    - Is it a Nash Equilibrium? If a task from A moves to B, B's load becomes $4.0$. $3.5 < 4.0$, so they won't move. If a task from B moves to A, A's load becomes $8/2 = 4.0$. $3.0 < 4.0$, so they won't move. **Stable.**
- **Case 2: $n_A = 6, n_B = 4$**
    - $L_A = 6/2 = 3.0$
    - $L_B = 4/1 = 4.0$
    - Is it stable? A task from B would move to A because $L_A$ would become $7/2 = 3.5$, which is less than its current $4.0$. **Unstable.**

### Answer

The Nash Equilibrium is **7 tasks on the fast server and 3 on the slow server**. The "Makespan" (the time when the last task finishes) is **3.5 units**.

---

## Connections

### Related to
- **Congestion Games**: The family of games where this belongs.
- **Makespan Minimization**: The standard optimization goal in computer science.

---

## Applications

### Industry Context

**Microservice Scaling (Kubernetes HPA)**
Real-world problem: Dividing incoming web traffic between many "Pods."
How game theory applies: Each packet is a player. Each Pod is a server. If the HPA (Horizontal Pod Autoscaler) is too slow, we get a "Thundering Herd" problem where too many connections hit a single Pod, crashing it. Load balancing algorithms (like Power of Two Choices) are designed to reach Nash Equilibrium faster and with less overhead than checking every single Pod.

**Distributed Machine Learning (All-Reduce)**
Real-world problem: Splitting a large gradient update across 100 GPUs.
How game theory applies: If some GPUs are slower than others (Stragglers), the whole training slows down. We use load-balancing game theory to "Redundantly" assign tasks so that the Nash Equilibrium doesn't get bottlenecked by the slowest machine.

---

## Interview Relevance

### Question Types

**Software Engineering / SRE Interviews**
*   "You have a fleet of servers with different CPU generations. How do you distribute traffic?"
*   *Game Theory Angle*: Discuss that assigning purely by "Round Robin" is bad because the slower CPUs will lag. You should assign based on **Current Load**, effectively letting the packets find the Nash Equilibrium of the system.
