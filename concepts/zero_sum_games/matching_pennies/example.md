## Worked Example: Matching Pennies in Penalty Kicks

### Problem Statement

In a soccer penalty kick:
- The **Kicker** can kick Left (L) or Right (R).
- The **Goalie** can dive Left (L) or Right (R).

If they choose the same side, the goalie has a high chance of saving. If they choose different sides, the kicker almost always scores.

**Payoff Matrix (Score Probability)**:
- (K:L, G:L): 60% score
- (K:L, G:R): 90% score
- (K:R, G:L): 90% score
- (K:R, G:R): 70% score

What is the Nash Equilibrium?

### Solution

This is a **Weighted Matching Pennies** game. The payoffs aren't symmetric (maybe the kicker is better at kicking right).

**Step 1: Check for Pure Strategy**
- Kicker: If Goalie dives L, Kicker plays R (90 > 60). If Goalie dives R, Kicker plays L (90 > 70).
- Goalie: If Kicker kicks L, Goalie dives L (60 < 90). If Kicker kicks R, Goalie dives R (70 < 90).
- **No Pure Equilibrium**.

**Step 2: Calculate Kicker's Mixed Strategy ($p, 1-p$)**
The kicker randomizes $p$ such that the goalie is indifferent.
- Goalie's loss if diving L: $60p + 90(1-p)$
- Goalie's loss if diving R: $90p + 70(1-p)$

Set equal:
$60p + 90 - 90p = 90p + 70 - 70p$
$-30p + 90 = 20p + 70$
$20 = 50p \implies \mathbf{p = 0.4}$.
The kicker should kick **Left 40%** and **Right 60%**.

**Step 3: Calculate Goalie's Mixed Strategy ($q, 1-q$)**
- Kicker's gain if kicking L: $60q + 90(1-q)$
- Kicker's gain if kicking R: $90q + 70(1-q)$

Set equal:
$60q + 90 - 90q = 90q + 70 - 70q$
$-30q + 90 = 20q + 70$
$20 = 50q \implies \mathbf{q = 0.4}$.
The goalie should dive **Left 40%** and **Right 60%**.

### Answer

The equilibrium is for both to favor the "Right" side (the kicker's stronger side) slightly more often.
- **Kicker**: (0.4 L, 0.6 R)
- **Goalie**: (0.4 L, 0.6 R)
- **Expected Score Rate**: $60(0.4) + 90(0.6) = 24 + 54 = \mathbf{78\%}$.

---

## Connections

### Related to
- **Mixed Strategy**: This is a direct application.
- **Asymmetric Zero-Sum Games**: When the rewards aren't just +1/-1.

---

## Applications

### Industry Context

**Intrusion Detection Systems (IDS)**
Real-world problem: A hacker chooses between two types of attacks (SQL Injection vs. DDoS). A firewall has enough CPU to investigate one thoroughly.
How game theory applies: This is a matching pennies game. If the firewall always checks for SQLi, the hacker will DDoS. The firewall must randomize its deep-packet inspection (DPI) to remain unexploitable.

**Adversarial Machine Learning**
Real-world problem: An image classifier (Goalie) tries to identify stop signs. An attacker (Kicker) adds "noise" to a stop sign to make it look like a speed limit sign.
How game theory applies: This is a zero-sum game of matching/mismatching. The classifier must be robust against "Worst-Case" noise (The Minimax strategy).

---

## Interview Relevance

### Question Types

**Quant / Trading Interviews**
*   "In Matching Pennies, if I play Heads 60% of the time, how do you beat me?"
*   *Answer*: This is a **Best Response** question. If you are 60% H, my expected payoff for Tails is $0.6(1) + 0.4(-1) = 0.2$. My expected payoff for Heads is $0.6(-1) + 0.4(1) = -0.2$. I should play **Tails 100% of the time**. 
*   *Follow-up*: "But if you play Tails 100%, I'll see that and switch to Tails too!"
*   *Correct insight*: Exactly. That's why the only stable point is 50/50.
# 
