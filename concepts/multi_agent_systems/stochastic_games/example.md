## Worked Example: A Two-Agent Grid World

### Problem Statement

Two robots (**A** and **B**) are in a 1D grid of 3 cells: `[1] [2] [3]`.
- Robot A starts at `[1]`. Goal is to reach `[3]`.
- Robot B starts at `[3]`. Goal is to reach `[1]`.
- In each round, they can move **Left**, **Stay**, or **Right**.
- If they both try to enter cell `[2]` at the same time, they **Collide** and stay in their previous cells.

Analyze the state transition if both move toward their goals.

### Solution

**Step 1: Define the State**
State $S_0 = (1, 3)$. (A is in 1, B is in 3).

**Step 2: Define the Joint Actions**
- Agent A: Move Right (R)
- Agent B: Move Left (L)
- Joint Action $a = (R, L)$.

**Step 3: Calculate the Transition**
The transition is **Stochastic** (or deterministic in this simple case).
- Both R and L would lead to cell `[2]`.
- According to the rule, they **Collide**.
- $P(S_0 | S_0, a) = 1.0$.
- The system stays in state $(1, 3)$ forever if they both blindly rush for the goal!

**Step 4: Finding the Equilibrium Strategy**
To reach their goals, they must play a coordination game in cell `[1]` and `[3]`.
- One must **Stay** while the other **Moves**.
- The reward for reaching the goal is +100.
- The "Game" is deciding who gets to go first.

### Answer

This stochastic game illustrates how local conflicts (collision in cell 2) can create global stalemates. The Nash Equilibrium requires a high-level strategy (like "A goes first") that spans across multiple states.

---

## Connections

### Related to
- **Markov Decision Processes**: The single-agent version of this game.
- **MARL**: The field of AI that builds algorithms to solve these grid worlds.

---

## Applications

### Industry Context

**Autonomous Traffic Intersection**
Real-world problem: Four self-driving cars arrive at a 4-way stop.
How game theory applies: This is a stochastic game. The "State" is the position and velocity of all 4 cars. The "Actions" are accelerate/brake. If they use a simple greedy policy, they might all brake at once (Deadlock) or all go at once (Collision). The system must reach a coordinated Nash Equilibrium (usually through V2V communication) where one car becomes the "Leader" for that state.

**Automated Warehouses (Amazon Kiva)**
Real-world problem: Thousands of robots moving shelves in a giant grid.
How game theory applies: Amazon uses a proprietary version of "Decentralized Stochastic Games" to manage their fleet. Each robot optimizes its own path (Stochastic MDP), but it treats other robots as dynamic obstacles in a game.

---

## Interview Relevance

### Question Types

**Machine Learning / Robotics Interviews**
*   "Why is Q-Learning difficult in a multi-agent environment?"
*   *Game Theory Angle*: Mention the **Non-Stationarity**. In a stochastic game, the optimal $Q(s, a)$ for Agent A depends on the strategy $\mu_B$ of Agent B. Since Agent B is also learning and changing $\mu_B$, the "optimal" function for A is constantly moving. This is why we need algorithms like **Independent Q-Learning (IQL)** or **Centralized Critics (COMA)**.
