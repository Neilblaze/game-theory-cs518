## Worked Example: Wealth Distribution as a Mean-Field Game

### Problem Statement

A population of 10 million agents is choosing how much to **Consume** vs. **Save**.
- Each agent has wealth $w$.
- The interest rate on savings $r$ depends on the **Total Capital** in the population ($K = \int w \cdot dm(w)$). 
- If $K$ is high, $r$ is low (Law of Diminishing Returns).
- Every agent wants to maximize their lifetime utility of consumption.

Is there a stable distribution of wealth?

### Solution

**Step 1: The Representative Agent's Problem**
Given the interest rate $r(K)$, the agent solves an HJB equation to find their optimal savings rate $s(w)$. They want to save more if $r$ is high.

**Step 2: The Population's Evolution**
Given the savings behavior $s(w)$, the Fokker-Planck equation describes how the wealth distribution $m(w)$ changes over time. If everyone is saving, the whole population shifts toward higher wealth.

**Step 3: The Coupling**
As the population becomes wealthier, $K$ increases. This causes the interest rate $r(K)$ to fall. Eventually, the incentive to save drops until it perfectly offsets the agents' tendency to spend.

### Answer

The Mean-Field Equilibrium is a **Steady-State Distribution** of wealth. It's not a single number, but a "Density" (often following a Power Law) that remains stable over time. This explains why wealth inequality persists even if everyone starts with similar goals—the "Mean Field" (the collective economy) enforces a certain structural distribution that individual actions cannot easily break.

---

## Connections

### Related to
- **Macroeconomics**: MFGs are the modern way to build "Micro-founded" economic models.
- **Statistical Physics**: The math is almost identical to the study of particles in a gas.

---

## Applications

### Industry Context

**Flash Crashes (Jane Street / Citadel)**
Real-world problem: A slight price drop causes a massive sell-off.
How game theory applies: Traders are playing a Mean-Field Game. If I see the "Mean Field" (the market volume/volatility) shifting, I might sell to avoid loss. My selling contributes to the field, causing others to sell. MFGs are used to model these **Phase Transitions** (where a stable market suddenly "boils" into a crash).

**Crowd Dynamics (Pedestrian Safety)**
Real-world problem: Designing a stadium exit to prevent stampedes.
How game theory applies: Humans in a crowd act like agents in an MFG. They choose a direction based on the density they see in front of them. Civil engineers use MFG simulations to find "Bottlenecks" where the mean-field pressure becomes dangerously high.

---

## Interview Relevance

### Question Types

**Quantitative Developer / Economist Interviews**
*   "How would you model the behavior of millions of IoT devices sharing a limited bandwidth?"
*   *Game Theory Angle*: Discuss **Mean-Field Games**. Since each IoT device is tiny, modeling them individually is impossible. You should model the system as a single device interacting with the "Average Signal Interference" (the Mean Field) of the rest of the network. This allows you to find a stable "Transmission Power" that everyone can use without crashing the whole network.
