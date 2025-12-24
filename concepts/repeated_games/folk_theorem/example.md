## Worked Example: Sustainability of Unbalanced Cooperation

### Problem Statement

Two players, **Alice** and **Bob**, have a shared project.
In each round, they can choose to **Work (W)** or **Slack (S)**.
- Both W: (3, 3)
- Both S: (0, 0)
- Alice W, Bob S: (0, 5)
- Alice S, Bob W: (5, 0)

The "Fair" outcome is (3, 3). But can they sustain an "Unfair" outcome (e.g., alternating who does the hard work) such that Alice gets a 4 average and Bob gets a 2 average?

### Solution

**Step 1: Check Feasibility**
The point (4, 2) is a weighted average of (3, 3) and (5, 0).
$(4, 2) = 0.5 \times (3, 3) + 0.5 \times (5, 0)$.
Since it's an average of existing payoffs, it is **Feasible**.

**Step 2: Check Individual Rationality**
The Minmax payoff for both is 0 (even if the other Slacks every time, they can get 0 by also Slacking).
Since 4 > 0 and 2 > 0, the outcome (4, 2) is **Individually Rational**.

**Step 3: Apply the Folk Theorem**
The Folk Theorem says that since (4, 2) is both feasible and rational, there exists a strategy (and a threshold $\delta^*$) such that this outcome is a Nash Equilibrium.

**Step 4: Construct the Strategy**
- Alice works every round.
- Bob works every *other* round.
- If anyone deviates from this specific cycle, the other switches to **S** forever (Grim Trigger).

### Answer

Yes, according to the Folk Theorem, even "unfair" or "unbalanced" cooperation can be stable in the long run. The player who gets the "raw deal" (Bob in this case gets 2 while Alice gets 4) still stays because 2 is better than the 0 he would get if they stopped cooperating entirely.

---

## Connections

### Related to
- **Infinitely Repeated Games**: The playground of the Folk Theorem.
- **Trigger Strategies**: The "teeth" that enforce the theorem.

### Leads to
- **Equilibrium Selection**: If many outcomes are stable, how do humans choose one? (Answer: Social norms, culture, or "Focal Points").

---

## Applications

### Industry Context

**Corporate Reputation**
Real-world problem: Why doesn't a bank just steal its clients' money and run?
How game theory applies: Stealing is feasible, but the client would never come back. The Folk Theorem explains that as long as the bank's future profits from honest business (Rational Payoff) are higher than the 1-time gain from theft, "Honesty" is a stable Nash Equilibrium.

**Standardization (Bluetooth / USB)**
Real-world problem: Different companies want their own technology to be the standard.
How game theory applies: If they don't agree, everyone gets 0. If they agree on one, one company might get more profit than the other. The Folk Theorem says they can both agree on a "suboptimal" standard for one of them, as long as it's better than having no standard at all.

---

## Common Pitfalls

### Misconception: "Does this mean cooperation is guaranteed?"
**Correction**: NO. The Folk Theorem says cooperation is **possible** as an equilibrium. But (Defect, Defect) is also still a stable equilibrium. The theorem doesn't tell you *which* one the players will end up in—it just expands the menu of possibilities.
