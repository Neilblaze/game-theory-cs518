## Worked Example: High-Low Bayesian Game

### Problem Statement

Two players, Alice and Bob, are playing a game. 
- Bob's type is known.
- Alice can be one of two types: **Type 1 (Strong)** or **Type 2 (Weak)**.
- Bob doesn't know Alice's type, but he knows there's a 5% chance she's Strong and a 95% chance she's Weak.

**The Game**:
Alice chooses **Attack** or **Retreat**.
- If Alice is **Strong**:
    - Alice Attacks: Alice gets +10, Bob gets -10.
    - Alice Retreats: Alice gets 0, Bob gets 0.
- If Alice is **Weak**:
    - Alice Attacks: Alice gets -5, Bob gets +5.
    - Alice Retreats: Alice gets 0, Bob gets 0.

Bob can choose to **Defend** or **Ignore**.
- If Bob Defends:
    - If Alice Attacked: Bob gets 0 (neutralized).
    - If Alice Retreats: Bob gets -2 (wasted resources).
- If Bob Ignores:
    - If Alice Attacked: Bob gets the payoffs mentioned above (-10 or +5).

What is the Bayesian Nash Equilibrium?

### Solution

**Step 1: Alice's Strategies by Type**
- **Type 1 (Strong)**: If she attacks, she gets +10. If she retreats, 0. **Dominant Strategy: Attack**.
- **Type 2 (Weak)**: If she attacks, she gets -5. If she retreats, 0. **Dominant Strategy: Retreat**.

**Step 2: Bob's Expected Utility**
Bob knows Alice will Attack if Strong (5%) and Retreat if Weak (95%).
- **If Bob Defends**:
    - 5% chance Alice attacks: Payoff = 0.
    - 95% chance Alice retreats: Payoff = -2.
    - **E(Defend) = $0.05(0) + 0.95(-2) = \mathbf{-1.9}$**.
- **If Bob Ignores**:
    - 5% chance Alice attacks (Strong): Payoff = -10.
    - 95% chance Alice retreats (Weak): Payoff = 0.
    - **E(Ignore) = $0.05(-10) + 0.95(0) = \mathbf{-0.5}$**.

### Answer

In the Bayesian Nash Equilibrium:
- **Strong Alice**: Attacks.
- **Weak Alice**: Retreats.
- **Bob**: Ignores.

Bob chooses to **Ignore** even though there's a chance Alice is Strong and will hurt him. Why? Because the probability of her being Strong is so low (5%) that the cost of "Being prepared" (-1.9) is higher than the expected loss from an attack (-0.5).

---

## Connections

### Related to
- **Bayesian Updating**: If Bob saw Alice attack, he would immediately know she is 100% "Strong."
- **Adverse Selection**: Bob is "selecting" to ignore based on the average type.

---

## Applications

### Industry Context

**Credit Card Fraud Detection**
Real-world problem: A transaction for $500 occurs. Is it the real owner (Weak/Normal type) or a hacker (Strong/Fraud type)?
How game theory applies: This is a Bayesian Nash Equilibrium. The bank has a belief (e.g., 0.1% chance of fraud). If they "Defend" (block the card) every time, they lose money from unhappy customers. They set a threshold ($E(Ignore) > E(Defend)$). They only block the card if the probability of the "Strong" (Fraud) type exceeds a critical value.

**Job Matching**
Real-world problem: A company is hiring. A candidate claims they are a "Rockstar" developer.
How game theory applies: The company knows most candidates are "Average" (90%). They play a BNE. If the candidate's signal (the interview) is weak, the company "Ignores" (Rejects) because the expected value of a bad hire is too high, even if they might be missing a rare Rockstar.

---

## Interview Relevance

### Question Types

**Quant / Trading Interviews**
*   "A box contains 9 fair coins and 1 double-headed coin. You pick one and flip it. It's heads. What do you do if I offer you a bet on the next flip?"
*   *Game Theory Angle*: This involves **Bayesian Updating** and then finding your **BNE Strategy**. You update your belief about which "Type" of coin you have (Nature's move). Then you decide your action (Bet or No Bet) based on the expected utility of the next flip.
