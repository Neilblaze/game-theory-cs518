## Worked Example: The Coffee Shop Location

### Problem Statement

Two competing coffee shops, **Aroma** and **Bean**, are deciding where to park their mobile trucks on a 1-mile long beach.
- The beach is divided into 4 segments: **North, Mid-North, Mid-South, South**.
- Customers are distributed evenly. They will always go to the truck that is closest to them.
- If both trucks are in the same segment, they share the customers (50/50).

If Aroma parks in the North and Bean parks in the Mid-South:
- Aroma get customers from North to Mid-Point (50%).
- Bean gets customers from Mid-Point to South (50%).

Find the Nash Equilibrium.

### Solution

**Step 1: Simplify the Model**

This is a version of **Hotelling's Law**. The "best" place for a customer is to be exactly where the truck is. To maximize profit, a truck wants to be as central as possible to "block" the other truck from customer access.

**Step 2: Strategy Analysis**

- If Aroma parks at an extreme (North), Bean can park right next to it (Mid-North) and capture 75% of the beach.
- If Bean parks right next to Aroma, Aroma's best response is to move even further toward the center to reclaim territory.

**Step 3: Evaluate the Center**

Let's test if both parking in the middle is an NE.
Assume both park at the **Mid-North** (or both at the Mid-South).
- Payoff: (50%, 50%).
- If Aroma moves away from the center (to North), they only get the customers at the very end ($\approx 25\%$), while Bean gets the rest ($75\%$). This is a loss.
- Therefore, Aroma won't move. By symmetry, Bean won't move either.

### Answer

The Nash Equilibrium is for **both trucks to park as close to the center as possible**. This is why you often see competing businesses (like CVS/Walgreens or gas stations) right across the street from each other.

---

## Connections

### Related to
- `Hotelling's Law`: The economic principle behind this example.
- `Best Response`: How to find the center by reacting to the other's position.

### Leads to
- `Price Competition`: Adding price as a factor changes the location dynamics.

---

## Applications

### Industry Context

**Product Feature Design**
Real-world problem: Two phone companies deciding on screen size.
How game theory applies: If everyone wants a big screen, both companies will converge on the "Large" size to avoid losing the majority of the market to the competitor.

**Electoral Politics**
Real-world problem: Two candidates in a two-party system.
How game theory applies: **The Median Voter Theorem**. Both candidates tend to move toward the center of the political spectrum to capture the most votes, often leaving their extreme bases feeling ignored.

---

## Interview Relevance

### Question Types

**Product Management Interviews**
*   "Why are all streaming services (Netflix, Disney+, Max) starting to look the same and offer the same features (Ads, Live Sports)?"
*   *Solution*: Mention that they are reaching a Nash Equilibrium. If one offers a feature the majority wants, the others **must** follow to prevent losing the "median user."

---

## Common Pitfalls

### Misconception: "Nash Equilibrium is always unique."
**Correction**: No. Many games (like Coordination Games) have dozens of Nash Equilibria. The location game above has a unique equilibrium due to its specific geometry, but change the customer distribution, and multiple stable points might emerge.
