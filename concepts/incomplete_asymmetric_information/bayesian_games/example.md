## Worked Example: A Bayesian Cournot Duopoly

### Problem Statement

Two companies, **Alpha** and **Beta**, are competing on quantity ($q$).
- Market Price: $P = 100 - (q_\alpha + q_\beta)$.
- Alpha's cost is known: $c_\alpha = 20$.
- Beta's cost $c_\beta$ is **Private Information**.
    - With 50% probability, Beta is **"Efficient"**: $c_\beta = 20$.
    - With 50% probability, Beta is **"Inefficient"**: $c_\beta = 40$.

Alpha knows only the 50/50 probability. Beta knows their own true cost.
What is the **Bayesian Nash Equilibrium**?

### Solution

**Step 1: Beta's Best Response**
Beta has two possible strategies based on their type.
1.  **If Efficient ($c_\beta=20$)**: Maximize $(100 - q_\alpha - q_{E})q_E - 20q_E$.
    - FOC: $100 - q_\alpha - 2q_E - 20 = 0 \implies \mathbf{q_E = 40 - 0.5q_\alpha}$.
2.  **If Inefficient ($c_\beta=40$)**: Maximize $(100 - q_\alpha - q_{I})q_I - 40q_I$.
    - FOC: $100 - q_\alpha - 2q_I - 40 = 0 \implies \mathbf{q_I = 30 - 0.5q_\alpha}$.

**Step 2: Alpha's Best Response**
Alpha maximizes **Expected Profit**:
$E[\pi_\alpha] = 0.5 \cdot [(100 - q_\alpha - q_E)q_\alpha - 20q_\alpha] + 0.5 \cdot [(100 - q_\alpha - q_I)q_\alpha - 20q_\alpha]$.
FOC: $\frac{d}{dq_\alpha} (80q_\alpha - q_\alpha^2 - 0.5q_\alpha q_E - 0.5q_\alpha q_I) = 0$.
$80 - 2q_\alpha - 0.5(q_E + q_I) = 0$.

**Step 3: Solve the System**
Substitute $q_E$ and $q_I$:
$80 - 2q_\alpha - 0.5(40 - 0.5q_\alpha + 30 - 0.5q_\alpha) = 0$.
$80 - 2q_\alpha - 0.5(70 - q_\alpha) = 0$.
$80 - 2q_\alpha - 35 + 0.5q_\alpha = 0$.
$45 - 1.5q_\alpha = 0 \implies \mathbf{q_\alpha = 30}$.

**Step 4: Final Quantities**
- **$q_\alpha = 30$**
- **$q_E = 40 - 0.5(30) = 25$**
- **$q_I = 30 - 0.5(30) = 15$**

### Answer

In the Bayesian Nash Equilibrium:
- Alpha produces **30** units.
- An efficient Beta produces **25** units.
- An inefficient Beta produces **15** units.
Alpha produces more than it would in a standard symmetric Cournot game (where $q=26.6$) because it "bets" on the possibility that Beta is inefficient and weak.

---

## Connections

### Related to
- **Cournot Competition**: The non-Bayesian version of this game.
- **Incomplete Information**: The core characteristic here.

---

## Applications

### Industry Context

**Corporate M&A (Bidding for a Subsidiary)**
Real-world problem: Company A is bidding for a competitor's spinoff.
How game theory applies: This is a Bayesian game. Company A knows their own valuation but doesn't know the competitor's integration costs (Efficiency). They must model the competitor's likely bid based on a probability distribution of their "Type."

**Insurance Pricing**
Real-world problem: An insurance company (Alpha) offering a premium to a driver (Beta).
How game theory applies: The driver knows their own "Type" (Safe or Reckless). The insurance company only has a Bayesian belief based on the driver's age and history. The premium is set as a Bayesian equilibrium—designed to be profitable on average across all driver types.

---

## Interview Relevance

### Question Types

**Quant / Data Science Interviews**
*   "You are building a bidding bot for an ad-exchange. You don't know the budgets of other bots. How do you decide your bid?"
*   *Game Theory Angle*: Explain that you are playing a **Bayesian Game**. You should assume a distribution for the other bots' budgets (e.g., Uniform or Gaussian) and calculate your **Expected Payoff** for each bid. Your optimal bid is the one that maximizes this expected value, considering that higher bids are more likely to win but yield lower profit per win.
