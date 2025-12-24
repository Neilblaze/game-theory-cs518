## Worked Example: Penalty Kick

### Problem Statement

In a soccer penalty kick, the **Kicker (K)** can kick **Left (L)** or **Right (R)**. The **Goalie (G)** can dive **Left (L)** or **Right (R)**.
- If the Goalie dives the same way as the kick, the save probability is high.
- If they dive opposite ways, the goal probability is high.

Probabilities of a Goal:
- (Kick L, Dive L): 60%
- (Kick R, Dive R): 70%
- (Kick L, Dive R): 95%
- (Kick R, Dive L): 90%

Find the Mixed Strategy Nash Equilibrium.

### Solution

**Step 1: Construct the Payoff Matrix**

The Kicker wants to maximize goal probability, the Goalie wants to minimize it.

(Kicker, Goalie):

| Kicker \ Goalie | Dive Left ($q$) | Dive Right ($1-q$) |
|-----------------|-----------------|-------------------|
| **Kick Left ($p$)** | 60 | 95 |
| **Kick Right ($1-p$)**| 90 | 70 |

**Step 2: Find Goalie's Indifference (to find $p$)**

We want the Kicker to chose $p$ such that the Goalie's expected "goals allowed" is the same regardless of diving L or R.
- $E[Goal | G \text{ dives L}] = 60p + 90(1-p)$
- $E[Goal | G \text{ dives R}] = 95p + 70(1-p)$

Set them equal:
$$60p + 90 - 90p = 95p + 70 - 70p$$
$$90 - 30p = 25p + 70$$
$$20 = 55p$$
$$p = 20/55 = 4/11 \approx 0.36$$

**Step 3: Find Kicker's Indifference (to find $q$)**

We want the Goalie to chose $q$ such that the Kicker's expected success is the same for L and R.
- $E[Goal | K \text{ kicks L}] = 60q + 95(1-q)$
- $E[Goal | K \text{ kicks R}] = 90q + 70(1-q)$

Set them equal:
$$60q + 95 - 95q = 90q + 70 - 70q$$
$$95 - 35q = 20q + 70$$
$$25 = 55q$$
$$q = 25/55 = 5/11 \approx 0.45$$

### Answer

In equilibrium:
- The **Kicker** should kick Left **36%** of the time.
- The **Goalie** should dive Left **45%** of the time.

Note: Even though the Kicker is better at kicking Right (70% vs 60% save-adjusted), they must kick Left often enough to keep the goalie guessing.

---

## Connections

### Related to
- **Matching Pennies**: The purest mathematical version of this game.
- **Expected Utility**: The metric we are equalizing.

### Leads to
- **Minimax Theorem**: How John von Neumann proved this for all zero-sum games.
- **Bluffing in Poker**: A mixed strategy to keep opponents from knowing your hand strength.

---

## Applications

### Industry Context

**Cybersecurity**
Real-world problem: A server admin deciding which port to monitor, and a hacker deciding which port to attack.
How game theory applies: If the admin always monitors port 80, the hacker attacks 443. The admin must use a mixed strategy to protect all ports probabilistically.

**Fraud Detection**
Real-world problem: A bank deciding which transactions to audit.
How game theory applies: Auditors must audit randomly (mixed strategy) so that fraudsters cannot find a "blind spot" to exploit.

---

## Interview Relevance

### Question Types

**Quant Trading Interviews**
*   "You have a coin that comes up heads 60% of the time. Your opponent knows this. How do you play a game where you both name H or T, and you win if you match?"
*   *Solution*: This involves solving for the mixed strategy that prevents them from exploiting your biased coin.

---

## Common Pitfalls

### Misconception: "I should play my best move more often."
**Correction**: Not necessarily. In the example above, the kicker kicks Left (their weaker side based on pure stats) 36% of the time. The goal is to make the **opponent** indifferent, which depends on the cross-payoffs, not just your own strengths.
