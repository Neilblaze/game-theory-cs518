## Worked Example: Advertising Competition

### Problem Statement

Two competing companies, **ColaCo** and **FizzSoda**, are deciding whether to run an expensive advertising campaign during the Super Bowl.

- If **both** advertise, their efforts cancel each other out. Each spends $10M on ads and earns $15M in net profit (Total: **$5M** profit each).
- If **neither** advertises, they both save the $10M and earn **$10M** profit each.
- If **only one** advertises, that company captures the market and earns $25M minus the $10M cost (Total: **$15M** profit), while the non-advertiser earns only **$2M**.

1. Construct the payoff matrix.
2. Identify any dominant strategies.
3. Find the Nash Equilibrium.
4. Is this outcome collectively optimal?

### Solution

**Step 1: Payoff Matrix**

(ColaCo, FizzSoda):

| ColaCo \ FizzSoda | Advertise | Don't Advertise |
|-------------------|-----------|-----------------|
| **Advertise**     | (5, 5)    | (15, 2)         |
| **Don't Advertise** | (2, 15)   | (10, 10)        |

**Step 2: Identify Dominant Strategies**

*   **For ColaCo**:
    *   If FizzSoda chooses Advertise: $5 (Advertise) > 2 (Don't)$.
    *   If FizzSoda chooses Don't: $15 (Advertise) > 10 (Don't)$.
    *   **Advertise** is a strictly dominant strategy for ColaCo.

*   **For FizzSoda**:
    *   If ColaCo chooses Advertise: $5 (Advertise) > 2 (Don't)$.
    *   If ColaCo chooses Don't: $15 (Advertise) > 10 (Don't)$.
    *   **Advertise** is a strictly dominant strategy for FizzSoda.

**Step 3: Find Nash Equilibrium**

Since both have a dominant strategy to advertise, the Nash Equilibrium is **(Advertise, Advertise)** with payoffs **(5, 5)**.

**Step 4: Collective Optimality**

No. The outcome (5, 5) is **Pareto Inferior** to (10, 10). If they could both agree not to advertise, they would both be $5M wealthier. However, in the absence of a binding contract, the incentive to "steal" the market by advertising is too strong.

### Answer

The Nash Equilibrium is **(Advertise, Advertise)**. This is a classic example of how dominant strategies can lead rational players to a collectively worse outcome.

---

## Connections

### Related to
- `Prisoner's Dilemma`: This game is structurally identical to the Prisoner's Dilemma.
- `Tragedy of the Commons`: Where individual dominant strategies (use the resource) lead to collective ruin.

### Leads to
- `Mechanism Design`: How to change the payoffs so "Don't Advertise" becomes the dominant strategy.

---

## Applications

### Industry Context

**Online Grocery Delivery**
Real-world problem: Instacart vs DoorDash subsidizing delivery fees.
How game theory applies: Both have a dominant strategy to subsidize to prevent losing users, even though both would be more profitable if they charged full price.

**Political Campaigns**
Real-world problem: Two candidates spending millions on "attack ads."
How game theory applies: If one doesn't attack, the other "wins" the narrative. Both attack, potentially turning off voters but maintaining their relative position.

---

## Interview Relevance

### Question Types

**Backend/System Design Interviews**
*   "In a distributed auction, why is a Second-Price (Vickrey) auction preferred over a First-Price auction?"
*   *Solution*: Because in a Second-Price auction, **bidding your true value** is a dominant strategy, which simplifies the system and prevents complex bidding wars.

---

## Common Pitfalls

### Misconception: "If I have no dominant strategy, there is no equilibrium."
**Correction**: False. A Nash Equilibrium can exist even if no one has a dominant strategy (like in a coordination game). A dominant strategy is just a *sufficient* condition for an equilibrium, not a *necessary* one.
