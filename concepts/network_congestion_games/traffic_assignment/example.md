## Worked Example: Predicting the Effect of a Toll

### Problem Statement

A city has two ways to cross a river:
1.  **Bridge 1 (Fast)**: Travel time $T_1 = 10 + 0.1x$.
2.  **Bridge 2 (Slow)**: Travel time $T_2 = 20 + 0.05x$.

There is a total demand of **200 cars**.
Calculate:
1.  The User Equilibrium (UE) distribution.
2.  What happens if the city adds a **$5 toll** (translated to 5 minutes of time) to Bridge 1?

### Solution

**Step 1: Calculate Initial User Equilibrium**
Set $T_1 = T_2$ and use $x_1 + x_2 = 200$.
$$10 + 0.1x_1 = 20 + 0.05(200 - x_1)$$
$$10 + 0.1x_1 = 20 + 10 - 0.05x_1$$
$$0.15x_1 = 20$$
$$x_1 = 20 / 0.15 \approx \mathbf{133.3 \text{ cars}}$$
$$x_2 = 200 - 133.3 = \mathbf{66.7 \text{ cars}}$$

**Step 2: Add the Toll to Bridge 1**
The perceived cost of Bridge 1 is now $T_1' = T_1 + 5 = 15 + 0.1x_1$. 
Set $T_1' = T_2$:
$$15 + 0.1x_1 = 20 + 0.05(200 - x_1)$$
$$15 + 0.1x_1 = 30 - 0.05x_1$$
$$0.15x_1 = 15$$
$$x_1 = 15 / 0.15 = \mathbf{100 \text{ cars}}$$
$$x_2 = 200 - 100 = \mathbf{100 \text{ cars}}$$

### Answer

Initially, Bridge 1 was much more congested (133 cars). By adding a toll, the city shifted 33 cars to the under-utilized slower bridge, resulting in a **perfect 100/100 split**. This demonstrates how **Congestion Pricing** can be used to steer a decentralized system toward a more efficient allocation.

---

## Connections

### Related to
- **Pigovian Tax**: The economic name for the toll used in this example.
- **Wardrop Equilibrium**: The formal name for the state calculated in Step 1.

---

## Applications

### Industry Context

**Urban Planning (Traffic Simulation)**
Real-world problem: A city wants to know if they should widen a road or build a subway.
How game theory applies: Planners use software (like VISSIM or SUMO) to run thousands of **Traffic Assignment Games**. If widening a road leads to a **Braess Paradox** (where traffic actually gets slower due to new bottlenecks), they might spend the money on public transit instead.

**Logistics Fleet Management**
Real-world problem: A delivery company with 500 vans in a city.
How game theory applies: The company wants to minimize the **System Optimum** (total fuel/time), but their drivers (if they use Waze) will find the **User Equilibrium**. The company might use a private routing app that "nudges" some drivers to take slightly longer local routes to avoid the main highway congestion, effectively "Tuning" the game.

---

## Interview Relevance

### Question Types

**Operations Research / Data Science Interviews**
*   "How do you model the impact of a new subway line on existing bus routes?"
*   *Game Theory Angle*: This is a multi-modal **Traffic Assignment Game**. The "Cost" includes not just time, but also a "Mode Penalty" (walking to the station, waiting). You solve for the new equilibrium by finding the point where the general cost of taking the bus equals the cost of taking the subway for the "Marginal Traveler."
