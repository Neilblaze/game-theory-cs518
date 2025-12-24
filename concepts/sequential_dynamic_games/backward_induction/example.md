## Worked Example: Solving the Centipede Game

### Problem Statement

Alice and Bob are playing a 4-round Centipede Game. There is a pot of money that starts at **$10**.
- In each round, the current player can **Take** or **Pass**.
- If they **Take**, they get 80% of the pot, the other get 20%. The game ends.
- If they **Pass**, the pot doubles, and it's the other player's turn.

**The Rounds**:
1.  **Alice**: Take ($8) or Pass ($20 pot)
2.  **Bob**: Take ($16) or Pass ($40 pot)
3.  **Alice**: Take ($32) or Pass ($80 pot)
4.  **Bob**: Take ($64) or Pass (Game ends, both get $40).

What is the Backward Induction solution?

### Solution

**Step 1: The Final Round (Bob's Move 4)**
Bob chooses between:
- Take: **$64**
- Pass: **$40**
- *Action*: Bob will definitely **Take**.

**Step 2: Alice's Move 3**
Alice knows if she passes, Bob will take in Round 4, giving Alice only $16 (20% of $80).
Alice chooses between:
- Take: **$32**
- Pass: (Bob takes) **$16**
- *Action*: Alice will definitely **Take**.

**Step 3: Bob's Move 2**
Bob knows if he passes, Alice will take in Round 3, giving Bob only $8 (20% of $40).
Bob chooses between:
- Take: **$16**
- Pass: (Alice takes) **$8**
- *Action*: Bob will definitely **Take**.

**Step 4: Alice's Move 1**
Alice knows if she passes, Bob will take in Round 2, giving Alice only $4 (20% of $20).
Alice chooses between:
- Take: **$8**
- Pass: (Bob takes) **$4**
- *Action*: Alice will definitely **Take**.

### Answer

Alice **Takes** on the very first turn.
- Result: Alice gets **$8**, Bob gets **$2**.
Even though they could have ended up with **$40 each** (or one of them with **$64**), the "Perfectly Rational" solution is for the game to end immediately with almost the minimum possible payout.

---

## Connections

### Related to
- **囚徒困境 (Prisoner's Dilemma)**: A similar failure of cooperation.
- **Trust Games**: In behavioral economics, humans usually "Pass" for several rounds, showing we are "Less Rational but More Efficient" than pure game theory suggests.

---

## Applications

### Industry Context

**Corporate M&A Negotiations**
Real-world problem: Two companies are negotiating a merger. The price keeps going up as they share data.
How game theory applies: This is a Centipede game. At any point, one firm can "Take" (accept the offer). If they wait, they might get a better deal, but they also risk the other side "Taking" a different offer or walking away. Backward induction suggests that a seller should take any offer that is better than the "Final Walkaway" price, even if a higher one might be possible.

**Software Project Scope Creep**
Real-world problem: A client keeps asking for "One more feature" before the final payment.
How game theory applies: This is a backward induction problem. At some point, the agency must "Take" (demand payment or stop working). If they "Pass" indefinitely, they will eventually reach a point where the project's cost exceeds the final payout.

---

## Interview Relevance

### Question Types

**Quant / Math Interviews**
*   "There are 100 coins. You take 1 or 2, then I do the same. Whoever takes the last coin wins. Who wins?"
*   *Game Theory Angle*: This is **Nim** (a special case of backward induction). You find the "Winning States." For 100 coins, the first player wins if they can reach a state that is a multiple of 3. Use backward induction to show that $100 \rightarrow 99, 98, 97 \ldots$ leads to a win for the person who can always leave their opponent with a multiple of 3.
