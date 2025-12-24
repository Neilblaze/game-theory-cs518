## Worked Example: Identifying Pareto Optimal Points

### Problem Statement

Alice and Bob are splitting 4 apples and 4 oranges.
- Alice likes apples twice as much as oranges. ($U_A = 2a + 1o$)
- Bob likes oranges twice as much as apples. ($U_B = 1a + 2o$)

Consider the following two distributions:
1.  **Distribution X**: Alice gets (2a, 2o), Bob gets (2a, 2o).
2.  **Distribution Y**: Alice gets (4a, 0o), Bob gets (0a, 4o).

Is Distribution X Pareto Optimal? Is Distribution Y?

### Solution

**Step 1: Calculate Utilities for Distribution X**
- $U_A(X) = 2(2) + 1(2) = \mathbf{6}$
- $U_B(X) = 1(2) + 2(2) = \mathbf{6}$
- Total Utility = 12.

**Step 2: Calculate Utilities for Distribution Y**
- $U_A(Y) = 2(4) + 1(0) = \mathbf{8}$
- $U_B(Y) = 1(0) + 2(4) = \mathbf{8}$
- Total Utility = 16.

**Step 3: Check for Pareto Optimal Status**
- In moving from X to Y, Alice's utility goes from 6 to 8 (Improved).
- Bob's utility goes from 6 to 8 (Improved).
- Because there is a way to make someone better off (both, in this case) without hurting anyone, **Distribution X is NOT Pareto Optimal**.
- Distribution Y **is** Pareto Optimal. If you give Alice an orange from Bob, Bob loses 2 units of utility even though Alice only gains 1. You cannot improve Alice without hurting Bob.

### Answer

Distribution X is an "Inefficient" middle ground. Distribution Y is "Efficient" (Pareto Optimal) because the resources are allocated to the people who value them the most.

---

## Connections

### Related to
- **Pareto Frontier**: The set of all Pareto optimal points.
- **Edgeworth Box**: The graphical tool used to find these points in economics.

---

## Applications

### Industry Context

**Cloud Resource Scheduling (Slurm / Kubernetes)**
Real-world problem: Which job gets the CPU and which gets the GPU?
How game theory applies: This is a Pareto optimization problem. If Job A is CPU-intensive and Job B is GPU-intensive, but you have given Job A the GPU and Job B the CPU, the system is Pareto Inefficient. By swapping them, you achieve a **Pareto Improvement**—both jobs finish faster without using any more total hardware.

**Software Engineering "Trading" (The Tech Debt Trade)**
Real-world problem: Should a team spend time fixing a bug or building a feature?
How game theory applies: Often, fixing a bug in one component helps 10 other teams (a Pareto Improvement). If the team refuses because it doesn't help *them* specifically, the company stays at a Pareto Inefficient state. High-performing organizations use "Cross-team prioritization" to reach the Pareto Frontier.

---

## Interview Relevance

### Question Types

**Product Management / Strategy Interviews**
*   "We have a feature that 90% of users love and 10% hate because it changed a shortcut they liked. Do we ship it?"
*   *Game Theory Angle*: Shipping it is **not** a Pareto Improvement because 10% are worse off. However, in the real world, we often use **Kaldor-Hicks Efficiency**, which says "If the winners gain enough that they could *theoretically* compensate the losers, we should ship it." Since 90% love it, the social gain is huge. You could make it a Pareto improvement by adding a "Classic Mode" toggle for the 10%.
