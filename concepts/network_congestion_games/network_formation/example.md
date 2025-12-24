## Worked Example: Building a 3-Node Network

### Problem Statement

Three players (**1, 2, 3**) are at separate locations.
- **Cost to build a link**: $\alpha = 5$.
- **Benefit of connectivity**: Distance 1 = 0 cost, Distance 2 = 10 cost, Disconnected = $\infty$ cost.

Is the "Line" network (**1-2-3**) a Nash Equilibrium?

### Solution

**Step 1: Calculate current costs** (Assuming 1 pays for 1-2, and 2 pays for 2-3)
- **Player 1**: Paid for 1 link ($5). Distance to 2 is 1 (0 cost), to 3 is 2 (10 cost). **Total = 15**.
- **Player 2**: Paid for 1 link ($5). Distance to 1 is 1 (0 cost), to 3 is 1 (0 cost). **Total = 5**.
- **Player 3**: Paid for 0 links. Distance to 2 is 1 (0 cost), to 1 is 2 (10 cost). **Total = 10**.

**Step 2: Check for Deviations**
- Can **Player 3** improve?
    - If Player 3 builds a link to 1 (cost 5), their distance to 1 becomes 1 (0 cost instead of 10).
    - New Total for Player 3 = $5 (\text{link}) + 0 = \mathbf{5}$.
    - Since $5 < 10$, Player 3 **will deviate**.

**Step 3: Finding the Equilibrium (The Star)**
If 1 pays for 1-2 and 3 pays for 3-2:
- **Player 2 (Center)**: Pays 0. Dist to 1, 3 is 1. **Total = 0**.
- **Player 1**: Pays 5. Dist to 2 is 1, to 3 is 2. **Total = 15**.
- **Player 3**: Pays 5. Dist to 2 is 1, to 1 is 2. **Total = 15**.
- If 1 adds a link to 3: Pays +5, reduces dist cost by 10. Net -5. They will do it!

### Answer

In this high-cost scenario ($\alpha=5$), the **Triangle** (1-2, 2-3, 3-1) might eventually be the only stable state if the distance cost is high enough. If links are even more expensive, they might settle for the **Star**.

---

## Connections

### Related to
- **Centrality Measures**: In the Star network, the center node has the highest **Closeness Centrality**.
- **Potential Games**: Many network formation games can be solved by finding the potential of the graph.

---

## Applications

### Industry Context

**Internet Peering (BGP)**
Real-world problem: Should Comcast build a direct link (peering) to Netflix?
How game theory applies: Building a link costs money for hardware and fiber. But it reduces the "Distance" (Latency) for customers. If the cost of the hardware is less than the benefit of keeping customers happy, the link forms. If not, the traffic goes through a 3rd party "Transit" provider (Increasing the path length).

**Social Networks (LinkedIn)**
Real-world problem: How do we suggest friends/connections?
How game theory applies: LinkedIn's "People You May Know" algorithm is a **Network Formation** tool. It identifies where a "low-cost" link (they both went to the same school) would provide "high-benefit" (connectivity to a new industry), nudging the user to reach a new equilibrium.

---

## Interview Relevance

### Question Types

**Product / Engineering Management Interviews**
*   "How do you increase the 'density' of a social graph for a new app?"
*   *Game Theory Angle*: You must either **Reduce the Link Cost** (make it easier to follow/invite people) or **Increase the Connectivity Benefit** (add features that only work if you have many friends). Use the "Star vs. Complete" trade-off to explain why new apps should focus on "Hub" users (Influencers) who reduce the distance for everyone else.
