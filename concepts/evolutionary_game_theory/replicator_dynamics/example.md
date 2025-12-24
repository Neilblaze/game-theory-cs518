## Worked Example: Dynamics of Rock-Paper-Scissors

### Problem Statement

Consider a population playing **Rock-Paper-Scissors**.
The payoff matrix (Zero-Sum) is:
- Win: +1
- Draw: 0
- Lose: -1

If the population starts with **40% Rock, 40% Paper, 20% Scissors**, what direction will the replicator dynamics move?

### Solution

**Step 1: Calculate Fitness of each strategy**
- **$f_R$**: (vs 40% R, 40% P, 20% S) = $0.4(0) + 0.4(-1) + 0.2(1) = \mathbf{-0.2}$.
- **$f_P$**: (vs 40% R, 40% P, 20% S) = $0.4(1) + 0.4(0) + 0.2(-1) = \mathbf{0.2}$.
- **$f_S$**: (vs 40% R, 40% P, 20% S) = $0.4(-1) + 0.4(1) + 0.2(0) = \mathbf{0}$.

**Step 2: Calculate Average Population Fitness ($\bar{f}$)**
$\bar{f} = 0.4(-0.2) + 0.4(0.2) + 0.2(0) = -0.08 + 0.08 + 0 = \mathbf{0}$.
(Note: Average fitness in a zero-sum game is always zero if everyone is symmetric).

**Step 3: Calculate Rates of Change ($\dot{x}$)**
- $\dot{x}_R = 0.4 \times [-0.2 - 0] = \mathbf{-0.08}$ (Rock is shrinking).
- $\dot{x}_P = 0.4 \times [0.2 - 0] = \mathbf{0.08}$ (Paper is growing).
- $\dot{x}_S = 0.2 \times [0 - 0] = \mathbf{0}$ (Scissors stays flat temporarily).

### Answer

In the next instant, the population of **Paper will increase**, **Rock will decrease**, and Scissors will remain temporarily stable. However, as Paper increases, Rock will find itself even more disadvantaged, while Scissors will suddenly find more "Paper" to prey on, causing the Scissors population to start growing later. This leads to the famous **Orbital Cycles** of Rock-Paper-Scissors.

---

## Connections

### Related to
- **Hamiltonian Systems**: The Rock-Paper-Scissors replicator dynamics are a conservative system (energy is conserved).
- **Chaos Theory**: In more complex games, replicator dynamics can lead to strange attractors.

---

## Applications

### Industry Context

**Algorithmic Trading (Strategy Decay)**
Real-world problem: A trading strategy (e.g., Mean Reversion) works for a year and then starts losing money.
How game theory applies: The market is a population of strategies. If a strategy $i$ is very successful, more capital flows into it ($x_i$ increases), following replicator dynamics. Eventually, so much capital is in the strategy that the "Fitness" $f_i$ drops (since you are all fighting over the same signals). The system inevitably moves toward a Nash Equilibrium where all active strategies have equal (low) returns.

**Content Recommendations (Click-through Cycles)**
Real-world problem: Users get bored of a certain type of content (e.g., "Prank videos") after a while.
How game theory applies: The recommendation algorithm is the replicator engine. High-fitness content (more clicks) grows. But as it grows, "User Fatigue" sets in, lowering its fitness. Replicator dynamics explain why content trends cycle through phases rather than staying on one "Optimal" type forever.

---

## Interview Relevance

### Question Types

**Quantitative / Research Interviews**
*   "Describe the long-term behavior of a system where agents always copy the most successful agent."
*   *Game Theory Angle*: This is **Replicator Dynamics**. You should discuss whether the system has a **Stable Equilibrium** (like a coordination game) or will cycle forever (like Rock-Paper-Scissors). Mention that "copying success" doesn't necessarily lead to the social optimum, but to a Nash Equilibrium.
