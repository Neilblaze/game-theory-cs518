## Worked Example: Budget Allocation (Commercial Colonel Blotto)

### Problem Statement

Two competing tech companies, **Alpha** and **Beta**, are fighting for market share in 3 distinct cities: **NYC**, **London**, and **Tokyo**.
- Each company has a total marketing budget of **$10 Million**.
- A company "wins" a city if they spend more in that city than their competitor.
- Winning a city gives **1 Victory Point**.
- The goal is to maximize total victory points.

Alpha decides to play it safe and split their budget equally: (**$3.3M, $3.3M, $3.3M**).
Beta, the underdog, wants to "snipe" the win. What strategy should Beta use?

### Solution

**Step 1: Identify the weakness**
Alpha has spread their budget thin. If Beta tries to fight in all three cities, Beta will likely lose or tie.
To win 2 out of 3 cities, Beta only needs to exceed $3.3M in two cities and can completely ignore the third.

**Step 2: Propose the "Overload" Strategy**
Beta allocates:
- NYC: **$5.1M**
- London: **$4.9M**
- Tokyo: **$0M** (Abandoned)

**Step 3: Compare Results**
| City | Alpha Spend | Beta Spend | Winner |
| :--- | :--- | :--- | :--- |
| **NYC** | $3.3M | $5.1M | **Beta** |
| **London** | $3.3M | $4.9M | **Beta** |
| **Tokyo** | $3.3M | $0M | **Alpha** |

**Final Score**: Beta 2, Alpha 1.

### Answer

Beta wins the marketing "war" 2-1 by **strategically abandoning** one market to ensure dominance in the other two. This demonstrates that "Fair" or "Broad" distribution is often a losing strategy in competitive zero-sum environments.

---

## Connections

### Related to
- **Resource Allocation**: How companies prioritize limited capital.
- **Sunk Costs**: Why companies often refuse to leave a city (Tokyo in this example) even when losing.

---

## Applications

### Industry Context

**U.S. Presidential Elections (Electoral College)**
Real-world problem: A candidate has limited time and money to campaign in 50 states.
How game theory applies: This is a 50-battlefield Colonel Blotto game. Candidates ignore "Safe States" (like California or Texas) and put 90% of their resources into a few "Swing States" (Pennsylvania, Ohio). If a candidate tried to campaign "Fairly" in all 50 states, they would lose.

**Cybersecurity (Server Hardening)**
Real-world problem: A company has 100 servers and only 10 security patches.
How game theory applies: The company must play Colonel Blotto. If they put 0.1 patches on every server, the hacker will easily break into all of them. They must choose which servers are "Mission Critical" and harden them fully, while leaving others as "Honeypots" or sacrificial nodes.

---

## Interview Relevance

### Question Types

**Consulting / Case Interviews (McKinsey/BCG)**
*   "We have a drug company with 3 sales territories and 12 sales reps. Our competitor has 15 reps. How do we win?"
*   *Game Theory Angle*: Mention **Colonel Blotto**. Even though we are outnumbered (12 vs 15), we can win if we "Concentrate Force." If the competitor puts 5 reps in each territory, we should put 0 in Territory 1 and 6 in Territories 2 and 3. We win the majority of territories 2-1 and win the project.
