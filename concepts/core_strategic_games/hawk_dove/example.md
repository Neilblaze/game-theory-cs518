## Worked Example: Corporate Overexpansion

### Problem Statement

Two major tech companies are competing for a limited pool of elite AI engineers (a resource worth **$200K** in added value).
- If a company is **Aggressive (Hawk)**, they spend heavily on headhunters and legal fees to capture the talent.
- If they are **Passive (Dove)**, they simply post a job and wait.

1. If two **Aggressive** firms meet, they enter a bidding war. The cost of legal and recruiting fees is **$300K** each. They share the talent or win half the time ($V=200, C=300$).
2. If an **Aggressive** firm meets a **Passive** firm, the Aggressive one gets the talent ($200K$) and the Passive one gets nothing ($0$).
3. If two **Passive** firms meet, they share the recruitment costs and talent ($V/2 = 100K$).

Calculate the stable equilibrium percentage of aggressive firms.

### Solution

**Step 1: Calculate Payoffs**

*   **Hawk vs Hawk**: $\frac{V-C}{2} = \frac{200 - 300}{2} = -50$.
*   **Hawk vs Dove**: $V = 200$.
*   **Dove vs Hawk**: $0$.
*   **Dove vs Dove**: $V/2 = 100$.

|           | Hawk | Dove |
|-----------|------|------|
| **Hawk**  | -50  | 200  |
| **Dove**  | 0    | 100  |

**Step 2: Find the Mixed Strategy Equilibrium**

Let the probability of being a Hawk be $p$.
A firm is indifferent between Hawk and Dove when:
$$E[Hawk] = E[Dove]$$
$$-50p + 200(1-p) = 0p + 100(1-p)$$
$$-50p + 200 - 200p = 100 - 100p$$
$$200 - 250p = 100 - 100p$$
$$100 = 150p$$
$$p = 100/150 = 2/3 \approx 66.7\%$$

### Answer

In a stable equilibrium, **66.7% of firms will act aggressively (Hawks)** and **33.3% will act passively (Doves)**.

---

## Connections

### Related to
- `Game of Chicken`: The payoff structure is identical; Hawk-Dove is usually the evolutionary/population name for it.
- `Resource Competition`: Modeling how firms compete for finite market resources.

### Leads to
- `Evolutionary Stable Strategies`: Understanding how these percentages evolve over generations of startups.

---

## Applications

### Industry Context

**Patent Wars**
Real-world problem: Companies like Apple and Samsung deciding whether to sue over patents.
How game theory applies: If both are Hawks (sue everything), they both spend $C$ in legal fees. If one is a Dove (licenses), the Hawk wins the market advantage.

**Marketing Spend**
Real-world problem: Two retailers during Black Friday.
How game theory applies: Aggressive discounting (Hawk) vs. maintaining margins (Dove).

### Technical Applications

**Multi-Agent Reinforcement Learning (MARL)**
In decentralized systems, agents often need to learn a policy that balances "Greedy" (Hawk) vs "Cooperative" (Dove) behaviors to maximize system-wide utility $V$ while minimizing communication costs $C$.

---

## Interview Relevance

### Question Types

**Quant/Research Engineer Interviews**
*   "If an agent's survival depends on a resource, but fighting for it is expensive, under what conditions will the population allow for peaceful agents?"
*   *Solution*: Mention the $V/C$ ratio and the Hawk-Dove equilibrium.

---

## Common Pitfalls

### Misconception: "Doves will eventually be wiped out by Hawks."
**Correction**: No. In an all-Hawk population, the average fitness is -50. A lone Dove entering this population gets 0, which is **better** than -50. Therefore, Doves will always find a way back into the population unless fighting is very cheap ($V > C$).
