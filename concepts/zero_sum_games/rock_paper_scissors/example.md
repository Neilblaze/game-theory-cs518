## Worked Example: Exploiting a Non-Random Opponent

### Problem Statement

You are playing Rock-Paper-Scissors against a bot. Through analysis, you discover the following pattern in the bot's logic:
- The bot plays **Rock** with 50% probability.
- The bot plays **Paper** with 25% probability.
- The bot plays **Scissors** with 25% probability.

What is your optimal strategy to maximize your win rate?

### Solution

We calculate the expected payoff for each of our pure strategies against the bot's distribution.
- $P(R) = 0.5$
- $P(P) = 0.25$
- $P(S) = 0.25$

**Option 1: You play Rock (R)**
- Win vs Scissors: $0.25 \times (+1)$
- Tie vs Rock: $0.5 \times (0)$
- Lose vs Paper: $0.25 \times (-1)$
- **Expected Payoff**: $0.25 + 0 - 0.25 = \mathbf{0}$.

**Option 2: You play Paper (P)**
- Win vs Rock: $0.5 \times (+1)$
- Tie vs Paper: $0.25 \times (0)$
- Lose vs Scissors: $0.25 \times (-1)$
- **Expected Payoff**: $0.5 + 0 - 0.25 = \mathbf{+0.25}$.

**Option 3: You play Scissors (S)**
- Win vs Paper: $0.25 \times (+1)$
- Tie vs Scissors: $0.25 \times (0)$
- Lose vs Rock: $0.5 \times (-1)$
- **Expected Payoff**: $0.25 + 0 - 0.5 = \mathbf{-0.25}$.

### Answer

Your optimal strategy is to **play Paper 100% of the time**. 
By doing so, you capitalize on the bot's bias toward Rock. Even though you will lose sometimes (when the bot randomly picks Scissors), your high win rate against its "favorite" move will ensure a steady profit of 0.25 units per round.

---

## Connections

### Related to
- **Best Response**: You found the best response to a fixed strategy.
- **Exploitative Play**: This is common in professional poker (looking for "Tells" or biases).

---

## Applications

### Industry Context

**Network Redundancy (Cloudflare)**
Real-world problem: Which data center should handle a request?
How game theory applies: If traffic load is distributed exactly 33/33/33, a "Strategic DDoS" would target one node. By using **Weighted Randomization** (like a complex RPS game), the system ensures that an attacker cannot predict which node is most vulnerable at any given millisecond.

**AI Training (Curricular Learning)**
Real-world problem: Training an AI to play a complex game.
How game theory applies: Researchers use "League Training." An AI plays against various "Biased" versions of itself (like the bot in this example) to learn how to exploit specific weaknesses before moving on to play against a perfectly random/optimal opponent.

---

## Interview Relevance

### Question Types

**Software Engineering / Quant Interviews**
*   "In a game with three choices, A kills B, B kills C, and C kills A. If A is twice as common as the others, what do you do?"
*   *Answer*: This is exactly the RPS problem. You calculate the **Expected Value** of each move and pick the one with the highest EV. Avoid the trap of saying "I'll do the same as the bot but reversed." Always do the math.
