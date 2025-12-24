## Worked Example: Optimal Bluffing Frequency (AKQ Game)

### Problem Statement

Alice and Bob are playing a simplified Poker game with a 3-card deck: **Ace (A)**, **King (K)**, and **Queen (Q)**.
- Each player is dealt 1 card.
- Alice bets $1 into a $1 pot.
- Bob can **Call** (match the $1) or **Fold**.
- Ace beats King, King beats Queen. High card wins.

If Alice holds the **Queen** (the worst possible hand), she is considering a bluff. How often should she bluff with the Queen to be unexploitable?

### Solution

**Step 1: Bob's Perspective**
Bob faces a choice when Alice bets:
- If Bob has the **Ace**, he always calls (he can't lose).
- If Bob has the **Queen**, he always folds (he can't win).
- **The Game is the King**. If Bob has the King, he must decide whether to catch Alice's bluff.

**Step 2: Alice's Bluffing Frequency ($b$)**
Alice holds the Queen. She knows Bob will have the Ace 50% of the time (of the remaining cards) and the King 50% of the time.
To make Bob's King "indifferent" to calling, Alice must set her bluffing frequency $b$ such that:
$\text{Expected Value(Call)} = \text{Expected Value(Fold)} = \mathbf{0}$.

When Bob calls with a King:
- He wins $2 ($1 original pot + Alice's $1 bet) when Alice is bluffing with the Queen.
- He loses $1 when Alice has the Ace.

Wait, let's look at Alice's hands.
- Alice has Ace: She bets (Value Bet).
- Alice has Queen: She bluffs with probability $b$.

The ratio of Bluffs to Value Bets should be determined by the "Pot Odds."
- The pot is $1. Alice bets $1. The total pot is $2.
- Bob must pay $1 to win $2. His odds are 2:1.
- In equilibrium, Alice should have **1 Bluff for every 2 Value Bets** that reach this stage.

Wait, if the pot is $1 and the bet is $1, the ratio is $\frac{Bet}{Pot + Bet} = \frac{1}{1+1} = 0.5$? No.
The formula for bluffing frequency in this 1-street game is $b = \frac{S}{1+S}$ where $S$ is the bet size relative to the pot.
Since $S = 1$ ($1 bet on $1 pot), Alice should bluff $1 / (1+1) = \mathbf{0.5}$.

**Step 3: Refine the Calculation**
Alice has the Queen. She should bluff with the Queen 1/2 of the time.
Alice's Range:
- **Ace**: 100% Bet.
- **Queen**: 50% Bet (Bluff), 50% Check/Fold.

### Answer

Alice should **bluff with her "dead" hands (Queen) half as often as she value-bets with her "best" hands (Ace)**. This ensures that when Bob holds the King, he has no mathematical preference between calling or folding, making Alice's strategy unexploitable.

---

## Connections

### Related to
- **GTO (Game Theory Optimal)**: This $1/(1+S)$ ratio is the foundation of GTO betting.
- **Matching Pennies**: At the point of the bet, it is a game of hiding/finding the bluff.

---

## Applications

### Industry Context

**Online Poker Bots**
Real-world problem: Building an AI that doesn't get "drained" by professional players.
How game theory applies: Bots use **CFR (Counterfactual Regret Minimization)** to solve the tree. They don't try to "read personalities"; they simply ensure that their "Betting Range" is balanced between value and bluffs so that no human can find a pattern to exploit.

**Negotiation (Salary / M&A)**
Real-world problem: "I have another offer for $150k." Is it a bluff?
How game theory applies: High-stakes negotiators use "range-based" logic. They assume the other side is "Bluffing" a certain percentage of the time. To counter this, they use a "Mixed Strategy Response"—sometimes calling the bluff (accepting a walk-away risk) and sometimes giving in.

---

## Interview Relevance

### Question Types

**Quant / Trading Interviews**
*   "In a poker game, the pot is $100. Your opponent bets $50. How often do they need to be bluffing for you to call with a 0% win-rate hand?"
*   *Answer*: You are risking $50 to win $150. You need to be right $50/(50+150) = 25\%$ of the time. Therefore, the opponent must be bluffing at least **25%** of the time for the call to be profitable.
