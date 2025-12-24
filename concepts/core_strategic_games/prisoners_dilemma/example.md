## Worked Example: The Pricing War

### Problem Statement

Two smartphone manufacturers, **TechGiant** and **PhoneWorld**, are competing for market share in a new region. Both companies are deciding whether to set a **High Price** or a **Low Price** for their flagship devices.

1.  If both set a **High Price**, they each earn **$100M** in profit due to high margins.
2.  If one sets a **Low Price** while the other sticks to a **High Price**, the low-price company captures the majority of the market and earns **$150M**, while the high-price company loses customers and earns only **$20M**.
3.  If both set a **Low Price**, they end up in a price war. Volume increases but margins shrink significantly, resulting in **$50M** profit for each.

Model this as a game and find the Nash Equilibrium.

### Solution

**Step 1: Identify the game structure**

This is a **simultaneous, non-cooperative game**. Each player chooses their price without knowing the other's choice.

**Step 2: Define strategy spaces**

*   $S_{TechGiant} = \{High, Low\}$
*   $S_{PhoneWorld} = \{High, Low\}$

**Step 3: Determine payoffs**

The payoff matrix is as follows (TechGiant, PhoneWorld):

| TechGiant \ PhoneWorld | High Price | Low Price |
|-----------------------|------------|-----------|
| **High Price**        | (100, 100) | (20, 150) |
| **Low Price**         | (150, 20)  | (50, 50)  |

**Step 4: Find equilibrium**

Let's check for dominant strategies:
*   **For TechGiant**:
    *   If PhoneWorld chooses High: $150 (Low) > 100 (High)$. Pick **Low**.
    *   If PhoneWorld chooses Low: $50 (Low) > 20 (High)$. Pick **Low**.
    *   **Low Price** is a strictly dominant strategy for TechGiant.

*   **For PhoneWorld**:
    *   If TechGiant chooses High: $150 (Low) > 100 (High)$. Pick **Low**.
    *   If TechGiant chooses Low: $50 (Low) > 20 (High)$. Pick **Low**.
    *   **Low Price** is a strictly dominant strategy for PhoneWorld.

**Step 5: Verify**

Since both have a dominant strategy to choose **Low Price**, the Nash Equilibrium is $(Low, Low)$.
At $(Low, Low)$, neither player can improve their payoff by unilaterally switching to **High** (as $50 > 20$).

### Answer

The Nash Equilibrium is for **both companies to set a Low Price**, resulting in **$50M** profit each.

---

## Connections

### Builds on
- `Game Basics`: Basic concept of players, strategies, and payoffs.
- `Dominant Strategies`: The core logic used to solve the single-shot version.

### Related to
- `Oligopoly Theory`: Modeling competition between a few firms.
- `Tragedy of the Commons`: Over-exploitation of shared resources follows a similar logic.

### Leads to
- `Iterated Prisoner's Dilemma`: How cooperation can emerge if the price war repeats indefinitely.
- `Collusion`: How firms might try to legally or illegally reach the (100, 100) state.

### Contrasts with
- `Coordination Games`: Where players want to choose the same thing, rather than being driven to a bad mutual outcome.

---

## Applications

### Industry Context

**Online Advertising**
Real-world problem: Two competitors deciding how much to bid on the same keyword.
How game theory applies: If both bid high, they both pay more for the same traffic.
Companies: Google Ads, Meta Ads.

**Cloud Resource Allocation**
Real-world problem: Two teams competing for shared cluster resources without central quotas.
How game theory applies: Both teams have an incentive to over-request resources to ensure their job finishes, leading to cluster congestion.

### Technical Applications

**Machine Learning / AI**
In **Generative Adversarial Networks (GANs)**, the generator and discriminator can be seen as playing a zero-sum game, but in multi-agent RL, agents often get stuck in Prisoner's Dilemma-like traps where they fail to cooperate.

**Distributed Systems**
In **P2P File Sharing (like BitTorrent)**, the "Choke" algorithm is designed to prevent the Prisoner's Dilemma by rewarding those who upload (cooperate) and punishing those who only download (defect).

---

## Computational Considerations

### Complexity

**Finding Equilibrium**
- Time: $O(1)$ for a $2 \times 2$ matrix.
- Space: $O(1)$.
- Complexity class: **P**.

**Verifying Equilibrium**
- Time: $O(N \times S)$ where $N$ is players and $S$ is strategies.

---

## Interview Relevance

### Priority Level
- **Must Know If**: Interviewing for Quantitative Trading, Product Management, or Research AI roles.
- **Should Know If**: Applying for Backend Engineering at Big Tech (Google, Meta).

### Question Types

**Conceptual Questions**
1. **Google L5 System Design (2024)**
   *   Question: "If we have two ad trackers on a page, and both want to use as much CPU as possible to finish first, how do we prevent them from slowing down the device?"
   *   Connection: This is a resource-based Prisoner's Dilemma.
   *   Approach: Implementing a mechanism (like a throttle or shared token) to change the game structure.

### Sample Interview Exchange

**Interviewer**: Why do we see price wars in the airline industry if everyone loses money?
**Strong Answer**: It's a classic Prisoner's Dilemma. Individually, each airline has an incentive to cut prices slightly to steal market share. However, when everyone does it, the market reaches a new equilibrium with much lower margins for everyone. Without a way to enforce cooperation (which is often illegal under antitrust laws), the "Defect" strategy (low price) is dominant.

---

## Common Pitfalls

### Misconception: "Rationality means doing what's best for the group."
**Correction**: In game theory, rationality strictly means maximizing **your own** payoff. The dilemma is that individual rationality leads to group irrationality.

### Mistake: Thinking $(100, 100)$ is the Nash Equilibrium.
**Correction**: While $(100, 100)$ is **Pareto Optimal**, it is not a Nash Equilibrium because each player has a unilateral incentive to deviate to **Low Price** to get $150.
