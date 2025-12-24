## Worked Example: Minimax Q-Learning in a 2-State Game

### Problem Statement

Consider a Markov Game with two states: **Rich** and **Poor**.
Two players (**1** and **2**) compete.
- In state **Rich**:
  - The matrix game pay-offs for Player 1 are:
    | P1 \ P2 | Action X | Action Y |
    | :--- | :---: | :---: |
    | **Action A** | +10 | -5 |
    | **Action B** | -5 | +10 |
  - Transition: Any action leads to state **Poor**.
- In state **Poor**:
  - Pay-off is always 0.
  - Transition: Leads back to **Rich** after 1 turn.

Calculate the Value of the state "Rich" assuming a discount factor $\gamma = 0.5$.

### Solution

**Step 1: Set up the Bellman Equation**
$V(Rich) = \text{val}(\text{Matrix Rewards}) + \gamma V(Poor)$
$V(Poor) = 0 + \gamma V(Rich)$

**Step 2: Solve for V(Poor)**
Substitute $V(Poor) = 0.5 V(Rich)$ into the first equation:
$V(Rich) = \text{val}(\text{Matrix}) + 0.5 (0.5 V(Rich))$
$V(Rich) = \text{val}(\text{Matrix}) + 0.25 V(Rich)$
$0.75 V(Rich) = \text{val}(\text{Matrix})$

**Step 3: Calculate the Value of the Matrix Game**
The matrix is a symmetric "Matching Pennies" style game:
| | X | Y |
| :--- | :---: | :---: |
| **A** | 10 | -5 |
| **B** | -5 | 10 |
In equilibrium, both mix 50/50.
$\text{val}(\text{Matrix}) = 0.5(10) + 0.5(-5) = 2.5$.

**Step 4: Final Value**
$0.75 V(Rich) = 2.5 \implies V(Rich) = 2.5 / 0.75 = \mathbf{3.33}$.

### Answer

The expected long-term value for Player 1 starting in the Rich state is **3.33**. This takes into account the immediate competitive payoffs and the fact that the game will cycle through the Poor state back to Rich eventually.

---

## Connections

### Related to
- **Minimax Theorem**: Used to solve the matrix game in each state.
- **Bellman Equation**: The recursive core of the calculation.

---

## Applications

### Industry Context

**Real-Time Strategy Games (StarCraft AI)**
Real-world problem: Training a bot to play StarCraft.
How game theory applies: StarCraft is a massive Markov Game. The "State" is the position of all units. The "Value" of a state is the probability of winning from that position. DeepMind's AlphaStar uses a version of Markov Game theory (multi-agent RL) to ensure that the bot's strategy is a best-response to the predicted best-responses of human players.

**HFT Market Making**
Real-world problem: Providing liquidity in a fluctuating market.
How game theory applies: The "State" is the current Order Book. The "Actions" are where to place buy/sell orders. This is a Markov Game against other HFTs and the "Market Noise." Firms use Markov Game models to ensure their quotes are stable and don't get "sniped" by faster competitors.

---

## Interview Relevance

### Question Types

**Quantitative / AI Research Interviews**
*   "How does a Markov Game differ from an Extensive Form Game?"
*   *Game Theory Angle*: Extensive form games are usually represented as trees (Finite). Markov Games can have **Cycles** (Infinite horizon) and the state transition logic is more central. Markov Games are typically solved using **Value Iteration** or **Policy Gradients**, whereas Extensive Form games are often solved using **CFR** or **Backward Induction**.
