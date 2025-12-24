## Worked Example: Negotiating with a "Last and Best Offer"

### Problem Statement

Alice is buying a car from Bob. 
- Bob wants at least $10,000.
- Alice wants to pay at most $12,000.
- There is a $2,000 surplus to be split.

Usually, they would haggle. But Alice decides to use a **Commitment Strategy**. She walks in, puts **$10,500** in cash on the table, and says: "This is my final offer. If you don't take it in 1 minute, I am walking away and I will **not** return even if you call me later."

She then turns off her phone and starts her timer.

### Solution

**Step 1: The Initial Game**
Without the commitment, Bob would say "Make it $11,500." Alice would say "$11,000." They would split the difference.

**Step 2: The Commitment Effect**
Alice has committed to moving the game from "Haggling" to "Take it or Leave it."
- Bob's choices:
    1.  **Take it**: Bob gets $10,500. Profit = +$500.
    2.  **Leave it**: Bob gets $0 (no sale). Profit = $0.
- Since Bob is rational (and $500 > 0$), he must take the offer.

**Step 3: Why it works**
By "Turning off her phone," Alice has made her walk-away **Irreversible**. Bob cannot try to negotiate because Alice literally cannot hear him. The "Option to Negotiate" was a liability for Alice—by removing it, she captured $1,500 of the surplus, leaving Bob with only $500.

### Answer

Alice's commitment allowed her to capture the majority of the surplus. However, it is a **High Risk** strategy. If Bob truly valued the car at $10,600, the deal would fall through and both would get $0, even though a deal at $11,000 was possible.

---

## Connections

### Related to
- **Nash Bargaining**: The theoretical limit of splitting surplus.
- **Ultimatum Game**: A laboratory version of this exact scenario.

---

## Applications

### Industry Context

**SpaceX vs. Blue Origin (Reusable Rockets)**
Real-world problem: Committing to a specific technology path.
How game theory applies: Elon Musk committed SpaceX to **Methane-fueled Starship** and stainless steel early on. By building massive steel structures in the open, he sent a **Commitment Signal** to competitors: "We are going this way, and we are going fast." This forced others (like Blue Origin) to play a "Follower" game rather than trying to compete on the same trajectory.

**Software "Sunsetting" (Google)**
Real-world problem: Killing a product (e.g., Google Reader) that people still use.
How game theory applies: To move users to a new platform, a company must commit to a shutdown date. If they keep extending the deadline (Non-Credible commitment), users will never switch. Only a "Hard Shut-off" forces the transition.

---

## Interview Relevance

### Question Types

**BizOps / Lead Negotiator Interviews**
*   "How do you handle a supplier who keeps raising their prices?"
*   *Game Theory Angle*: Discuss **Commitment**. Suggest signing a multi-year contract with a "Most Favored Nation" clause (which says they can't charge you more than anyone else). This "commits" the supplier to a price ceiling. Alternatively, explain that you should develop a **BATNA** (Best Alternative to a Negotiated Agreement) and make it observable to the supplier, effectively committing to a "Walk-away" point.
