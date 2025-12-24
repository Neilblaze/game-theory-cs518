## Worked Example: Sustaining Cooperation in Business

### Problem Statement

Two companies, **A** and **B**, are in a daily price-matching game (Prisoner's Dilemma).
- If both play **High Price (H)**: Profit = **$10** each.
- If one plays **Low Price (L)** and the other plays High: Profil = **$15** (L) and **$0** (H).
- If both play **Low Price (L)**: Profit = **$5** each.

The companies know this game will repeat forever. They both want to stay at (High, High).
What is the minimum discount factor $\delta$ required to sustain this cooperation using a **Grim Trigger** strategy?

*(Grim Trigger: "I play High as long as you play High. If you play Low once, I will play Low forever.")*

### Solution

**Step 1: Calculate the value of Cooperating**
If they both play High forever:
$V_{coop} = 10 + 10\delta + 10\delta^2 + \ldots = \frac{10}{1-1\delta}$

**Step 2: Calculate the value of Defecting**
If Company A decides to "Cheat" today:
- Today: They get **$15** (by playing Low while B plays High).
- Tomorrow and forever: Company B triggers the punishment. Both play Low forever.
- Future Value: $5\delta + 5\delta^2 + \ldots$
$V_{defect} = 15 + \frac{5\delta}{1-\delta}$

**Step 3: Solve for $\delta$**
Cooperation is stable if $V_{coop} \geq V_{defect}$:
$\frac{10}{1-\delta} \geq 15 + \frac{5\delta}{1-\delta}$

Multiply by $(1-\delta)$:
$10 \geq 15(1-\delta) + 5\delta$
$10 \geq 15 - 15\delta + 5\delta$
$10 \geq 15 - 10\delta$
$10\delta \geq 5 \implies \mathbf{\delta \geq 0.5}$

### Answer

The companies can maintain high prices if they value tomorrow at least **50%** as much as today. 
- If $\delta = 0.6$, the long-term loss of switching from $10/day to $5/day is more painful than the one-time $5 gain from cheating. 
- If $\delta < 0.5$ (e.g., the companies are desperately short on cash and need money *now*), they will inevitably enter a price war.

---

## Connections

### Related to
- **Trigger Strategies**: The family of strategies that make cooperation possible.
- **Tit-for-Tat**: A more "Forgiving" version of the strategy used here.

---

## Applications

### Industry Context

**Vendor Relationships (Apple vs. TSMC)**
Real-world problem: A supplier could cut corners to save money once.
How game theory applies: This is a repeated game. Because Apple and TSMC plan to work together for decades ($\delta$ is very high), TSMC has zero incentive to "cheat" on quality. The value of the future relationship outweighs any one-time gain from a "Lemon."

**Network Routing (TCP Backoff)**
Real-world problem: Every computer on the internet wants to send packets at max speed.
How game theory applies: This is a repeated game. If one computer "cheats" by ignoring packet loss signals (not backing off), the network crashes. TCP uses a "Cooperative Protocol" where everyone agrees to slow down when congestion is detected. It is stable because if you don't slow down, your own future packets won't get through either.

---

## Interview Relevance

### Question Types

**Quant / Software Engineering Interviews**
*   "In a distributed system, why do we use 'exponential backoff' for retries?"
*   *Game Theory Angle*: It's a **Repeated Game Solution**. If every service retried instantly (Defect), the database would stay crashed forever. By backing off, services "Cooperate" to allow the database to recover. It's a way to reach a (Cooperate, Cooperate) state in a world where "Greedy" (Defect) behavior is the default.
