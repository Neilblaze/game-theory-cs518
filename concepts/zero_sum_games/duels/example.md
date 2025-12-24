## Worked Example: Product Launch Duel (Noisy Duel)

### Problem Statement

Two companies, **Apple** and **Google**, are developing a competing product (e.g., a "Smart Ring").
- The market has a total value of **100 units**.
- If one company launches first and "wins" the market, they get 100 and the other gets 0.
- The probability of a "Successful Launch" $P(t)$ increases over time as the technology matures: $P(t) = t/100$ (where $t$ is in days, from 0 to 100).
- If a company launches and fails, they get 0 and the market is left to the other company.
- Both companies observe when the other launches (a **Noisy Duel**).

When should a company launch?

### Solution

This is a classic noisy duel. 
Imagine Apple is considering launching at time $t$. 
- If Apple launches at $t$ and succeeds ($P(t)$), they get **100**.
- If Apple launches at $t$ and fails ($1 - P(t)$), Google hears the news, waits until Day 100 (when $P=1.0$), and takes the **100**. 
    - Apple's payoff in this case is **0**.

Apple's Expected Utility at time $t$: 
$E(t) = P(t) \cdot 100 + (1 - P(t)) \cdot 0 = 100 \cdot P(t)$.

**The Competitive Constraint**:
Google is also doing this math. If Apple waits for $t = 80$ ($P=0.8$), Google might launch at $t = 51$ ($P=0.51$) to "preempt" them.
The equilibrium occurs at the point where the cost of waiting (risk of being preempted) equals the benefit of waiting (increased accuracy).

In a symmetric noisy duel, the optimal firing time $t^*$ is when:
$$P(t) + P(t) = 1 \implies 2P(t) = 1 \implies \mathbf{P(t) = 0.5}$$

### Answer

Given $P(t) = t/100$, the companies should launch on **Day 50**.
- If Apple waits until Day 51, Google should "front-run" them on Day 50.
- By Day 50, the risk of failure (50%) is exactly balanced by the risk of losing the entire market to a competitor.

---

## Connections

### Related to
- **Preemption Games**: The general class of games where being first is a major advantage.
- **First-Mover Advantage**: The benefit of setting the standard before others.

---

## Applications

### Industry Context

**Patent Filings**
Real-world problem: When should you file a patent for a new invention? 
How game theory applies: This is a silent/noisy duel. If you file too early, your patent might be weak/narrow. If you wait for better data, a competitor might file first. You file the moment your "Probability of Grant" is high enough to offset the risk of being second.

**Venture Capital (The Term Sheet Duel)**
Real-world problem: Two VC firms are interested in the same startup.
How game theory applies: This is a timing duel. If Firm A waits to do more due diligence, Firm B might swoop in with a "Preemptive Term Sheet" and a 24-hour deadline. The "Equilibrium" often results in VCs doing less diligence than they'd like just to avoid being beat by a faster firm.

---

## Interview Relevance

### Question Types

**Trading / Quant Interviews**
*   "You have a coin that is biased. If it's your turn, you can flip it. If it's heads, you win $100. If it's tails, you lose your turn. Your opponent does the same. When do you flip?"
*   *Game Theory Angle*: This is a discrete duel. You calculate the point where your **Expected Value** ($P \cdot 100$) is greater than the **Opponent's Win Probability** starting from the next round.
