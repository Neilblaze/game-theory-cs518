## Worked Example: Searching for a Hider in Two Boxes

### Problem Statement

A Hider (H) is in one of two boxes: **Box 1** or **Box 2**. 
- The Searcher (S) can only open one box per day.
- If S finds H on Day 1, the cost (payoff to H) is **1**.
- If S finds H on Day 2, the cost (payoff to H) is **2**.
- The Hider can **move** to the other box at night (between Day 1 and Day 2).

What is the optimal strategy for the Searcher?

### Solution

**The Searcher's Dilemma**:
If S always searches (Box 1, then Box 2), and the Hider knows this, the Hider will start in Box 2 and move to Box 1 at night. S will fail both days!

Let's find the Mixed Strategy Equilibrium.

**Step 1: Define Strategies**
- **Searcher**: (1, 1), (1, 2), (2, 1), (2, 2) [The pairs $(x, y)$ represent which box to search on Day 1 and Day 2].
- **Hider**: (1, 2), (2, 1) [Which box to stay in on Day 1 and Day 2].

**Step 2: Payoff Matrix**(Time to find)
| S \ H | (1, 2) | (2, 1) |
| :--- | :---: | :---: |
| **(1, 2)** | 1 | 2 |
| **(2, 1)** | 2 | 1 |
| **(1, 1)** | 1 | $\infty$ (fails) |
| **(2, 2)** | $\infty$ | 1 |

*Note: S must use a strategy that eventually covers both boxes.*

**Step 3: Solve for Mixed Strategy**
Searcher plays (1, 2) with probability $p$ and (2, 1) with probability $1-p$.
The hider's payoff is equalized when $p = 0.5$.

### Answer

The Searcher should **flip a coin** on Day 1 to decide which box to start with, and then search the **other** box on Day 2.
- **Expected Time to Find**: $0.5(1) + 0.5(2) = \mathbf{1.5 \text{ days}}$.
If the Searcher was predictable, the Hider could make the time $\infty$ (by moving to where the searcher *just was*).

---

## Connections

### Related to
- **Matching Pennies**: The logic of needing to be unpredictable is the same.
- **Zero-Sum Games**: The time lost by the searcher is exactly the time gained by the hider.

---

## Applications

### Industry Context

**Database Indexing (Scans)**
Real-world problem: A database needs to find a record that might be moving between partitions (e.g., due to rebalancing).
How game theory applies: To ensure that the scan doesn't take forever, the database engine must use a randomized scan order. If the scan followed a predictable order, and the move-logic was also predictable, the record could "lag" just behind the scan pointer indefinitely (The "Livelock" problem).

**Anti-Submarine Warfare**
Real-world problem: A helicopter searching for a submarine in a sector.
How game theory applies: The helicopter uses a "Random Search Spiral." If it used a simple grid, the submarine could hear the sonar and move into a grid cell that was already searched. By randomizing, the helicopter maximizes the probability of detection per hour.

---

## Interview Relevance

### Question Types

**Backend / Reliability Engineering Interviews**
*   "You have a bug that only appears on one of 100 servers and it restarts on a new server every hour. How do you find it?"
*   *Game Theory Angle*: This is a **Mobile Search Game**. Explain that you should choose a randomized subset of servers to monitor each hour. If you monitor them in a fixed order (1, 2, 3...), and the "bug" (a script/virus) is programmed to move when it detects monitoring, you will never find it.
