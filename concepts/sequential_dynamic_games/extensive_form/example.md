## Worked Example: Representing a Simultaneous Game in Extensive Form

### Problem Statement

Take the classic **Prisoner's Dilemma** matrix:

| | Defect | Cooperate |
| :--- | :---: | :---: |
| **Defect** | (1, 1) | (5, 0) |
| **Cooperate** | (0, 5) | (3, 3) |

How do we represent this "simultaneous" game as an **Extensive Form** game tree?

### Solution

Even though the players act at the same time, we can model it as if Player 1 moves first and Player 2 moves second, but **Player 2 doesn't know what Player 1 did.**

**Step 1: The Root Node (Player 1)**
- Node 0 (P1): Branch **C** (Cooperate) and Branch **D** (Defect).

**Step 2: The Decision Nodes (Player 2)**
- After Branch C, there is a Node 2_c (P2). P2 chooses **c** or **d**.
- After Branch D, there is a Node 2_d (P2). P2 chooses **c** or **d**.

**Step 3: The Information Set**
To make the game simultaneous, we must put Node 2_c and Node 2_d into the **Same Information Set**. 
In a diagram, this is usually shown as a dotted line connecting the two nodes or a circle encompassing them. 
This tells us: "Player 2 knows it is their turn to choose between c and d, but they don't know if they are at the node following C or the node following D."

**Step 4: The Payoffs**
- (C, c) -> **(3, 3)**
- (C, d) -> **(0, 5)**
- (D, c) -> **(5, 0)**
- (D, d) -> **(1, 1)**

### Answer

This tree is a perfect representation of the simultaneous Prisoner's Dilemma. It highlights that **Imperfect Information** in a sequential tree is mathematically equivalent to **Simultaneous Action**.

---

## Connections

### Related to
- **Normal Form (Matrix)**: The alternative representation of the same logic.
- **Information Sets**: The tool that makes extensive form flexible enough for all games.

---

## Applications

### Industry Context

**API Protocol Design**
Real-world problem: Designing a handshake between two services (Service A and Service B).
How game theory applies: This is an extensive form game. Service A sends a request. Service B responds. If Service A doesn't get a response, they have an **Information Set** problem—did the request fail to reach B, or did B's response fail to reach A? Mapping this out as an Extensive Form tree helps engineers discover "Race Conditions" and "Deadlocks" by analyzing every possible leaf node.

---

## Interview Relevance

### Question Types

**Backend / Distributed Systems Interviews**
*   "Explain the difference between a game of perfect information and a game of imperfect information using a tree diagram."
*   *Game Theory Angle*: Use the example of **Chess** (all nodes in their own info sets) vs. **Poker** (opponent's move to deal a card creates an info set for you). Explain that in system design, "Imperfect Information" is everywhere because of network latency—you can never be 100% sure of the global state at your local node.
